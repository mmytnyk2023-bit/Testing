# Звіт з лабораторної роботи №5

## Автоматизація за допомогою GitHub Actions

[![Python application](https://github.com/mmytnyk2023-bit/Testing/actions/workflows/python-app.yml/badge.svg?branch=main)](https://github.com/mmytnyk2023-bit/Testing/actions/workflows/python-app.yml) [![Lab 5 - Flask API](https://github.com/mmytnyk2023-bit/Testing/actions/workflows/lab5.yml/badge.svg?branch=main)](https://github.com/mmytnyk2023-bit/Testing/actions/workflows/lab5.yml) [![Покриття під час запуску №1](https://img.shields.io/badge/coverage%20run%201-98%25-brightgreen)](img/06-result.jpg)

**Мета роботи** — навчитися створювати workflow за шаблоном і вручну, налаштовувати тригери, передавати параметри, керувати послідовністю завдань та вимірювати покриття коду тестами.

**Об’єкт перевірки** — [Flask-застосунок](../lab4/app.py) із лабораторної роботи №4. Він зберігає завдання в SQLite та експортує дані в JSON. Для перевірки використано [10 тестів pytest](../lab4/test_app.py).

## Хід роботи

### 1. Створення workflow за шаблоном

У вкладці [Actions](https://github.com/mmytnyk2023-bit/Testing/actions) вибрано шаблон **Python application**. Кнопка **Configure** відкрила редактор файлу [python-app.yml](../.github/workflows/python-app.yml). Початкову версію шаблону збережено окремим комітом із позначкою `[skip ci]`, щоб спершу додати залежності застосунку.

![Вибір шаблону Python application у GitHub Actions](img/01-template.jpg)

*Рисунок 1. Вибір шаблону Python application у GitHub Actions*

### 2. Запуск програми та тестів

У шаблоні налаштовано робочу папку `lab4`. Після отримання коду через `actions/checkout` кожне завдання встановлює свою версію Python, Flask, pytest, pytest-cov і flake8. Далі flake8 перевіряє код, а команда `python app.py` запускає файл попередньої роботи.

Матриця створює два незалежні завдання. Завдяки `fail-fast: false` помилка в одному з них не скасовує інше.

~~~yaml
strategy:
  fail-fast: false
  matrix:
    python: ['3.10', '3.13']
~~~

Перевірка запускається під час pull request до `main` або після push у `main` зі змінами Python-файлів у `lab4` чи `lab5` або самого `python-app.yml`. Оновлення скріншотів і README не запускає тести повторно.

~~~bash
python -m pytest -v test_app.py --cov=app --cov-report=term-missing --cov-report=xml:coverage.xml
~~~

![Виконання тестів створення, читання, експорту й видалення завдань](img/05-pytest.jpg)

*Рисунок 2. Виконання тестів створення, читання, експорту й видалення завдань*

### 3. Покриття коду та Codecov

У [журналі Python 3.13](https://github.com/mmytnyk2023-bit/Testing/actions/runs/51859664656/job/160331432504) зафіксовано 10 успішних тестів. Із 43 виконуваних інструкцій тести охопили 42. Після округлення це **98%**. Журнал також містить 19 попереджень, зокрема про незакриті з’єднання SQLite.

![Підсумок pytest і запис результату у coverage.xml](img/06-result.jpg)

*Рисунок 3. Підсумок pytest і запис результату у coverage.xml*

Завдання `report` має залежність `needs: test`, тому починається після успішного завершення обох перевірок. Воно отримує артефакт `lab5-coverage` із результатом Python 3.13 і передає XML-файл у Codecov через OIDC.

![Налаштування залежності needs та кроку завантаження в Codecov](img/02-coverage.jpg)

*Рисунок 4. Налаштування залежності needs та кроку завантаження в Codecov*

Під час [першого запуску](https://github.com/mmytnyk2023-bit/Testing/actions/runs/51859664656) GitHub зберіг артефакт, але Codecov повернув `Repository not found`. Через це [крок публікації](https://github.com/mmytnyk2023-bit/Testing/actions/runs/51859664656/job/160331568131) завершився помилкою. Бейдж 98% відображає вимірювання pytest-cov для цього запуску.

### 4. Ручний запуск і розклад

Для другого workflow [lab5.yml](../.github/workflows/lab5.yml) задано назву **Lab 5 - Flask API**. Тригер `workflow_dispatch` приймає логічний параметр `check_api`. За замовчуванням додаткова перевірка вимкнена.

~~~yaml
on:
  workflow_dispatch:
    inputs:
      check_api:
        description: Check GET /tasks
        type: boolean
        default: false
  schedule:
    - cron: '51 22 * * 5'
~~~

Вираз cron задає п’ятницю о 22:51 UTC. У грудні це субота о 00:51 за київським часом. Для подій за розкладом умова `github.run_number <= 2` обмежує виконання завдання першими двома номерами запусків workflow. Перший запуск був ручним. На момент перевірки подія `schedule` у журналі ще не з’явилася.

![Налаштування параметра check_api і розкладу cron](img/03-cron.jpg)

*Рисунок 5. Налаштування параметра check_api і розкладу cron*

У меню **Run workflow** вибрано гілку `main` та встановлено прапорець **Check GET /tasks**. Так у workflow передано `check_api=true`.

![Передавання параметра під час ручного запуску](img/04-manual.jpg)

*Рисунок 6. Передавання параметра під час ручного запуску*

### 5. Умови та залежності між завданнями

Крок `Check GET /tasks` виконується, коли ввімкнено параметр або надійшла подія за розкладом.

~~~yaml
if: inputs.check_api || github.event_name == 'schedule'
~~~

Тестовий клієнт Flask створив порожню тимчасову базу SQLite та виконав запит `GET /tasks`. Сервер повернув код `200` і порожній список `[]`. GitHub пропустив крок `Explain skipped API check`, оскільки він призначений для ручного запуску з вимкненою перевіркою.

![Відповідь GET /tasks і пропущений крок з протилежною умовою](img/08-condition.jpg)

*Рисунок 7. Відповідь GET /tasks і пропущений крок з протилежною умовою*

Завдання `summary` містить `needs: program`. Воно дочекалося завершення `program` і записало результат у `GITHUB_STEP_SUMMARY`. [Ручний запуск](https://github.com/mmytnyk2023-bit/Testing/actions/runs/51859802798) завершився успішно за 37 секунд.

![Послідовне виконання Run lab4 application і summary](img/07-jobs.jpg)

*Рисунок 8. Послідовне виконання Run lab4 application і summary*

## Результати роботи

| Перевірка | Результат |
| --- | --- |
| Матриця Python 3.10 і 3.13 | Обидва завдання пройшли |
| Покриття app.py | 42 із 43 інструкцій, 98% |
| Звіт coverage.xml | Збережено в артефактах GitHub Actions |
| Публікація в Codecov | Сервіс повернув `Repository not found` |
| Ручний запуск із параметром | Успішний, умова `if` спрацювала |
| Запуск за розкладом | Розклад налаштовано, виконання ще не підтверджено |

![Два workflow та статуси їхніх перших запусків у вкладці Actions](img/09-actions.jpg)

*Рисунок 9. Два workflow та статуси їхніх перших запусків у вкладці Actions*

## Висновок

Під час роботи налаштовано два workflow для автоматичної перевірки Python-коду та ручного запуску Flask-застосунку. Матриця дала змогу перевірити сумісність із двома версіями Python, а параметр `check_api` — керувати виконанням окремого кроку. Тести охопили 98% коду. Збережений XML-звіт дає змогу переглянути покриття навіть за невдалої публікації в Codecov.
