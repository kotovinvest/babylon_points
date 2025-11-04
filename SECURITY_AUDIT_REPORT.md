# Отчет об аудите безопасности

**Дата:** 2025-11-04
**Проект:** Babylon Points Checker
**Версия:** текущая (git commit: 87dea04)

---

## Резюме

Проведен полный аудит безопасности репозитория babylon_points. Обнаружено **12 уязвимостей** различной степени критичности.

### Статистика по критичности:
- 🔴 **Критические:** 0
- 🟠 **Высокие:** 6
- 🟡 **Средние:** 4
- 🔵 **Низкие:** 2

---

## 🟠 ВЫСОКИЕ УЯЗВИМОСТИ

### 1. Bare Exception Handling (CWE-396)
**Файл:** `main.py:31, 106, 129`
**Описание:** Использование широких `except` блоков без указания типа исключения.

**Код:**
```python
except requests.RequestException:  # line 31
    return None
except Exception:  # line 106, 129
    pass
```

**Риски:**
- Маскирование критических ошибок безопасности
- Невозможность обнаружить атаки
- Скрытие проблем с памятью и системных ошибок

**Рекомендация:**
```python
except requests.RequestException as e:
    logger.error(f"Request failed: {e}")
    return None
except (ValueError, KeyError) as e:
    logger.warning(f"Data processing error: {e}")
```

---

### 2. Отсутствие валидации входных данных (CWE-20)
**Файл:** `main.py:74, 82`
**Описание:** Данные из файлов используются без валидации.

**Код:**
```python
addresses = file.read().splitlines()  # line 74
proxies = file.read().splitlines()    # line 82
```

**Риски:**
- Server-Side Request Forgery (SSRF)
- Proxy Injection атаки
- Инъекция вредоносных данных

**Рекомендация:**
```python
import re

def validate_eth_address(address):
    """Валидация Ethereum адреса"""
    if not re.match(r'^0x[a-fA-F0-9]{40}$', address.strip()):
        raise ValueError(f"Invalid Ethereum address: {address}")
    return address.strip()

def validate_proxy(proxy):
    """Валидация прокси формата login:pass@ip:port"""
    pattern = r'^[\w\-\.]+:[\w\-\.]+@\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}:\d{1,5}$'
    if not re.match(pattern, proxy.strip()):
        raise ValueError(f"Invalid proxy format: {proxy}")
    return proxy.strip()

# Использование:
addresses = [validate_eth_address(addr) for addr in file.read().splitlines() if addr.strip()]
proxies = [validate_proxy(p) for p in file.read().splitlines() if p.strip()]
```

---

### 3. Server-Side Request Forgery (SSRF) через URL (CWE-918)
**Файл:** `main.py:36, 47`
**Описание:** URL формируется из пользовательского ввода без валидации.

**Код:**
```python
url = f"https://mainnet.prod.lombard.finance/api/v1/referral-system/season-1/points/{address}"
url = f"https://app.ether.fi/api/portfolio/v3/{address}"
```

**Риски:**
- SSRF атаки при вводе специальных символов
- Обход фильтрации через URL encoding
- Доступ к внутренним ресурсам

**Рекомендация:**
```python
from urllib.parse import quote

def build_safe_url(base_url, address):
    """Безопасное формирование URL"""
    # Валидация базового URL
    allowed_hosts = ['mainnet.prod.lombard.finance', 'app.ether.fi']
    if not any(host in base_url for host in allowed_hosts):
        raise ValueError("Untrusted API host")

    # Экранирование адреса
    safe_address = quote(address, safe='')
    return f"{base_url}/{safe_address}"
```

---

### 4. Отсутствие SSL/TLS верификации
**Файл:** `main.py:28`
**Описание:** Не указан параметр `verify` для requests.

**Код:**
```python
response = requests.get(url, proxies=proxy_dict, timeout=10)
```

**Риски:**
- Man-in-the-Middle (MITM) атаки
- Перехват конфиденциальных данных
- Подмена ответов от API

**Рекомендация:**
```python
import certifi

response = requests.get(
    url,
    proxies=proxy_dict,
    timeout=10,
    verify=certifi.where()  # Явная проверка SSL сертификатов
)
```

---

### 5. Path Traversal при чтении файлов (CWE-22)
**Файл:** `main.py:73, 81`
**Описание:** Жестко заданные имена файлов без проверки пути.

**Риски:**
- Возможность чтения произвольных файлов при модификации кода
- Отсутствие защиты от символьных ссылок

