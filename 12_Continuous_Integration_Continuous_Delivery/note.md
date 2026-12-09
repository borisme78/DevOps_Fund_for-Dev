# 12 Continuous Integration / Continuous Delivery

Конспект презентації **«CI/CD. GitHub Action»**, SoftServe Academy, **52 слайди**. Джерело: `CI-CD_GitAction3.pdf`.

План: **CI/CD → GitHub Actions → перший workflow → події та YAML → secrets → runners → Marketplace → приклад Java/Maven**.

> Основний матеріал викладено за презентацією. Уточнення до неточних або застарілих слайдів позначено окремо. Версії actions у повних прикладах оновлено за офіційними репозиторіями; практичні завдання зі слайдів описано як навчальний матеріал.

## 1. Що таке CI/CD pipeline

**CI/CD pipeline** — послідовність автоматизованих етапів перевірки, збирання та доставки змін у програмному забезпеченні.

Мета — швидше доставляти функціональність користувачам, отримувати зворотний зв’язок про помилки та зменшувати кількість ручних операцій.

Типовий цикл зі слайдів 4–10:

```text
Розробка локально → push у спільний репозиторій → build → tests
                                                         ↓
Наступні зміни ← production ← розгортання в UAT / staging
```

**Build** — підготовка застосунку до запуску: наприклад, компіляція Java-коду та створення JAR/WAR. **Deploy** — розміщення підготовленого застосунку в потрібному середовищі.

**UAT (User Acceptance Testing)** — приймальне тестування користувачами або представниками замовника. У презентації це окреме середовище перед production. **Production** — середовище, у якому застосунком користуються кінцеві користувачі.

### CI, Continuous Delivery та Continuous Deployment

| Підхід | Що відбувається | Перехід у production |
|---|---|---|
| **Continuous Integration, CI** — безперервна інтеграція | Зміни регулярно інтегрують у спільну кодову базу та перевіряють автоматичним збиранням і тестами | Сам по собі не передбачає розгортання |
| **Continuous Delivery** — безперервна доставка | Після CI зміни проходять подальші перевірки й залишаються готовими до випуску; на слайдах їх автоматично розгортають в UAT | Потрібне ручне рішення про випуск |
| **Continuous Deployment** — безперервне розгортання | Зміни, які пройшли необхідні перевірки, автоматично доходять до користувачів | Автоматичний |

**CD** може означати і Delivery, і Deployment — значення залежить від контексту. Головна відмінність між ними — наявність ручного рішення перед production.

Автоматичний запуск тестів дає швидкий зворотний зв’язок, але якість перевірки залежить від самих тестів.

## 2. Для чого потрібні GitHub Actions

**GitHub Actions** — платформа автоматизації в GitHub. Вона дозволяє описати процес у репозиторії та запускати його у відповідь на події.

Сценарії зі слайдів 11–15:

- збирання й тестування коду;
- створення та публікація пакетів;
- розгортання застосунків;
- автоматизація code review, роботи з гілками та issues;
- інтеграції зі сторонніми сервісами, наприклад повідомлення в Slack або передавання звітів про покриття тестами.

У презентації також згадано CircleCI, Travis CI та Jenkins як інші інструменти автоматизації CI/CD.

## 3. Основні поняття GitHub Actions

| Поняття | Значення |
|---|---|
| **Workflow** | Автоматизований процес, описаний у YAML-файлі; містить один або кілька jobs |
| **Event** | Подія, яка запускає workflow: наприклад, `push` або відкриття pull request |
| **Job** | Завдання з послідовністю steps, які виконуються на одному runner |
| **Step** | Окремий крок: shell-команда або виклик action |
| **Action** | Повторно використовуваний компонент для конкретної операції |
| **Runner** | Машина з агентом, який виконує job |

Зв’язок між поняттями:

```text
Event → Workflow
          ├── Job A → Runner → Step 1 → Step 2
          └── Job B → Runner → Step 1 → Step 2
```

Jobs без залежностей можуть виконуватися паралельно, якщо є доступні runners і дозволяють ліміти. Кроки всередині звичайного послідовного job виконуються один за одним.

