# Практична робота: Continuous Integration з GitHub Actions

## Мета роботи

Налаштувати CI для Python-проєкту: автоматично отримувати код, готувати середовище, встановлювати залежності, виконувати build і запускати unit-тести. Додати запуск на `push`, ручний запуск і перевірку pull request з типами `opened` та `synchronize`.

## Що було зроблено

### 1. Підготовка репозиторію

Для роботи обрав **Python** і створив власну копію навчального репозиторію:

- Початковий шаблон — [devops-fundamentals-templates/python-backend](https://github.com/devops-fundamentals-templates/python-backend).
- Мій репозиторій — [borisme78/python-backend](https://github.com/borisme78/python-backend).

**Fork** створює копію проєкту в моєму GitHub-акаунті, а **clone** завантажує її на комп’ютер для роботи з кодом.

Команди для отримання локальної копії:

```bash
git clone https://github.com/borisme78/python-backend.git
cd python-backend
```

### 2. Створення workflow

Налаштування CI розмістив у файлі [`.github/workflows/ci.yml`](https://github.com/borisme78/python-backend/blob/main/.github/workflows/ci.yml).

```text
python-backend/
└── .github/
    └── workflows/
        └── ci.yml
```

GitHub читає YAML-файл і виконує описані в ньому дії. Workflow визначає, **коли запускати перевірку, на якій машині та в якому порядку виконувати команди**.

| Параметр | Призначення |
|---|---|
| `name` | Назва workflow у вкладці Actions |
| `on` | Події запуску |
| `jobs` | Завдання workflow |
| `runs-on` | Вибір runner та операційної системи |
| `steps` | Послідовність кроків завдання |
| `uses` | Виклик готового action |
| `with` | Параметри action |
| `run` | Команда або скрипт у shell |

### 3. Налаштування запуску

В основній частині роботи налаштовував перевірку після `push` і можливість запускати її вручну. У додатковій частині додав перевірки pull request.

Події завдання описуються так; фільтри гілок потрібно дивитися у фактичному `ci.yml`:

```yaml
on:
  push:
  workflow_dispatch:
  pull_request:
    types: [opened, synchronize]
```

| Подія | Коли запускає CI |
|---|---|
| `push` | Після надсилання комітів на GitHub |
| `workflow_dispatch` | Після ручного запуску через Actions |
| `pull_request: opened` | Під час створення PR |
| `pull_request: synchronize` | Після оновлення гілки відкритого PR новими комітами |

Локальний `git commit` зберігає зміни лише на комп’ютері. Для запуску CI на подію `push` потрібно надіслати їх командою `git push`.

### 4. Підготовка середовища й отримання коду

CI виконується на **runner** — машині, яку GitHub призначає для job. Вибір ОС задається через `runs-on`; наприклад, `ubuntu-latest` означає Ubuntu-середовище GitHub.

Для виконання Python-проєкту потрібно:

1. Підготувати потрібну версію Python та інструменти проєкту.
2. Отримати файли репозиторію на runner.
3. Встановити бібліотеки, потрібні застосунку й тестам.

Для налаштування Python зазвичай використовують `actions/setup-python`, для отримання коду — `actions/checkout`. Локальна копія на моєму комп’ютері не передається на runner автоматично: CI працює зі своєю копією репозиторію.

### 5. Залежності, build і unit-тести

Залежності встановлюються перед запуском коду, що їх використовує. Наприклад, для проєкту з `requirements.txt`:

```bash
python -m pip install -r requirements.txt
```

`python -m pip` запускає pip через вибраний Python, а `-r requirements.txt` указує файл зі списком пакетів.

**Build** готує або перевіряє проєкт перед використанням. У Python конкретна дія залежить від проєкту: це може бути створення пакета або перевірка компіляції модулів. Її визначає команда `run` у кроці build.

**Unit-тести** перевіряють очікувану поведінку окремих частин коду. Наприклад, `python -m pytest` запускає pytest, а `python -m unittest discover` — пошук і запуск тестів unittest.

> Команди наведено для пояснення та повторення роботи. Точну версію Python, команди встановлення, build і тестів потрібно звірити з `ci.yml`: під час підготовки опису workflow і PR були недоступні за наданими посиланнями (`404`). Приклади pip, pytest та unittest не є підтвердженим вмістом цього workflow.

### 6. Оновлення коду та запуск на push

Після налаштування workflow оновлював код проєкту, щоб перевірити запуск CI на зміни.

Послідовність команд для повторення; `path/to/changed_file` потрібно замінити шляхом до зміненого файлу:

```bash
# Переглянути стан репозиторію та зміни
git status
git diff

# Додати файл і створити коміт
git add path/to/changed_file
git commit -m "Update project code"

# Надіслати коміт на GitHub
git push
```

`git add` вибирає зміни для коміту, `git commit` записує їх у локальну історію, `git push` передає на GitHub. Якщо подія відповідає налаштуванням `on`, GitHub запускає CI.

`git push` без додаткових параметрів передбачає, що для гілки вже налаштовано upstream.

### 7. Окрема гілка та pull request

У додатковій частині працював зі змінами через pull request: [PR #1](https://github.com/borisme78/python-backend/pull/1).

Приклад команд для повторення цього процесу з чистим робочим каталогом:

```bash
# Оновити основну гілку
git switch main
git pull --ff-only

# Створити гілку для змін
git switch -c ci-demo

# Після редагування файлу переглянути й зберегти зміни
git diff
git add path/to/changed_file
git commit -m "Update code to check pull request CI"

# Опублікувати гілку та встановити upstream
git push -u origin ci-demo
```

`ci-demo` — приклад назви гілки для повторення. Фактичну назву та змінені файли потрібно дивитися в PR #1.

Далі на GitHub створюється PR із гілки змін у `main`. Подія `opened` запускає перевірку нового PR. Якщо додати коміти в ту саму гілку й виконати push, `synchronize` запускає перевірку оновленого коду. Після перегляду змін і результату CI виконується merge — злиття змін в основну гілку.

## Логіка роботи CI

```text
Зміни коду → commit → push або оновлення PR
                              ↓
                       GitHub Actions
                              ↓
                  Runner із вибраною ОС
                              ↓
              Підготовка Python та checkout коду
                              ↓
                  Встановлення залежностей
                              ↓
                            Build
                              ↓
                         Unit-тести
                              ↓
                   Статус і логи перевірки
```

Кожен крок готує умови для наступного. Якщо команда завершується з кодом `0`, крок зазвичай успішний; ненульовий код означає помилку. За звичайних налаштувань помилка робить job неуспішним, а наступні звичайні кроки пропускаються.

Перевірка PR допомагає виявити проблему до злиття в `main`. Якщо workflow реагує і на `push`, і на `pull_request`, одне оновлення гілки відкритого PR може запустити дві перевірки — залежно від фільтрів.

## Перевірка роботи

Відкрити [Actions репозиторію](https://github.com/borisme78/python-backend/actions), вибрати запуск і потрібний job. У логах перевірити:

- подію запуску, гілку та коміт;
- підготовку Python і отримання коду;
- встановлення залежностей;
- результат build;
- кількість виконаних тестів і їхній результат.

Якщо job завершився з помилкою, відкрити перший невдалий крок і прочитати його лог. Зелений статус підтверджує успіх налаштованих перевірок; у підсумку тестів потрібно також переконатися, що тести справді виконалися.

Для ручної перевірки: **Actions → потрібний workflow → Run workflow**. Для цього workflow з `workflow_dispatch` має бути в основній гілці репозиторію.

## Посилання на роботу

| Матеріал | Посилання |
|---|---|
| Репозиторій | [borisme78/python-backend](https://github.com/borisme78/python-backend) |
| CI workflow | [.github/workflows/ci.yml](https://github.com/borisme78/python-backend/blob/main/.github/workflows/ci.yml) |
| Pull request | [PR #1](https://github.com/borisme78/python-backend/pull/1) |
| Історія запусків | [GitHub Actions](https://github.com/borisme78/python-backend/actions) |
| Скриншоти або відео на Google Drive | Посилання ще не додано |

## Теоретичні матеріали

[Конспект: Continuous Integration / Continuous Delivery](note.md).