**Рекомендация:**
```python
import os
from pathlib import Path

def safe_read_file(filename):
    """Безопасное чтение файла"""
    # Получаем абсолютный путь к директории скрипта
    base_dir = Path(__file__).parent.resolve()
    file_path = (base_dir / filename).resolve()

    # Проверяем, что файл находится в разрешенной директории
    if not str(file_path).startswith(str(base_dir)):
        raise ValueError(f"Path traversal attempt detected: {filename}")

    if not file_path.exists():
        raise FileNotFoundError(f"File not found: {filename}")

    return file_path.read_text().splitlines()

# Использование:
addresses = safe_read_file("wallets.txt")
proxies = safe_read_file("proxy.txt")
```

---

### 6. Proxy Injection (CWE-74)
**Файл:** `main.py:24-27`
**Описание:** Прокси используется без валидации формата.

**Код:**
```python
proxy_dict = {
    "http": f"http://{proxy}",
    "https": f"http://{proxy}"
}
```

**Риски:**
- Инъекция вредоносных прокси
- Перенаправление трафика на атакующие серверы
- Кража данных через подставные прокси

**Рекомендация:**
```python
def create_safe_proxy_dict(proxy):
    """Создание безопасного прокси словаря"""
    # Парсинг и валидация прокси
    match = re.match(
        r'^(?P<user>[\w\-\.]+):(?P<pass>[\w\-\.]+)@'
        r'(?P<ip>\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}):'
        r'(?P<port>\d{1,5})$',
        proxy
    )

    if not match:
        raise ValueError(f"Invalid proxy format: {proxy}")

    # Проверка диапазонов IP и порта
    ip_parts = [int(x) for x in match.group('ip').split('.')]
    if not all(0 <= part <= 255 for part in ip_parts):
        raise ValueError(f"Invalid IP in proxy: {proxy}")

    port = int(match.group('port'))
    if not (1 <= port <= 65535):
        raise ValueError(f"Invalid port in proxy: {proxy}")

    # Экранирование специальных символов в логине/пароле
    from urllib.parse import quote
    user = quote(match.group('user'), safe='')
    password = quote(match.group('pass'), safe='')

    proxy_url = f"http://{user}:{password}@{match.group('ip')}:{port}"

    return {
        "http": proxy_url,
        "https": proxy_url
    }
```

---

## 🟡 СРЕДНИЕ УЯЗВИМОСТИ

### 7. Известные уязвимости в зависимостях
**Файл:** `requirements.txt`

**Обнаруженные CVE:**
- **pandas 2.1.0**: CVE-2024-9880 (Code Injection в DataFrame.query) - НЕИСПРАВЛЕНО
  - Статус: В коде не используется метод `.query()`, риск минимален
  - Рекомендация: Обновить до pandas 2.2.3+

**Безопасные зависимости:**
- ✅ requests 2.31.0 (исправленная версия, безопасна)
- ✅ openpyxl 3.1.2 (уязвимостей не обнаружено)
- ✅ tqdm 4.66.1 (безопасна)

**Рекомендация:**
```txt
requests==2.32.3
pandas==2.2.3
tqdm==4.67.1
openpyxl==3.1.5
certifi==2024.8.30
```

---

### 8. Information Disclosure через сообщения об ошибках
**Файл:** `main.py:76-77, 84-85`
**Описание:** Минимальные сообщения об ошибках.

**Код:**
```python
print("Файл wallets.txt не найден.")
print("Файл proxy.txt не найден.")
```

**Риски:**
- Утечка информации о структуре файловой системы
- Раскрытие логики приложения

**Рекомендация:**
```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('app.log'),
        logging.StreamHandler()
    ]
)

try:
    with open("wallets.txt", "r") as file:
        addresses = file.read().splitlines()
except FileNotFoundError:
    logging.error("Configuration file not found. Please check setup.")
    sys.exit(1)
except PermissionError:
    logging.error("Access denied to configuration file.")
    sys.exit(1)
```

---

### 9. Отсутствие Rate Limiting
**Файл:** `main.py:28, 109`
**Описание:** Множественные параллельные запросы без ограничений.

**Риски:**
- Блокировка IP адреса API сервисами
- DDoS на сторонние API
- Расход прокси ресурсов

**Рекомендация:**
```python
from ratelimit import limits, sleep_and_retry
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

@sleep_and_retry
@limits(calls=10, period=1)  # 10 запросов в секунду
def rate_limited_request(url, proxies, timeout=10):
    """Запрос с rate limiting"""
    session = requests.Session()
    retry = Retry(
        total=3,
        backoff_factor=1,
        status_forcelist=[429, 500, 502, 503, 504]
    )
    adapter = HTTPAdapter(max_retries=retry)
    session.mount('http://', adapter)
    session.mount('https://', adapter)

    return session.get(url, proxies=proxies, timeout=timeout, verify=True)
```

---

### 10. Hardcoded API URLs
**Файл:** `main.py:36, 47`
**Описание:** API endpoints захардкожены в коде.

