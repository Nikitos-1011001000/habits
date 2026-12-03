\# Habit Tracker



Сервис для формирования полезных привычек: пользователь создаёт привычки,

привязывает к ним вознаграждение или приятную привычку и получает напоминания

в Telegram в назначенное время.



\## Стек



Django + DRF, PostgreSQL, Redis, Celery (worker + beat), Nginx, Docker Compose.



\## Запуск одной командой



```bash

cp .env.example .env \&\& docker compose up --build



\## Настройка и запуск проекта локально



1\. Клонируйте репозиторий и перейдите в папку проекта:



&#x20;  ```bash

&#x20;  git clone git@github.com:ваш-логин/habit-tracker.git

&#x20;  cd habit-tracker

2\. Создайте файл окружения из шаблона:



bash

cp .env.example .env

Для локальной работы достаточно значений по умолчанию; при желании заполните токен Telegram-бота (TELEGRAM\_BOT\_TOKEN), чтобы приходили напоминания.



3\. Запустите всё одной командой:



bash

docker compose up --build

Команда сама поднимает контейнеры (Django, PostgreSQL, Redis, Celery worker, Celery beat, Nginx), применяет миграции и собирает статику — дополнительные шаги не нужны.



4\. Откройте API: 



Полезные команды:

посмотреть логи: docker compose logs -f web.



\## CI/CD: автоматический деплой на сервер

При пуше в ветку main GitHub Actions автоматически:



запускает линтер (flake8) и тесты Django;

проверяет, что Docker-образ собирается, а docker-compose.yml валиден;

при успешных проверках деплоит проект на сервер по SSH (git pull + docker compose up -d --build).

