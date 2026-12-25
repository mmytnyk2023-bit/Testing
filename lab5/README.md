# Лабораторна робота №5. Автоматизація за допомогою GitHub Actions

[![Python application](https://github.com/mmytnyk2023-bit/Testing/actions/workflows/python-app.yml/badge.svg?branch=main)](https://github.com/mmytnyk2023-bit/Testing/actions/workflows/python-app.yml)
[![Lab 5 — запуск програми](https://github.com/mmytnyk2023-bit/Testing/actions/workflows/lab5.yml/badge.svg?branch=main)](https://github.com/mmytnyk2023-bit/Testing/actions/workflows/lab5.yml)

## Перевірка коду

[Python application](../.github/workflows/python-app.yml) перевіряє Flask-застосунок і тести з [lab4](../lab4) на Python 3.10 та 3.13. Після тестів можна переглянути звіт покриття в артефактах запуску.

## Ручний запуск

У [Lab 5](../.github/workflows/lab5.yml) виберіть **Run workflow** і задайте параметр `check_api`. Якщо його увімкнено, додатковий крок перевіряє відповідь `GET /tasks` на порожній базі SQLite.
