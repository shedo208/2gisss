# 🎓 College Analytics — Django Admin Dashboard

## Быстрый старт

### 1. Установите зависимости
```bash
pip install django django-unfold
```

### 2. Примените миграции
```bash
python manage.py migrate
```

### 3. Заполните базу тестовыми данными
```bash
python manage.py seed_data
```

### 4. Запустите сервер
```bash
python manage.py runserver
```

---

## 🔐 Доступ

| Страница | URL | Логин | Пароль |
|---|---|---|---|
| Страница входа | http://127.0.0.1:8000/ | admin | admin123 |
| Дашборд аналитики | http://127.0.0.1:8000/dashboard/ | admin | admin123 |
| **Django Admin Panel** | http://127.0.0.1:8000/admin/ | admin | admin123 |

---

## 📂 Структура проекта

```
college_project/
├── manage.py               ← запуск Django
├── config/
│   ├── settings.py         ← настройки (БД, тема, unfold)
│   └── urls.py             ← URL-маршруты
├── analytics/
│   ├── models.py           ← модели данных
│   ├── admin.py            ← настройка Django Admin
│   ├── views.py            ← Python-логика дашборда
│   ├── urls.py             ← URL аналитики
│   └── management/commands/
│       └── seed_data.py    ← команда заполнения БД
├── templates/analytics/
│   ├── login.html          ← страница входа
│   └── dashboard.html      ← главный дашборд (ваш index.html → Django template)
├── static/
│   ├── css/dashboard.css   ← ваши стили
│   └── js/dashboard.js     ← ваши графики Chart.js
└── db.sqlite3              ← база данных SQLite
```

---

## ⚙️ Django Admin Panel — что доступно

- **Отзывы** — добавить/изменить/удалить отзывы с 2GIS и Instagram
- **Публикации Instagram** — управление постами, лайками, охватом
- **Ежемесячная статистика** — данные для графиков трендов
- **Конкуренты** — список колледжей для сравнения
- **Рекомендации** — задачи по улучшению (с приоритетами)
- **Пользователи** — управление доступом к панели

---

## 🎨 Технологии

- **Backend**: Python 3.12 + Django 6.0
- **Admin Theme**: django-unfold (тёмная тема)
- **Frontend**: HTML/CSS/JS + Chart.js
- **База данных**: SQLite (можно заменить на PostgreSQL)