**Уточнення:** runner призначається для job, а не окремо для кожного step. Кроки одного job мають спільне робоче середовище та можуть використовувати створені попередніми кроками файли.

## 4. Де зберігати workflow

Workflow-файли розміщують у каталозі **`.github/workflows/` у корені репозиторію**. Формат — YAML, розширення — `.yml` або `.yaml`.

```text
repository/
├── .github/
│   └── workflows/
│       ├── github-actions-demo.yml
│       └── ci.yml
├── src/
└── README.md
```

Кожен файл описує окремий workflow. Назва файлу довільна; поле `name` задає зрозумілу назву в інтерфейсі GitHub.

Навчальна послідовність зі слайдів 17–25:

1. Відкрити репозиторій і вкладку **Actions**.
2. Обрати створення власного workflow або вручну додати файл у `.github/workflows/`.
3. Записати YAML-конфігурацію та додати її до репозиторію комітом.
4. Створити подію, на яку налаштований workflow.
5. У **Actions** відкрити запуск, потрібний job і логи його кроків.

**Уточнення до слайдів:** саме додавання файлу не запускає будь-який workflow безумовно. Потрібні відповідна подія в `on` і виконання її фільтрів. Поле `name` необов’язкове. Правила описано в [довіднику синтаксису workflow](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax).

## 5. Перший workflow

Адаптований приклад зі слайдів 20–25. Файл: `.github/workflows/github-actions-demo.yml`.

```yaml
name: GitHub Actions Demo
run-name: Demo by ${{ github.actor }}

on:
  push:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  explore:
    name: Explore GitHub Actions
    runs-on: ubuntu-latest

    steps:
      - name: Show event
        run: echo "Event is ${{ github.event_name }}"

      - name: Check out repository
        uses: actions/checkout@v7

      - name: List repository files
        run: ls -la

      - name: Show runner OS
        run: echo "Runner OS is ${{ runner.os }}"
```

Що відбувається:

1. `push` запускає процес після надсилання змін; `workflow_dispatch` додає можливість ручного запуску.
2. GitHub призначає Ubuntu runner для job `explore`.
3. Перший крок виводить назву події.
4. `actions/checkout` завантажує код репозиторію в робочий каталог runner.
5. Наступні кроки показують файли й операційну систему.

Без checkout код репозиторію не з’являється в робочому каталозі лише через запуск workflow.

**Уточнення:** для ручного запуску через `workflow_dispatch` файл workflow має бути в основній гілці репозиторію. Джерело: [подія workflow_dispatch](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_dispatch).

