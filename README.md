# API для Yatube

REST API для социальной сети публикаций Yatube на Django REST Framework и JWT-аутентификации: посты, группы, комментарии, подписки и документация Redoc.

## Установка и запуск

1. Клонируйте репозиторий: `git clone [https://github.com/skripai3777-debug/api-final-yatube.git](https://github.com/skripai3777-debug/api-final-yatube.git)` и перейдите в `cd api-final-yatube`.
2. Создайте и активируйте виртуальное окружение (`python -m venv venv`, `source venv/Scripts/activate`) и установите зависимости: `pip install -r requirements.txt`.
3. Выполните миграции (`python yatube_api/manage.py migrate`) и запустите сервер (`python yatube_api/manage.py runserver`).
4. Документация Redoc доступна по адресу `[http://127.0.0.1:8000/redoc/](http://127.0.0.1:8000/redoc/)`.

## Примеры запросов

- Получение JWT-токена: `POST /api/v1/jwt/create/` (`{"username": "user", "password": "password"}`).
- Получение постов с пагинацией: `GET /api/v1/posts/?limit=10&offset=0`.
- Создание поста: `POST /api/v1/posts/` с заголовком `Authorization: Bearer <access_token>` и телом `{"text": "Текст", "group": 1}`.
- Подписки: `GET /api/v1/follow/?search=username` и `POST /api/v1/follow/` (`{"following": "username"}`) с заголовком `Authorization: Bearer <access_token>`.