**Риски:**
- Сложность тестирования
- Невозможность быстрой смены API
- Проблемы при изменении endpoints

**Рекомендация:**
```python
# config.py
import os
from dataclasses import dataclass

@dataclass
class Config:
    LOMBARD_API_URL: str = os.getenv(
        'LOMBARD_API_URL',
        'https://mainnet.prod.lombard.finance/api/v1/referral-system/season-1/points'
    )
    ETHERFI_API_URL: str = os.getenv(
        'ETHERFI_API_URL',
        'https://app.ether.fi/api/portfolio/v3'
    )
    MAX_WORKERS: int = int(os.getenv('MAX_WORKERS', '5'))
    REQUEST_TIMEOUT: int = int(os.getenv('REQUEST_TIMEOUT', '10'))

config = Config()

# main.py
from config import config

url = f"{config.LOMBARD_API_URL}/{address}"
```

---

## 🔵 НИЗКИЕ УЯЗВИМОСТИ

### 11. Отсутствие .gitignore
**Описание:** Нет файла .gitignore для защиты конфиденциальных данных.

**Риски:**
- Случайный коммит wallets.txt с реальными адресами
- Утечка proxy.txt с учетными данными
- Коммит results.xlsx с персональными данными

**Рекомендация:**
Создать файл `.gitignore`:
```gitignore
# Конфиденциальные данные
wallets.txt
proxy.txt
results.xlsx
*.xlsx
*.xls

# Логи
*.log
app.log

# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
ENV/
.venv

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db
```

---

### 12. Отсутствие логирования безопасности
**Файл:** `main.py` (весь файл)
**Описание:** Нет логирования для аудита безопасности.

**Риски:**
- Невозможность обнаружить атаки
- Отсутствие audit trail
- Сложность расследования инцидентов

**Рекомендация:**
```python
import logging
from datetime import datetime

# Настройка безопасного логирования
security_logger = logging.getLogger('security')
security_logger.setLevel(logging.INFO)

security_handler = logging.FileHandler('security.log')
security_handler.setFormatter(
    logging.Formatter('%(asctime)s - %(levelname)s - %(message)s')
)
security_logger.addHandler(security_handler)

# Использование:
security_logger.info(f"Processing address: {address[:10]}...")  # Частичный адрес
security_logger.warning(f"Failed request for address after {max_retries} attempts")
security_logger.error(f"Invalid proxy format detected: {proxy[:10]}...")
```

---

## Приоритетный план исправлений

### Этап 1 (Критический - немедленно):
1. ✅ Добавить валидацию входных данных (addresses, proxies)
2. ✅ Включить SSL/TLS верификацию
3. ✅ Исправить обработку исключений
4. ✅ Добавить .gitignore

### Этап 2 (Высокий - в течение недели):
1. ✅ Реализовать безопасное формирование URL
2. ✅ Добавить защиту от Path Traversal
3. ✅ Обновить зависимости

### Этап 3 (Средний - в течение месяца):
1. ✅ Добавить rate limiting
2. ✅ Вынести конфигурацию в отдельный файл
3. ✅ Настроить логирование
4. ✅ Добавить тесты безопасности

---

## Дополнительные рекомендации

### 1. Добавить requirements-dev.txt для инструментов безопасности:
```txt
bandit==1.7.10        # Анализатор безопасности Python
safety==3.2.11        # Проверка уязвимостей в зависимостях
pylint==3.3.3         # Линтер кода
black==24.10.0        # Форматтер кода
mypy==1.13.0          # Статическая типизация
pytest==8.3.4         # Тестирование
pytest-cov==6.0.0     # Покрытие тестами
```

### 2. Добавить pre-commit хуки:
```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/PyCQA/bandit
    rev: 1.7.10
    hooks:
      - id: bandit
        args: ['-r', 'main.py']

  - repo: https://github.com/psf/black
    rev: 24.10.0
    hooks:
      - id: black

  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: check-added-large-files
      - id: detect-private-key
      - id: end-of-file-fixer
      - id: trailing-whitespace
```

### 3. Регулярный аудит безопасности:
```bash
# Проверка зависимостей
pip install safety
safety check --json

# Анализ кода
pip install bandit
bandit -r main.py -f json -o security-report.json

# Проверка типов
pip install mypy
mypy main.py --strict
```

---

## Заключение

Проект требует серьезной доработки с точки зрения безопасности. Основные проблемы:
- Отсутствие валидации входных данных
- Небезопасная обработка исключений
- Отсутствие SSL верификации
- Уязвимости в работе с прокси

**Общая оценка безопасности: 4/10**

После применения всех рекомендаций оценка может быть повышена до **8/10**.

---

**Подготовлено:** Claude Code Security Audit
**Контакт:** @kotov_invest (Telegram)
