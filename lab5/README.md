# Лабораторна робота №5. Автоматизація за допомогою GitHub Actions

[![Python application](https://github.com/mmytnyk2023-bit/Testing/actions/workflows/python-app.yml/badge.svg?branch=main)](https://github.com/mmytnyk2023-bit/Testing/actions/workflows/python-app.yml)
[![Lab 5 — запуск програми](https://github.com/mmytnyk2023-bit/Testing/actions/workflows/lab5.yml/badge.svg?branch=main)](https://github.com/mmytnyk2023-bit/Testing/actions/workflows/lab5.yml)

[![Покриття під час запуску №1](https://img.shields.io/badge/coverage%20run%201-98%25-brightgreen)](img/06-result.jpg)

[Скріншоти для звіту](img/) · [Усі запуски](https://github.com/mmytnyk2023-bit/Testing/actions)

## Перевірка коду

[Python application](../.github/workflows/python-app.yml) перевіряє Flask-застосунок і тести з [lab4](../lab4) на Python 3.10 та 3.13. Після тестів можна переглянути звіт покриття в артефактах запуску.

## Ручний запуск

У [Lab 5 - Flask API](https://github.com/mmytnyk2023-bit/Testing/actions/workflows/lab5.yml) виберіть **Run workflow** і задайте параметр `check_api`. Якщо його увімкнено, додатковий крок перевіряє відповідь `GET /tasks` на порожній базі SQLite.

## Результати першої перевірки

- [pytest на Python 3.13](https://github.com/mmytnyk2023-bit/Testing/actions/runs/51859664656/job/160331432504) виконав 10 тестів. Усі пройшли. Покрито 42 із 43 інструкцій у `app.py`. Бейдж покриття показує значення саме цього запуску.
- [Ручний запуск](https://github.com/mmytnyk2023-bit/Testing/actions/runs/51859802798) з параметром `check_api=true` повернув `200 OK` і порожній список. GitHub пропустив крок `Explain skipped API check`, а потім виконав завдання `summary`.
- [Конфігурація cron](img/03-cron.jpg) задає п’ятницю о 22:51 UTC. У грудні це субота о 00:51 за київським часом.
