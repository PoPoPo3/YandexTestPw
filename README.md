# Responsive Authentication UI Tests

Python browser automation examples for responsive checks of the Yandex sign-in interface.

The project demonstrates:
- Pytest fixtures and parametrized tests
- Playwright browser automation
- Page Object Model
- Responsive viewport coverage
- Input validation and recovery-navigation checks
- Browser context configuration

## Tech stack

- Python
- Pytest
- Playwright (Python)
- pytest-playwright

## Responsive coverage

The main viewport matrix includes:

| Device class | Viewport |
|---|---:|
| Small mobile | 320 × 568 |
| Tablet | 768 × 1024 |
| Desktop | 1280 × 1024 |
| Large desktop | 1920 × 1080 |

Additional scenarios cover phone input behavior, validation, navigation options, account recovery entry points, focus, and key authentication controls.

## Project structure

```text
.
├── pages/
│   ├── passport_auth_page.py
│   └── ya_ru_page.py
├── tests/
│   └── test_auth_responsive.py
├── conftest.py
├── pytest.ini
└── requirements.txt
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
playwright install chromium
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

## Run tests

```bash
pytest -v
pytest -m all_viewports -v
```

## CI policy

The test target is a live third-party authentication interface. GitHub Actions performs Python compilation and Pytest test collection only. It does not submit authentication requests or interact with real accounts. Full browser execution should use a dedicated, authorized test setup and be run manually.

## Related projects

- [Main QA portfolio](https://github.com/XoPo6o/qa-testing-portfolio)
- [Yandex Passport flow tests](https://github.com/XoPo6o/YandexTest)
- [Python / Pytest / Playwright demo-shop tests](https://github.com/XoPo6o/PytestNeemo)
