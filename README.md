# Live Sensor Monitor

A Django web application for registering sensors, recording sensor readings, defining threshold limits, and viewing live sensor data through a centralized dashboard.

## Features

- User registration and login
- Sensor registration and editing
- Temperature, humidity, CO2, motion, and pressure sensor categories
- Minimum and maximum threshold configuration
- Sensor data display and threshold checks
- Django admin integration
- Responsive HTML/CSS dashboard templates

## Technology

- Python 3
- Django 3.0
- SQLite
- HTML, CSS, and JavaScript
- WhiteNoise
- Gunicorn

## Project Structure

- `manage.py` - Django management entry point
- `esp/` - sensor models, forms, views, URLs, and threshold checks
- `esptest/` - Django project settings and URL configuration
- `templates/` - login, registration, dashboard, and sensor pages
- `static/` - CSS and JavaScript assets
- `db.sqlite3` - local development database

## Getting Started

Create and activate a virtual environment, then install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/bin/activate
pip install -r requirements.txt
```

Apply database migrations and start the development server:

```bash
python manage.py migrate
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in a browser.

## Django Admin

Create an administrator account:

```bash
python manage.py createsuperuser
```

Then open `http://127.0.0.1:8000/admin/`.

## Production Notes

The included settings and database are intended for local development or the original Heroku deployment. Before public deployment, replace the secret key, restrict `ALLOWED_HOSTS`, use environment variables for configuration, disable debug mode, and use a managed database instead of the committed SQLite file.
