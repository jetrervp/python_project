# Копилка путешественника

Сервис помогает накопить на поездку без неприятных сюрпризов из-за курса валют. Добавьте расходы, и он посчитает бюджет в рублях, запас и ежемесячный взнос.

**Ссылка на рабочий проект:**

## Технологии

- Python 3.10+
- Django 5.2
- pandas 2.3
- requests, defusedxml (загрузка и разбор курсов)
- SQLite
- Bootstrap 5, Chart.js
- Источник курсов: XML-сервис Банка России

## Скриншоты

## Как запустить проект локально

1. Клонируйте репозиторий:
   ```bash
   git clone https://github.com/jetrervp/python_project
   cd REPOSITORY
   ```
2. Создайте и активируйте виртуальное окружение:
   ```bash
   python -m venv venv
   source venv/bin/activate   # Linux / macOS
   venv\Scripts\activate      # Windows
   ```
3. Установите зависимости:
   ```bash
   pip install -r requirements.txt
   ```
4. Скопируйте `.env.example` в `.env` и заполните переменные:
   - `SECRET_KEY` — секретный ключ Django;
   - `DEBUG` — `True` для локального запуска;
   - `ALLOWED_HOSTS` — например, `127.0.0.1,localhost`;
   - `DEMO_PASSWORD` — пароль демонстрационного пользователя.
5. Примените миграции и создайте администратора:
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   ```
6. Загрузите курсы и демонстрационные данные:
   ```bash
   python manage.py update_rates
   python manage.py load_demo
   ```
7. Запустите сервер:
   ```bash
   python manage.py runserver
   ```
8. Откройте http://127.0.0.1:8000/

## Демонстрационный вход

Логин: `demo`. Пароль: значение `DEMO_PASSWORD` из `.env`.

## Тесты

```bash
python manage.py test
```
