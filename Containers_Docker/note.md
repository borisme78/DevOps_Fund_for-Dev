# Контейнери та Docker: основне

Конспект презентації **«10 Containers. Docker for developer»** з курсу **DevOps Fundamentals for Developers** (автор — Yuriy Bezgachnyuk, 44 слайди).

План лекції: **контейнери → Docker → практичні приклади (case studies)**.

> Кілька слайдів містять лише схеми (структура Docker, команди Docker Engine, контейнери в Linux) — їхній зміст переказано за підписами й контекстом. Команди наведено так, як на слайдах; деякі з них застарілі — примітки поруч.

---

## 1. Звідки взялися контейнери

### «Один застосунок — один сервер»

Класичний підхід: кожен застосунок працює на окремому фізичному сервері. Проблеми:

- потрібні фізичні сервери;
- потрібна ОС (іноді — платна ліцензія);
- сервер завантажений лише частково, ресурси простоюють;
- обслуговування, електрика, місце тощо.

### Рішення: віртуалізація

Гіпервізор дозволяє запускати кілька віртуальних машин (VM) на одному сервері: **KVM, Xen, VMware, Oracle VirtualBox** та інші.

### Проблеми віртуальних машин

Для замовника головна цінність — **застосунок**, а не операційна система. Але:

- **OS ≠ Business value** — ОС не приносить бізнес-цінності;
- кожна VM має власну повну ОС, яка споживає значну частину CPU, RAM і диска.

### Контейнери

- Контейнери **легші за VM**: вони не мають власного ядра, а використовують ядро хост-системи.
- Контейнери — це **можливість Unix-подібних ОС** (в Linux — механізми ядра).
- Споживають **менше CPU, RAM і дискового простору**, ніж VM.
- Вирішують проблему **конфліктів залежностей**: якщо двом застосункам потрібна одна бібліотека різних версій, кожен отримує свою в ізольованому контейнері.

| | Віртуальна машина | Контейнер |
|---|---|---|
| Що віртуалізується | Апаратне забезпечення | Рівень ОС |
| Ядро | Власне в кожній VM | Спільне ядро хоста |
| Розмір | Гігабайти | Мегабайти |
| Старт | Хвилини | Секунди |
| Ізоляція | Сильніша | Достатня для більшості задач |

---

## 2. Механізми ядра Linux для контейнерів

| Механізм | Що робить |
|---|---|
| **Namespaces** | Ізолюють те, що «бачить» процес |
| — `PID` | ізоляція процесів (у контейнері свій PID 1) |
| — `MNT` | ізоляція файлової системи |
| — `NET` | ізоляція мережі (власні інтерфейси, порти) |
| — `USER` | ізоляція користувачів і привілеїв |
| **Control groups (cgroups)** | Групують процеси й **обмежують ресурси** (CPU, RAM, I/O) |
| **Capabilities** | Дрібне керування привілеями (замість «все або нічого» root) |

Коротко: **namespaces — ізоляція, cgroups — ліміти ресурсів**.

---

## 3. Контейнеризація

Контейнеризація реалізується платформами на кшталт **Docker** або **Kubernetes**, які використовують технології **LXC** (Linux Containers) або **containerd** для створення й керування контейнерами.

Ключові властивості:

1. **Isolation** — ізоляція застосунків один від одного.
2. **Portability** — переносимість: однаково працює на ноутбуці, сервері, у хмарі.
3. **Efficiency** — ефективне використання ресурсів.
4. **Reproducibility** — відтворюваність середовища.
5. **Scalability** — легко масштабувати (запустити більше копій).

---

## 4. Docker

**Docker** — набір PaaS-продуктів, які використовують віртуалізацію рівня ОС для доставки ПЗ у пакетах — **контейнерах**.

Чому Docker: **ізоляція, легкість, простота, зручний робочий процес, велика спільнота**.

### Docker Engine

- Клієнт-серверний застосунок, який збирає й запускає контейнери.
- **Docker Client** (`docker` CLI) ↔ **REST API** ↔ **Docker Daemon** (`dockerd`).
- Daemon керує образами, контейнерами, мережами й томами.

### Терміни

| Термін | Пояснення |
|---|---|
| **Docker Image (образ)** | Набір файлів і параметрів — **шаблон** застосунку, з якого створюються контейнери. Конструкція часу **збирання** (build time). |
| **Docker Container (контейнер)** | Запущений образ на Docker Host: ізольований процес з усіма залежностями, що ділить ядро з іншими контейнерами. Конструкція часу **виконання** (runtime). |
| **Registry (реєстр)** | Мережеве сховище образів, публічне чи приватне. **Docker Hub** — найвідоміший публічний реєстр. |
| **Dockerfile** | Текстовий файл з інструкціями для збирання образу. |

### Образи

- Образ складається з **шарів (layers)**; кожен шар відповідає інструкції в Dockerfile.
- Усі шари, крім останнього, — **лише для читання**.
- Образ — **не файлова система і не VHD**, а по суті набір tar-архівів з ієрархією шарів.

### Контейнер

- **namespaces** забезпечують ізоляцію в межах ОС;
- **cgroups** обмежують споживання ресурсів хоста.

---

## 5. Dockerfile

- Docker автоматично збирає образ, читаючи інструкції з Dockerfile.
- Dockerfile схожий на shell-скрипт із ключовими словами.
- Починається з **базового образу** (`FROM`), результат — **новий образ**.
- `docker build` збирає образ з Dockerfile та **контексту** — набору файлів за шляхом (`PATH`) або URL (Git-репозиторій).

Формат:

