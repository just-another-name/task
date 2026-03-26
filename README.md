# API бронирования слотов с горячим кешем и защитой от оверсела

## Установка и запуск

### 1. Клонировать репозиторий
```
https://github.com/just-another-name/hold.git
```

### 2. Перейти в папку проекта
```
cd hold
```

### 3. Копировать .env
```
cp .env.example .env
```

### 4. Настроить подключение к базе и прочие параметры в `.env`

### 5. Запустить миграции
```
php artisan migrate
```

### 6. Запустить проект
```
php artisan serve
```
Проект будет доступен на `http://localhost:8000`.

## Тестирование

### 1. Создание задачи
```
curl -X POST http://127.0.0.1:8000/tasks -H "Content-Type: application/json" -d "{\"title\":\"Новая задача\",\"description\":\"Описание задачи\",\"status\":\"pending\"}"
curl -X POST http://127.0.0.1:8000/tasks -H "Content-Type: application/json" -d "{\"title\":\"Выполняемая задача\",\"description\":\"Ещё одно описание\",\"status\":\"in_progress\"}"
```

### 2. Просмотр списка задач
```
curl http://127.0.0.1:8000/tasks
```

### 3. Просмотр одной задачи
```
curl http://127.0.0.1:8000/tasks/1
```

### 4. Обновление задачи
```
curl -X PUT http://127.0.0.1:8000/tasks/1 -H "Content-Type: application/json" -d "{\"title\":\"Выполненная задача\",\"status\":\"done\"}"
```

### 5. Удаление задачи
```
curl -X DELETE http://127.0.0.1:8000/tasks/2```
