# Практична робота: REST API — React frontend + Python backend

## Мета роботи

1. Завантажити, встановити й налаштувати REST API застосунок: **frontend на React** і **backend** (обрано **Python / Flask**) з репозиторіїв `devops-fundamentals-templates`.
2. Перевірити роботу API за допомогою **curl**.
3. \* Протестувати серверну частину в **Postman**.
4. \*\* Виконати все на **локальному комп'ютері** (без KillerCoda).

## Середовище

| Компонент | Значення |
|---|---|
| ОС | macOS (локальний ПК) |
| Backend | Python 3.12, Flask, Flask-RESTful, SQLite (peewee) — порт `5000` |
| Frontend | Node.js + npm, React 18 (react-scripts) — порт `3000` |
| Тестування | curl, Postman |

Шаблони:

- Frontend: <https://github.com/devops-fundamentals-templates/react>
- Backend: <https://github.com/devops-fundamentals-templates/python-backend>

Код виконаного завдання — у підмодулі [`07_devops_task_api`](../07_devops_task_api) (репозиторій <https://github.com/borisme78/devops-api-task>).

---

## Що було зроблено

### 1. Backend (Python / Flask)

Клонував репозиторій, створив віртуальне середовище, встановив залежності, заповнив БД тестовими даними та запустив сервер:

```bash
git clone https://github.com/devops-fundamentals-templates/python-backend.git
cd python-backend

python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

python db.py -a      # створити products.db і додати тестові товари
python app.py        # запуск API на http://localhost:5000
```

Ендпоінти API:

| Метод | URL | Дія |
|---|---|---|
| `GET` | `/api/products` | Список усіх товарів |
| `POST` | `/api/products` | Додати товар |
| `GET` | `/api/products/<id>` | Отримати товар за id |
| `DELETE` | `/api/products/<id>` | Видалити товар |

### 2. Тестування через curl

```bash
# Усі товари
curl -i http://localhost:5000/api/products

# Додати товар
curl -i -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Tea","price":45}'

# Один товар
curl -i http://localhost:5000/api/products/1

# Видалити товар
curl -i -X DELETE http://localhost:5000/api/products/1
```

### 3. Тестування в Postman (\*)

- `GET http://localhost:5000/api/products` — отримав список товарів у JSON, статус `200 OK`.
- `POST http://localhost:5000/api/products` → **Body → raw → JSON**:

  ```json
  {"name": "Laptop", "price": 15000}
  ```

  новий товар з'явився в списку.
- `GET` / `DELETE http://localhost:5000/api/products/<id>` — робота з окремим товаром.

### 4. Frontend (React)

В окремому терміналі (backend має працювати):

```bash
git clone https://github.com/devops-fundamentals-templates/react.git
cd react

npm install
cp .env.example .env     # REACT_APP_BASE_URL=http://localhost:5000/api
npm start                # http://localhost:3000
```

У браузері на `http://localhost:3000` відкрилась адмін-панель магазину: товари завантажуються з API, можна додавати й видаляти їх — зміни видно і через `curl /api/products`.

### 5. Локальний запуск (\*\*)

Усі кроки виконано на локальному ПК (macOS), без KillerCoda. Backend і frontend працюють одночасно у двох терміналах:

| Сервіс | Адреса |
|---|---|
| Backend API | <http://localhost:5000/api/products> |
| Frontend | <http://localhost:3000> |

---

## Теоретичні матеріали

[Конспект презентації: архітектура вебзастосунків і REST API](note.md).
