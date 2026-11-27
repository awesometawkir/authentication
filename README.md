# Django authentication

A complete Django authentication flow you can copy into new projects.

## Use cases

- Starter for any Django site that needs user accounts
- Reference for email activation and password-reset flows

## Features

- Registration with email activation link
- Login / logout
- Edit profile
- Change password
- Password reset by email

## Tech stack

Python, Django

## Getting started

```bash
python -m venv .venv && source .venv/bin/activate
pip install django
python manage.py migrate
python manage.py runserver   # http://127.0.0.1:8000
```

## Usage

Configure EMAIL_* settings to send real activation mails (console backend works for testing).

## Project structure

- `authenticate/`: forms, views, templates
- `templates/password/`: reset flow

## Status

Learning project (2020).
