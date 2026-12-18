# MusicMusic

A Django and SQLite music shop co-created by Harish Katta and Abdullah Albadry. Abdullah finalised the [original project](https://github.com/albadra2/music-shop-django). This portfolio edition removes the development database and shared demo login and reads the Django key from the environment.

Browse by genre, inspect an album, add it to a basket and sign in for checkout. Staff can create and edit albums. This is a local demonstration with sample inventory.

[Download the full source](MusicMusic-source.zip) and extract the MusicMusic folder. [Browse the source](Source.md) to review the code without downloading it.

## Run locally with PowerShell and Python 3.12 or 3.13

    python -m venv .venv
    .venv\Scripts\python -m pip install -r requirements.txt
    $env:DJANGO_SECRET_KEY = python -c "import secrets; print(secrets.token_urlsafe(50))"
    .venv\Scripts\python manage.py migrate
    .venv\Scripts\python manage.py runserver

Open http://127.0.0.1:8000/ and create a local account. To manage the catalogue, run manage.py createsuperuser with the same interpreter. Keep debug mode confined to local development.
