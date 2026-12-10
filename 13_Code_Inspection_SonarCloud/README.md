# Advanced Task: SonarQube та SonarScanner у Docker

[Розділ курсу](https://lms.softserve.university/course/section.php?id=2000029) · [Конспект](note.md)

## Мета роботи

Налаштувати SonarQube та SonarScanner локально через Docker і виконати статичний аналіз Python-проєкту.

## Що я зробив

Для практичної обрав **Python**, створив fork навчального репозиторію на GitHub та клонував його на MacBook у каталог `/Users/boris/Desktop/dev_task_sonarqube_python`. Мій репозиторій — [borisme78/dev_task_sonarqube_python](https://github.com/borisme78/dev_task_sonarqube_python).

1. Підготував Python-проєкт із файлами `app.py`, `db.py` і `requirements.txt`.
2. У каталозі `sonarqube-server` налаштував `docker-compose.yml` із сервісами **SonarQube Community** та **PostgreSQL**. Задав JDBC-підключення, спільну мережу `sonar_network` і томи для даних.
3. Виконав `docker compose up -d`. Після початкової помилки з’єднання з Docker daemon повторний запуск створив мережу, томи та запустив обидва контейнери.
4. Відкрив `http://localhost:9000`, створив локальний проєкт із ключем **`python-devops-task`** та згенерував токен аналізу (`sqp_…`) для авторизації сканера.
5. Запустив **SonarScanner CLI у Docker-контейнері**, підключивши його до `sonarqube-server_sonar_network` і передавши каталог коду як `/usr/src`.
6. Отримав у логах **`ANALYSIS SUCCESSFUL`** та **`EXECUTION SUCCESS`**. У логу зазначено аналіз двох source-файлів і коміт `71e7a2a17c97c5784de29ccbe801e559ff6c7477`.
7. Відкрив результат у браузері на `http://localhost:9000/project/overview?id=python-devops-task` та перевірив метрики проєкту.

## Результати аналізу

| Показник | Фактичний результат |
|---|---|
| Проєкт | `python-devops-task` |
| Quality Gate | **Passed — All conditions passed** |
| Lines of code | **138** |
| Issues, overall code | **3** |
| Security issues | **3** |
| Duplications, overall code | **0.0%** |
| Coverage, overall code | **0.0%** |
| Загальний час запуску сканера | **29.529 s** |

Переглянув статус Quality Gate, зауваження безпеки, дублювання та покриття коду тестами.

## Використані файли та команди

### 1. Клонування репозиторію

Клонував власний fork і створив каталог для конфігурації сервера:

```bash
git clone https://github.com/borisme78/dev_task_sonarqube_python.git
cd dev_task_sonarqube_python
mkdir -p sonarqube-server
```

### 2. Налаштування Docker Compose

Створив файл `sonarqube-server/docker-compose.yml` із двома сервісами:

```yaml
services:
  sonarqube:
    image: sonarqube:community
    ports:
      - "9000:9000"
      - "9092:9092"
    depends_on:
      - db
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://db:5432/sonar
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: sonar
    volumes:
      - sonarqube_conf:/opt/sonarqube/conf
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_logs:/opt/sonarqube/logs
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_bundled-plugins:/opt/sonarqube/lib/bundled-plugins
    networks:
      - sonar_network

  db:
    image: postgres:12
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: sonar
      POSTGRES_DB: sonar
    volumes:
      - postgresql:/var/lib/postgresql
      - postgresql_data:/var/lib/postgresql/data
    networks:
      - sonar_network

volumes:
  sonarqube_conf:
  sonarqube_data:
  sonarqube_logs:
  sonarqube_extensions:
  sonarqube_bundled-plugins:
  postgresql:
  postgresql_data:

networks:
  sonar_network:
```

`SONAR_JDBC_URL` задає підключення SonarQube до PostgreSQL за ім’ям сервісу `db`. Обидва сервіси використовують спільну Docker-мережу; volumes зберігають дані після видалення контейнерів. `depends_on` задає порядок запуску, але сам по собі не перевіряє готовність PostgreSQL приймати підключення.

### 3. Запуск сервісів

Запустив SonarQube та PostgreSQL із кореня Python-проєкту:

```bash
docker info
docker compose -f sonarqube-server/docker-compose.yml config --quiet
docker compose -f sonarqube-server/docker-compose.yml up -d
docker compose -f sonarqube-server/docker-compose.yml ps
docker compose -f sonarqube-server/docker-compose.yml logs --tail 100 sonarqube
```

`up -d` створює та запускає сервіси у фоні; `ps` показує стан контейнерів, а `logs` — повідомлення сервера.

### 4. Налаштування проєкту у SonarQube

Відкрив `http://localhost:9000`, створив локальний проєкт із ключем `python-devops-task` та згенерував токен аналізу для авторизації сканера.

### 5. Запуск SonarScanner

Запустив одноразовий контейнер сканера у спільній мережі із сервером та підключив каталог Python-проєкту до `/usr/src`. У команді нижче токен передається через змінну середовища; введення виконується у Bash:

```bash
bash
cd /Users/boris/Desktop/dev_task_sonarqube_python
read -r -s -p 'Local SonarQube token: ' SONAR_TOKEN
printf '\n'
export SONAR_TOKEN

docker run --rm \
  --network sonarqube-server_sonar_network \
  --env SONAR_HOST_URL=http://sonarqube:9000 \
  --env SONAR_TOKEN \
  --volume "$PWD:/usr/src" \
  sonarsource/sonar-scanner-cli \
  -Dsonar.projectKey=python-devops-task \
  -Dsonar.sources=.

unset SONAR_TOKEN
```

`--rm` прибирає одноразовий контейнер сканера після завершення. У спільній Docker-мережі сервер доступний за ім’ям сервісу **`sonarqube`**, тому сканер використовує `http://sonarqube:9000`; браузер на macOS — `http://localhost:9000`. Токен передається через середовище без запису значення в команду.

`--volume "$PWD:/usr/src"` відповідає `-v "$(pwd):/usr/src"`: поточний каталог хоста стає доступним у контейнері. `sonar.sources=.` задає корінь проєкту як область аналізу; у виконаній роботі сканер обробив Python-файли `app.py` і `db.py`.

### 6. Перевірка результату

Сканер завершив роботу повідомленнями `ANALYSIS SUCCESSFUL` та `EXECUTION SUCCESS`. Переглянув результат у dashboard проєкту `python-devops-task`: Quality Gate — **Passed**, 3 security issues, 0.0% duplication та 0.0% coverage.

### 7. Зупинка середовища

Команда зупинки контейнерів зі збереженням даних у volumes, з кореня Python-проєкту:

```bash
docker compose -f sonarqube-server/docker-compose.yml down
```

`down` зупиняє й видаляє контейнери та мережу Compose-проєкту. Іменовані volumes з даними зберігаються.