У презентації використано `actions/checkout@v3`; тут версію оновлено за [офіційним репозиторієм checkout](https://github.com/actions/checkout).

## 6. Головні поля YAML

| Поле | Призначення |
|---|---|
| `name` | Назва workflow, job або step в інтерфейсі |
| `run-name` | Назва конкретного запуску workflow |
| `on` | Події та умови запуску |
| `jobs` | Набір завдань |
| `runs-on` | Тип runner для job |
| `steps` | Кроки job |
| `uses` | Виклик готового action |
| `with` | Вхідні параметри action |
| `run` | Shell-команда або багаторядковий скрипт |
| `if` | Умова виконання |
| `env` | Змінні середовища |
| `permissions` | Дозволи для `GITHUB_TOKEN` |

### `uses`, `with` і `run`

Приклад налаштування Java:

```yaml
- name: Set up JDK 17
  uses: actions/setup-java@v6
  with:
    distribution: zulu
    java-version: '17'

- name: Show Java version
  run: java -version
```

`uses` викликає action, а `with` передає його параметри. `run` виконує команду в shell. **В одному step не поєднують `uses` і `run`** — для цього створюють окремі кроки.

На слайдах 34–35 цей принцип показано через `actions/setup-node@v3`, Node.js 16, checkout іншого репозиторію з гілки `develop` та встановлення npm-залежностей. Версію середовища обирають відповідно до вимог проєкту; значення зі слайдів є частиною того прикладу.

Action можна підключити з репозиторію як `owner/repository@ref`, із локального каталогу або як Docker action. Частина після `@` указує версію, гілку чи commit SHA.

### Вирази та контексти

Синтаксис **`${{ ... }}`** дозволяє звертатися до даних запуску:

| Вираз | Значення |
|---|---|
| `${{ github.actor }}` | Користувач або застосунок, який ініціював запуск |
| `${{ github.event_name }}` | Назва події |
| `${{ github.repository }}` | Репозиторій у форматі `owner/repository` |
| `${{ github.ref }}` | Git ref запуску, наприклад `refs/heads/main` для push у `main` |
| `${{ github.workspace }}` | Робочий каталог job |
| `${{ runner.os }}` | Операційна система runner |
| `${{ job.status }}` | Поточний статус job |
| `${{ secrets.MY_TOKEN }}` | Значення secret з назвою `MY_TOKEN` |

## 7. Події запуску

### Push у вибрані гілки та ручний запуск

```yaml
on:
  push:
    branches:
      - main
      - jenk
  workflow_dispatch:
```

Це налаштування з практичного прикладу презентації: workflow реагує на push у `main` або `jenk`. `jenk` — назва гілки в прикладі, а не спеціальне слово GitHub.

### Відкриття та повторне відкриття pull request

```yaml
on:
  pull_request:
    types: [opened, reopened]
```

Цей список не містить `synchronize`, тому саме оновлення коду вже відкритого PR не є одним із зазначених тригерів. Для перевірки нових комітів у PR можна додати `synchronize`.

### Події review

```yaml
on:
  pull_request_review:
    types: [submitted, edited, dismissed]
```

У тексті слайда згадано всі три події, але в його YAML наведено лише `edited` і `dismissed`. Тут додано `submitted`, щоб приклад відповідав опису.

### Запуск після злиття pull request

```yaml
name: After merge

on:
  pull_request:
    types: [closed]

jobs:
  if_merged:
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest
    steps:
      - run: echo "The PR was merged"
```

Подія `closed` виникає і після злиття, і після закриття PR без злиття. Умова `merged == true` дозволяє виконати job лише в першому випадку.

Правила фільтрації: [події, що запускають workflow](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows).

## 8. Secrets і токени

**Secrets** — механізм зберігання конфіденційних значень для автоматизації: токенів, паролів, SSH-ключів.

На слайдах наведено створення secret у налаштуваннях репозиторію та звернення до нього через `${{ secrets.NAME }}`. Значення токенів не слід записувати безпосередньо в YAML або публікувати в репозиторії.

Приклад передавання власного secret у середовище кроку:

```yaml
- name: Run deployment script
  env:
    MY_TOKEN: ${{ secrets.MY_TOKEN }}
  run: ./deploy.sh
```

Це фрагмент для пояснення: скрипт `deploy.sh` має існувати у відповідному проєкті та використовувати змінну `MY_TOKEN`.

**`GITHUB_TOKEN`** — спеціальний токен, який GitHub надає для роботи workflow з репозиторієм. Власний `MY_TOKEN` і автоматичний `GITHUB_TOKEN` — різні значення. Наприклад, для читання коду в навчальних CI-прикладах задано:

```yaml
permissions:
  contents: read
```

### Приклад передавання збірки через SSH зі слайда 38

У презентації `appleboy/scp-action` використовують для копіювання `target/dev.war` на віддалений сервер.

| Параметр | Значення в прикладі |
|---|---|
| `host` | `${{ secrets.HOST }}` |
| `username` | `${{ secrets.USER }}` |
| `key` | `${{ secrets.SSH_PRIVATE_KEY }}` |
| `port` | `${{ secrets.PORT }}` |
| `source` | `target/dev.war` — файл збірки |
| `target` | `/root/deploy` — каталог призначення на сервері |
| `strip_components` | `1` — прибрати один початковий компонент шляху |

Перед таким кроком збірка має створити вказаний файл. Саме копіювання WAR ще не описує перезапуск або налаштування сервера застосунків.

На слайді action підключено через `@master`. Це посилання на рухому гілку; у власній конфігурації потрібно свідомо обрати конкретну версію action.

## 9. GitHub-hosted та self-hosted runners

| Тип | Де працює | Хто підтримує середовище |
|---|---|---|
| **GitHub-hosted** | На інфраструктурі GitHub | GitHub |
| **Self-hosted** | На власному комп’ютері, сервері, VM або в хмарі | Власник runner |

Приклади вибору runner:

```yaml
runs-on: ubuntu-latest
```

```yaml
runs-on: windows-latest
```

```yaml
runs-on: macos-latest
```

```yaml
runs-on: self-hosted
```

Self-hosted runner корисний, коли потрібні власні інструменти, доступ до внутрішньої мережі або спеціальна конфігурація машини.

Послідовність зі слайдів 39–42: у налаштуваннях репозиторію відкрити **Actions → Runners**, створити self-hosted runner, вибрати ОС та архітектуру, завантажити й налаштувати агент за інструкціями GitHub. Агент має працювати та мати зв’язок із GitHub, щоб отримувати jobs.

Програмне забезпечення runner відкрите: [actions/runner](https://github.com/actions/runner).

## 10. Marketplace та готові інтеграції

**GitHub Marketplace** — каталог інструментів для розширення процесів роботи в GitHub. На слайдах виділено **Actions** та **Apps**.

Приклади з презентації:

| Інструмент | Для чого використовується |
|---|---|
| Danger | Автоматизовані перевірки й коментарі під час review |
| Dependabot | Допомога з оновленням залежностей, зокрема вразливих |
| Codecov | Передавання та аналіз звітів про покриття тестами |
| Setup Java | Налаштування JDK для наступних кроків |
| setup-node | Налаштування середовища Node.js |

Це приклади інструментів автоматизації; не всі вони є окремими кроками `uses` у тому самому сенсі. Зокрема, Dependabot має власну конфігурацію.

Для підключення action потрібно прочитати його документацію: параметри `with`, необхідні дозволи, версії середовища та результати роботи.

## 11. Badge зі статусом workflow

На слайді 46 показано, як додати до README індикатор результату workflow:

```markdown
[![CI](https://github.com/OWNER/REPO/actions/workflows/ci.yml/badge.svg)](https://github.com/OWNER/REPO/actions/workflows/ci.yml)
```

Потрібно замінити `OWNER`, `REPO` і `ci.yml` на власні значення. `ci.yml` тут — **назва файлу workflow**, а не значення його поля `name`. Посилання на зображенні веде до історії запусків.

## 12. Case study: Java-проєкт і Maven

Навчальний сценарій зі слайдів 48–51:

1. Розпакувати простий Java-проєкт із навчального архіву `GitAction.zip`.
2. Додати його до власного GitHub-репозиторію.
3. Створити `.github/workflows/ci.yml` із запуском на `push` і вручну.
4. Налаштувати JDK 17 та отримати код через checkout.
5. Переглянути робочий каталог, зібрати й протестувати застосунок.
6. Змінити файл, наприклад README, виконати commit і push у відповідну гілку.
7. У вкладці **Actions** перевірити запуск і логи.

Це опис вправи з презентації; для її виконання потрібен згаданий навчальний архів або власний Maven-проєкт.

### Адаптований workflow

Умови прикладу: Maven-проєкт із `pom.xml` у корені репозиторію, сумісний із Java 17.

```yaml
name: Continuous Integration

on:
  push:
    branches: [main, jenk]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  my_first_job:
    runs-on: ubuntu-latest

    steps:
      - name: Check out code
        uses: actions/checkout@v7

      - name: Set up JDK 17
        uses: actions/setup-java@v6
        with:
          java-version: '17'
          distribution: zulu

      - name: Show Java version
        run: java -version

      - name: Show directory and files
        run: |
          pwd
          ls -al

      - name: Compile application
        run: mvn --batch-mode compile

      - name: Build application
        run: mvn --batch-mode package -DskipTests

      - name: Test application
        run: mvn --batch-mode test
```

У презентації крок `mvn compile` підписано «Install Dependencies». Точніше, команда запускає компіляцію, під час якої Maven за потреби завантажує залежності.

| Команда | Дія |
|---|---|
| `mvn compile` | Компілює основний код |
| `mvn package -DskipTests` | Створює пакет без запуску тестів |
| `mvn test` | Запускає тести |

`-DskipTests` використано на слайді, оскільки тести запускають окремим наступним кроком. У Maven кожна фаза також виконує попередні фази відповідного lifecycle, тому тут частина роботи повторюється.

**Додаткове спрощення:** для звичайної CI-перевірки ці три кроки часто можна замінити одним `mvn --batch-mode verify`: він проходить збирання, тестування та перевірки, налаштовані в проєкті. Конкретний набір тестів і створений артефакт залежать від `pom.xml`.

У прикладі зі слайдів використано actions версії `v3`; тут версії оновлено за [checkout](https://github.com/actions/checkout) та [setup-java](https://github.com/actions/setup-java). Це приклад **CI**: кроку розгортання в ньому немає.

### Як читати результат

Відкрити **Actions → Continuous Integration → конкретний запуск → my_first_job**. У логах перевірити встановлену Java, отримані файли, результат Maven і підсумок тестів.

Якщо крок завершується з помилкою, потрібно розкрити його лог і знайти причину. Зелене завершення workflow підтверджує успіх налаштованих перевірок; воно не гарантує, що в проєкті взагалі є тести або що вони охоплюють усі вимоги.

## 13. Приклад Build and Deploy Pipeline з поясненнями

Додатковий приклад для Node.js-проєкту: запуск після push у `main` або вручну, встановлення залежностей, тести, збирання та копіювання результату на staging-сервер через SSH. Файл workflow можна розмістити в `.github/workflows/build-deploy.yml` відповідного проєкту.

Нижче наведено наданий приклад із коментарями. Він передбачає `package-lock.json`, скрипти `test` і `build` у `package.json` та результат збирання в `dist/`. Передавання файлів між jobs потрібно додати окремо — пояснення після YAML.

```yaml
name: Build and Deploy Pipeline # Назва workflow у вкладці Actions в інтерфейсі GitHub

on: # Блок подій-тригерів, які запускають цей workflow
  push: # Запускати workflow при події push
    branches: [ main ] # Обмеження: лише при push у гілку main
  workflow_dispatch: # Дозволяє запускати workflow вручну з інтерфейсу GitHub, API або CLI

jobs: # Кореневий блок усіх завдань (jobs) у цьому workflow
  build: # Унікальний ідентифікатор (ID) першої job: build
    runs-on: ubuntu-latest # Тип runner: віртуальна машина з Ubuntu
    outputs: # Вихідні значення job, доступні іншим jobs через needs.build.outputs
      build_status: ${{ steps.summary.outputs.status }} # Значення status з кроку з id: summary
    steps: # Послідовні кроки на одному runner у спільній робочій директорії
      - name: Checkout code # Назва першого кроку в логах GitHub Actions
        uses: actions/checkout@v4 # Отримує код репозиторію на runner (версія action v4)

      - name: Setup Node.js # Налаштування середовища Node.js
        uses: actions/setup-node@v4 # Викликає офіційний action налаштування Node.js
        with: # Вхідні параметри action
          node-version: '20' # Версія Node.js — 20
          cache: 'npm' # Кешує дані npm для пришвидшення наступних встановлень

      - name: Install dependencies and test # Встановлення залежностей і запуск тестів
        run: | # Багаторядковий shell-скрипт; | зберігає переноси рядків
          npm ci # Відтворювано встановлює залежності відповідно до package-lock.json
          npm test # Запускає тестовий скрипт; помилка тестів робить крок і job неуспішними

      - name: Build application # Збирання застосунку
        run: npm run build # Виконує скрипт build, який у цьому прикладі має створити dist/

      - name: Set job output # Запис вихідного значення кроку
        id: summary # ID кроку для звернення через steps.summary
        run: echo "status=ready" >> "$GITHUB_OUTPUT" # Записує status=ready у файл виходів GitHub Actions

  deploy-staging: # ID другої job: копіювання збірки у staging-середовище
    needs: build # Очікує завершення job build
    if: needs.build.result == 'success' # Виконується лише після успішної job build
    runs-on: ubuntu-latest # Окремий GitHub-hosted runner з Ubuntu
    steps: # Кроки job deploy-staging
      - name: Deploy artifact over SSH # Копіювання файлів на віддалений сервер через SSH
        uses: appleboy/scp-action@master # Викликає SCP action із гілки master
        with: # Параметри action копіювання файлів
          host: ${{ secrets.STAGING_HOST }} # Адреса сервера із secret STAGING_HOST
          username: ${{ secrets.STAGING_USER }} # Користувач SSH із secret STAGING_USER
          key: ${{ secrets.STAGING_SSH_KEY }} # Приватний SSH-ключ із secret STAGING_SSH_KEY
          port: ${{ secrets.STAGING_PORT }} # SSH-порт із secret STAGING_PORT
          source: "dist/*" # Файли збірки всередині каталогу dist
          target: "/opt/app/staging" # Цільовий каталог на віддаленому сервері
```

### Залежності між jobs, outputs та файли збірки

`needs: build` задає залежність між jobs. У цьому прикладі умова `if: needs.build.result == 'success'` явно повторює стандартну поведінку: залежна job запускається після успішного завершення `build`.

Крок `summary` записує `status=ready` у `$GITHUB_OUTPUT`, а блок `outputs` публікує це значення як output job `build`. У залежній job його можна прочитати через `${{ needs.build.outputs.build_status }}`. У наведеному YAML це значення оголошено, але ще не використано.

**Для працездатного деплою потрібно передати `dist/` між jobs.** Кожна з цих jobs отримує окремий GitHub-hosted runner. `needs` передає залежність, а job outputs — значення; файли робочого каталогу вони не копіюють. Тому в наданому прикладі `deploy-staging` не матиме створеної в `build` папки `dist/`.

Потрібно додати збереження `dist/` через `actions/upload-artifact` після збирання та завантаження того самого артефакту через `actions/download-artifact` у каталог `dist/` перед SCP-кроком у `deploy-staging`.

SSH-секрети задаються в налаштуваннях репозиторію: **Settings → Secrets and variables → Actions**. Копіювання файлів саме по собі не запускає та не перезапускає застосунок. У прикладі збережено надані версії actions і Node.js; `@master` посилається на рухому гілку action.

## 14. Неточності та застарілі твердження презентації

| На слайдах | Що слід врахувати |
|---|---|
| `name` має бути обов’язково заданим або унікальним | Це необов’язкова назва для відображення |
| Workflow запускається одразу після додавання YAML | Запуск визначається подіями та фільтрами `on` |
| Для кожного завдання завжди створюється окрема VM | Середовище залежить від runner; self-hosted машину можна використовувати повторно |
| Workflow має тривати не більше 58 хвилин | Це не чинний загальний ліміт GitHub Actions |
| До 100 actions і трохи більше 5 паралельних процесів | Ці числа не слід використовувати як універсальні обмеження |
| Один action не може ініціювати інші actions | Існують composite actions; твердження не є загальним правилом |

**Уточнення до слайда 36:** на момент підготовки конспекту документація вказує до **35 днів для workflow run**, включно з очікуванням, і до **6 годин для одного job на GitHub-hosted runner**. Паралельність та інші квоти залежать від плану й типу runner; їх слід перевіряти в [офіційних лімітах GitHub Actions](https://docs.github.com/en/actions/reference/limits).

## Питання для самоперевірки

1. Чим Continuous Delivery відрізняється від Continuous Deployment?
2. Де має лежати файл workflow?
3. Як пов’язані event, workflow, job, step, action і runner?
4. Для чого потрібен `actions/checkout`?
5. Чим `uses` відрізняється від `run` і яку роль має `with`?
6. Як запустити workflow вручну?
7. Чому `pull_request: closed` ще не означає, що PR злитий?
8. Як передати токен у крок без запису його значення в YAML?
9. Коли може знадобитися self-hosted runner?
10. Чому наведений Java workflow є CI, але ще не виконує CD?
