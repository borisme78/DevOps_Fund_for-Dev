# Практична робота: Docker Compose

## Мета роботи

Контейнеризувати застосунок для керування товарами з React-фронтендом і Python API, налаштувати спільний запуск через Docker Compose та збереження даних між пересозданнями контейнерів.

## Що було зроблено

### 1. Підготовка застосунку

У каталозі [`docker_compose_task`](docker_compose_task/) розміщено два компоненти:

- **Frontend** — React-застосунок для перегляду, додавання, редагування та видалення товарів.
- **Backend** — REST API на Flask із Flask-RESTful, Flask-Cors і Peewee для роботи з SQLite.

```text
11_Docker_Compose/
├── README.md
├── note.md
└── docker_compose_task/
    ├── compose.yaml
    ├── python-backend/
    │   ├── Dockerfile
    │   ├── requirements.txt
    │   ├── app.py
    │   └── db.py
    └── react/
        ├── Dockerfile
        ├── .dockerignore
        ├── package.json
        ├── package-lock.json
        ├── public/
        └── src/
```

### 2. Контейнеризація backend

У [`python-backend/Dockerfile`](docker_compose_task/python-backend/Dockerfile) налаштовано:

- базовий образ `python:3.10-slim`;
- встановлення залежностей із `requirements.txt`;
- копіювання `app.py` та `db.py`;
- створення таблиці командою `python db.py` перед запуском API;
- запуск Flask на `0.0.0.0:5000` усередині контейнера.

У `db.py` шлях до SQLite береться зі змінної середовища `DATABASE_PATH`. У Compose задано `/data/products.db`.

### 3. Контейнеризація frontend

У [`react/Dockerfile`](docker_compose_task/react/Dockerfile) використано образ `node:22-bookworm-slim`. Залежності встановлюються через `npm ci`, після чого застосунок запускається командою `npm start` на `0.0.0.0:3000` у режимі розробки.

У [`.dockerignore`](docker_compose_task/react/.dockerignore) виключено `node_modules`, `build`, `.git`, локальні `.env`-файли та службові файли.

### 4. Налаштування Docker Compose

У [`compose.yaml`](docker_compose_task/compose.yaml) описано проєкт `products-app` із сервісами `backend` і `frontend`. Образи збираються з локальних Dockerfile та мають назви `backend:latest` і `frontend:latest`.

| Компонент | Налаштування |
|---|---|
| Backend | `127.0.0.1:8000` на хості → порт `5000` контейнера |
| Frontend | `127.0.0.1:3000` на хості → порт `3000` контейнера |
| URL API для React | `REACT_APP_BASE_URL=http://127.0.0.1:8000/api` |
| Файл SQLite | `/data/products.db` у backend-контейнері |
| Збереження даних | Іменований том `products_data`, підключений до `/data` |
| Порядок запуску | `frontend` залежить від `backend` через `depends_on` |

Запити до API виконує JavaScript у браузері, тому URL містить адресу хоста `127.0.0.1:8000`. Обидва опубліковані порти доступні локально на машині, де працює Docker. Окремий `.env` для запуску через Compose не потрібен: адресу API задано в `environment`.

`depends_on` задає порядок запуску контейнерів; перевірку готовності API в поточній конфігурації не налаштовано.

## Запуск

Потрібні встановлений і запущений Docker та Docker Compose з командою `docker compose`.

З кореня репозиторію:

```bash
cd 11_Docker_Compose/docker_compose_task
docker compose config
docker compose up -d --build
docker compose ps
```

Після запуску відкрити:

- Frontend: <http://127.0.0.1:3000>.
- Список товарів через API: <http://127.0.0.1:8000/api/products>.

Під час першого запуску створюється порожня таблиця товарів. Товари можна додати через інтерфейс або API. Для додавання демонстраційних записів:

```bash
docker compose exec backend python db.py -a
```

Повторне виконання цієї команди додає демонстраційні записи ще раз.

## Перевірка роботи

Отримати список товарів і додати товар через API:

```bash
curl http://127.0.0.1:8000/api/products

curl -i -X POST http://127.0.0.1:8000/api/products \
  -H 'Content-Type: application/json' \
  -d '{"name":"Tea","price":45}'
```

У браузері перевірити появу товару, зміну назви й ціни через **Edit** та видалення через **Delete**.

Для перевірки збереження даних додати товар, пересоздати контейнери та знову отримати список:

```bash
docker compose down
docker compose up -d
curl http://127.0.0.1:8000/api/products
```

Звичайний `docker compose down` зберігає том із SQLite, тому доданий товар має залишитися після повторного запуску.

## Керування застосунком

Усі команди виконуються з каталогу `docker_compose_task`.

```bash
# Перегляд логів обох сервісів
docker compose logs -f

# Перегляд записів у базі даних
docker compose exec backend python db.py -p

# Зупинка та видалення контейнерів зі збереженням даних у томі
docker compose down
```

## Теоретичні матеріали

[Конспект презентації: Docker Compose, Kubernetes і Minikube](note.md).
