# Практична робота: Контейнери та Docker

## Мета роботи

1. Встановити й налаштувати Docker у віртуальній машині **без Docker Desktop**.
2. Завантажити з Docker Hub, налаштувати й запустити операційну систему на вибір.
3. Зібрати Docker-контейнер з **Dockerfile** на основі **nginx** і запустити його так, щоб сторінка показувала ім'я та прізвище.

## Середовище

| Компонент | Значення |
|---|---|
| Хост | macOS |
| Віртуалізація | UTM / VirtualBox |
| Гостьова ОС | Ubuntu Server 22.04 LTS |
| Docker | Docker Engine (`docker-ce`) з офіційного репозиторію Docker |

---

## Що було зроблено

### 1. Встановлення Docker у віртуальній машині

Підключився до VM по SSH і встановив Docker Engine з офіційного репозиторію (без Docker Desktop):

```bash
ssh user@<IP-VM>

# Оновлення та залежності
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release

# GPG-ключ Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Репозиторій Docker
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Встановлення
sudo apt update
apt-cache policy docker-ce
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Запуск служби та автозапуск:

```bash
sudo systemctl start docker
sudo systemctl enable docker
sudo systemctl status docker
```

Щоб працювати з Docker без `sudo`, додав користувача до групи `docker`:

```bash
sudo usermod -aG docker ${USER}
su - ${USER}
groups
```

Перевірка встановлення:

```bash
docker --version
docker info
docker run hello-world
```

### 2. ОС з Docker Hub

Завантажив образ Ubuntu з Docker Hub, запустив контейнер і попрацював усередині:

```bash
docker pull ubuntu:22.04
docker images

docker run -it --name my-ubuntu ubuntu:22.04 bash
```

Усередині контейнера:

```bash
cat /etc/os-release
apt update
apt install -y curl nano
exit
```

Керування контейнером:

```bash
docker ps -a
docker start my-ubuntu
docker exec -it my-ubuntu bash
docker stop my-ubuntu
```

### 3. Nginx-контейнер з Dockerfile

Створив папку проєкту з двома файлами — [`nginx-site/Dockerfile`](nginx-site/Dockerfile) та [`nginx-site/index.html`](nginx-site/index.html):

```bash
mkdir nginx-site && cd nginx-site
nano index.html
nano Dockerfile
```

**Dockerfile:**

```dockerfile
FROM nginx:alpine
LABEL maintainer="Borys Melnychuk"
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

`index.html` — проста сторінка із заголовком **Borys Melnychuk**.

Збирання образу та запуск контейнера:

```bash
docker build -t my-nginx-site .
docker images

docker run -d --name my-nginx -p 8080:80 my-nginx-site
docker ps
```

Перевірка результату:

```bash
curl http://localhost:8080
```

У браузері на хості: `http://<IP-VM>:8080` — сторінка показує ім'я та прізвище.

Логи й прибирання:

```bash
docker logs my-nginx
docker stop my-nginx
docker rm my-nginx
docker rmi my-nginx-site
```

---

## Підтвердження виконання

Скріншоти / відео процесу та результату розміщено на Google Drive:

**[Google Drive — підтвердження виконання](ВСТАВ_ПОСИЛАННЯ)**

## Теоретичні матеріали

[Конспект презентації: контейнери та Docker](note.md).