```dockerfile
# Коментар
INSTRUCTION arguments
```

### Інструкції

| Інструкція | Призначення |
|---|---|
| `FROM` | Базовий образ |
| `MAINTAINER` | Автор (застаріла, замість неї `LABEL`) |
| `LABEL` | Метадані образу |
| `RUN` | Виконати команду під час збирання; результат стає новим шаром |
| `CMD` | Команда за замовчуванням при запуску контейнера (діє лише остання; можна перевизначити в `docker run <image> <cmd>`) |
| `ENTRYPOINT` | Основна команда контейнера; `CMD` тоді стає її аргументами |
| `EXPOSE` | Документує, який порт слухає контейнер (порт не публікує — це робить `-p`) |
| `ENV` | Змінні середовища |
| `COPY` | Скопіювати файли з контексту в образ |
| `ADD` | Як `COPY`, але вміє розпаковувати архіви й завантажувати URL |
| `VOLUME` | Точка монтування для томів |
| `ONBUILD` | Інструкція, що виконається при збиранні дочірнього образу |
| `STOPSIGNAL` | Сигнал для зупинки контейнера |
| `HEALTHCHECK` | Перевірка «здоров'я» контейнера |
| `SHELL` | Оболонка для `RUN`/`CMD`/`ENTRYPOINT` у shell-формі |

**`RUN` vs `CMD` vs `ENTRYPOINT`:** `RUN` — під час збирання образу (може бути багато); `CMD` — що запустити за замовчуванням (одна, остання); `ENTRYPOINT` — фіксована команда запуску.

Шпаргалка: <https://kapeli.com/cheat_sheets/Dockerfile.docset/Contents/Resources/Documents/index>

---

## 6. Встановлення Docker на Ubuntu (case study)

Інструкції: <https://docs.docker.com/engine/install/ubuntu/>, а також туторіали DigitalOcean.

```bash
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common

# GPG-ключ і репозиторій Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
apt-cache policy docker-ce        # перевірити, що пакет береться з репозиторію Docker
sudo apt install docker-ce
sudo systemctl status docker

# Запуск docker без sudo
sudo usermod -aG docker ${USER}
su - ${USER}                      # перелогінитись, щоб група застосувалась
groups                            # має бути docker
```

### Альтернатива (CentOS / універсальний скрипт)

```bash
yum install docker -y                       # з репозиторію дистрибутива
curl -fsSL https://get.docker.com/ | sh     # офіційний скрипт встановлення
# -f — fail при HTTP-помилках, -s — тихо, -S — показати помилку, -L — йти за редиректами

yum install -y unzip net-tools

systemctl start docker
systemctl enable docker                     # автозапуск
```

Якщо проблеми з DNS — додати в `/etc/resolv.conf`:

```
nameserver 8.8.8.8
nameserver 8.8.4.4
```

---

## 7. Основні команди Docker

### Образи

```bash
docker pull centos            # завантажити образ (тег latest)
docker pull openjdk:8-jdk     # конкретний тег
docker images                 # список образів
docker rmi <id>               # видалити образ
```

> Примітка: образи `centos` і `openjdk` на Docker Hub уже позначені як deprecated; для навчання краще брати `ubuntu`, `debian`, `alpine`, `eclipse-temurin`.

### Контейнери

```bash
docker ps                     # запущені контейнери
docker ps -a                  # усі контейнери

# Запуск: порт 8282 на хості → 80 у контейнері
docker run --name httpsrv -dit -p 8282:80 httpd:latest
#   -d  у фоні (detached)
#   -i  інтерактивний (тримати STDIN відкритим)
#   -t  виділити термінал (TTY)
#   -p  host_port:container_port

docker stop <id>              # зупинити
docker start <id>             # запустити існуючий
docker exec -it httpsrv bash  # зайти в запущений контейнер
docker rm <id>                # видалити контейнер
```

### Зміна вмісту контейнера вручну

```bash
scp index.html user@192.168.88.223:/home/user/index.html                   # з хоста на VM
docker cp index.html <containerId>:/usr/local/apache2/htdocs/index.html    # з VM у контейнер
docker commit <id> imagenew                                                # зберегти стан як новий образ
```

Перевірка: відкрити `http://<IP-VM>:8282/` у браузері або `curl http://<IP-VM>:8282`.

> `docker commit` зручний для експериментів, але правильний спосіб — описати зміни в Dockerfile, щоб збирання було відтворюваним.

---

## 8. Приклад: сайт в Apache через Dockerfile

```bash
git clone https://github.com/mentorchita/my_yourname_site.git
touch Dockerfile
```

```dockerfile
# syntax=docker/dockerfile:1
FROM httpd:2.4
COPY ./my_yourname_site /usr/local/apache2/htdocs/
```

```bash
docker build -t my-apache2 .
docker run -dit --name my-running-app -p 8080:80 my-apache2
```

**Без Dockerfile** — підмонтувати папку з сайтом як том (bind mount):

```bash
docker run -dit --name my-apache-app -p 8080:80 \
  -v /home/user/my_yourname_site/:/usr/local/apache2/htdocs/ \
  httpd:2.4
```

Різниця: з Dockerfile файли **вшиті в образ** (переносимо), з `-v` — **беруться з хоста** (зручно під час розробки, зміни видно одразу).

---

## Корисні посилання

- <https://docs.docker.com/get-started/>
- <https://docs.docker.com/engine/reference/builder/> — довідник Dockerfile
- <https://docs.docker.com/engine/install/ubuntu/>
- <https://hub.docker.com/>
- <https://www.baeldung.com/linux/assign-port-docker-container>
