# FastAPI Streaming Platform
Проект пользовательской платформы на FastAPI с аутентификацией пользователей и управлением товарами.

## v003 Deploy
https://appfast-1.onrender.com

# 🚀 Функциональность
✅ Регистрация и аутентификация пользователей

✅ Управление пользовательскими профилями

✅ Создание и управление стримами

✅ JWT-токены для авторизации

✅ REST API с документацией Swagger

✅ SQLite база данных

# 🛠 Технологии
FastAPI - современный веб-фреймворк

SQLAlchemy - ORM для работы с БД

SQLite - база данных

Pydantic - валидация данных

Uvicorn - ASGI сервер

JWT - аутентификация

# 📦 Установка и запуск

1. Клонирование репозитория
2. git clone <(https://github.com/Gabryelf/AppFast)>
cd AppFast
4. Создание виртуального окружения
bash
python -m venv venv
source venv/bin/activate  # Linux/MacOS
venv\Scripts\activate     # Windows
5. Установка зависимостей
bash
pip install -r requirements.txt
6. Настройка базы данных
bash
python scripts/recreate_db.py
7. Запуск приложения
bash
uvicorn app.main:app --reload
Приложение будет доступно по адресу: http://localhost:8000

📚 API Документация
После запуска доступны:

Swagger UI: http://localhost:8000/docs

ReDoc: http://localhost:8000/redoc

🔐 API Эндпоинты
Аутентификация
POST /login - вход пользователя

POST /user - регистрация нового пользователя

Пользователи
GET /user/{id} - получение информации о пользователе

PUT /user/{id} - обновление профиля пользователя

Стримы
GET /streams - список всех стримов

POST /stream - создание нового стрима

GET /stream/{id} - информация о стриме

PUT /stream/{id} - обновление стрима

🗄 Структура проекта
![Структура проекта](screens/2025-11-28_21-50-08.png)

### Инициализация приложения main.py
![Инициализация приложения](screens/2025-11-28_01-00-16.png)

### Схема роутеров handlers.py
![Роутеры](screens/2025-11-28_01-01-18.png)

### Обновление роутеров handlers.py
![Роутеры](screens/2025-11-28_01-01-34.png)

### Формы pydantic forms.py
![Роутеры](screens/2025-11-28_01-01-49.png)

### Конфиг с путями config.py
![Роутеры](screens/2025-11-28_01-02-03.png)

### Модели для sqlalchemy models.py
![Роутеры](screens/2025-11-28_01-02-20.png)

### Модели через SQL models.py
![Роутеры](screens/2025-11-28_01-02-39.png)

### База данных через sqlite3 create_db.py
![Роутеры](screens/2025-11-28_01-03-46.png)

### Проверка и хеширование пароля utils.py
![Роутеры](screens/2025-11-28_01-02-58.png)

### Ручное тестирование Swagger
![Swagger](screens/swager_test.png)

![Swagger](screens/swager_test2.png)

![Swagger](screens/2025-11-30_14-40-33.png)

# 🔧 Разработка
Добавление новых эндпоинтов
Добавьте модель в models.py

Создайте Pydantic схему в forms.py

Добавьте обработчик в handlers.py

Протестируйте через Swagger UI

## Работа с миграциями
Для изменения структуры БД:

Внесите изменения в модели

# 🤝 Вклад в проект
Форкните репозиторий

Создайте ветку для фичи (git checkout -b feature/AmazingFeature)

Закоммитьте изменения (git commit -m 'Add some AmazingFeature')

Запушьте ветку (git push origin feature/AmazingFeature)

Откройте Pull Request

# 👥 Авторы
Gabryelf - Initial work

# 🙏 Благодарности
FastAPI сообществу

