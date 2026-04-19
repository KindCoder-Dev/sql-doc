# Docker — Шпаргалка

## Основные понятия

|Понятие|Описание|
|---|---|
|**Image**|Шаблон для создания контейнера (например `postgres:16`)|
|**Container**|Запущенный экземпляр image|
|**Volume**|Хранилище данных, живёт отдельно от контейнера|
|**Docker Compose**|Инструмент для запуска нескольких контейнеров сразу|

---

## Команды — Контейнеры

```bash
# Посмотреть запущенные контейнеры
docker ps

# Посмотреть ВСЕ контейнеры (включая остановленные)
docker ps -a

# Запустить остановленный контейнер
docker start имя_контейнера             # docker start mongodb

# Остановить контейнер
docker stop имя_контейнера              # docker stop postgres-db

# Остановить и удалить контейнер
docker stop имя_контейнера && docker rm имя_контейнера

# Удалить контейнер (должен быть остановлен)
docker rm имя_контейнера                # docker rm mongodb

# Логи контейнера
docker logs имя_контейнера              # docker logs postgres-db

# Логи в реальном времени (Ctrl+C для выхода)
docker logs -f имя_контейнера           # docker logs -f mongodb

# Подробная информация о контейнере (JSON)
docker inspect имя_контейнера           # docker inspect postgres-db

# Проверить политику перезапуска
docker inspect имя_контейнера --format='{{.HostConfig.RestartPolicy.Name}}'
```

### Флаги `docker ps`

|Флаг|Описание|Пример|
|---|---|---|
|`-a`|Все контейнеры, включая остановленные|`docker ps -a`|
|`-q`|Только ID контейнеров|`docker ps -q`|

### Флаги `docker logs`

|Флаг|Описание|Пример|
|---|---|---|
|`-f`|Следить в реальном времени (follow)|`docker logs -f mongodb`|
|`--tail N`|Показать последние N строк|`docker logs --tail 50 mongodb`|
|`--since`|Логи с определённого времени|`docker logs --since 1h mongodb`|

---

## Команды — exec (выполнение внутри контейнера)

```bash
# Зайти внутрь контейнера (интерактивный терминал)
docker exec -it mongodb bash

# Подключиться к PostgreSQL внутри контейнера
docker exec -it postgres-db psql -U kindcoder -d learning

# Подключиться к MongoDB
docker exec -it mongodb mongosh

# Выполнить SQL файл через stdin
docker exec -i postgres-db psql -U kindcoder -d learning < schema.sql

# Выполнить одну команду и выйти
docker exec mongodb mongosh --eval 'db.adminCommand({ping: 1})'
```

### Флаги `docker exec`

|Флаг|Описание|
|---|---|
|`-i`|Интерактивный режим — держит stdin открытым (нужен для передачи файлов через `<`)|
|`-t`|Псевдотерминал — красивый вывод с цветами и подсказками|
|`-it`|Оба вместе — используй когда входишь в контейнер вручную|

> 💡 Правило: входишь руками → `-it`, передаёшь файл → только `-i`

---

## Команды — Images

```bash
# Посмотреть все скачанные образы
docker images

# Скачать образ (без запуска)
docker pull postgres:16

# Удалить образ
docker rmi postgres:16

# Удалить все неиспользуемые образы
docker image prune
```

### Форматы тегов образов

| Формат    | Описание                | Пример                        |
| --------- | ----------------------- | ----------------------------- |
| без тега  | Скачает версию `latest` | `docker pull postgres`        |
| `:версия` | Конкретная версия       | `docker pull postgres:8.0`    |
| `:latest` | Последняя версия явно   | `docker pull postgres:latest` |

---

## Команды — Volumes

```bash
# Посмотреть все volumes
docker volume ls

# Подробная информация (путь на диске, дата создания)
docker volume inspect имя_volume        # docker volume inspect sql_pgdata

# Удалить volume (только если не используется)
docker volume rm имя_volume             # docker volume rm sql_pgdata

# Удалить все неиспользуемые volumes
docker volume prune
```

> ⚠️ Никогда не удаляй volume если в нём есть нужные данные! Данные в volume НЕ удаляются при `docker stop`, `docker rm` и `docker compose down`. Удаляются только при `docker volume rm` или `docker compose down -v`.

### Где хранятся данные на диске

```
/var/lib/docker/volumes/имя_volume/_data
```

---

## Команды — docker run

```bash
# Полный пример запуска PostgreSQL
docker run \
  -d \                                        # фоновый режим
  --name postgres-db \                        # имя контейнера
  --restart unless-stopped \                  # автозапуск
  -p 5432:5432 \                              # порт хост:контейнер
  -e POSTGRES_DB=learning \                   # переменная окружения
  -e POSTGRES_USER=admin \                    # переменная окружения
  -e POSTGRES_PASSWORD=admin123 \             # переменная окружения
  -v pgdata:/var/lib/postgresql/data \        # volume
  postgres:16                                 # образ

# Полный пример запуска MongoDB
docker run \
  -d \
  --name mongodb \
  --restart unless-stopped \
  -p 127.0.0.1:27017:27017 \
  -v mongo_data:/data/db \
  mongo:8.0
```

### Флаги `docker run`

|Флаг|Описание|Пример|
|---|---|---|
|`-d`|Фоновый режим (detach)|`-d`|
|`--name`|Имя контейнера|`--name mongodb`|
|`-p`|Проброс порта `хост:контейнер`|`-p 5432:5432`|
|`-e`|Переменная окружения|`-e POSTGRES_PASSWORD=pass`|
|`-v`|Монтирование volume|`-v pgdata:/var/lib/data`|
|`--restart`|Политика перезапуска|`--restart unless-stopped`|
|`--rm`|Удалить контейнер после остановки|`--rm`|
|`-it`|Интерактивный режим с терминалом|`-it`|

### Порты — нюансы

```bash
# Доступен со всех сетевых интерфейсов (все устройства в сети)
-p "5432:5432"

# Доступен только с localhost (безопаснее для БД)
-p "127.0.0.1:5432:5432"

# Если стандартный порт занят — используй другой на хосте
-p "5433:5432"
```

---

## Управление автозапуском

```bash
# Проверить текущую политику
docker inspect имя_контейнера --format='{{.HostConfig.RestartPolicy.Name}}'

# Включить автозапуск
docker update --restart=unless-stopped имя_контейнера   # docker update --restart=unless-stopped mongodb

# Отключить автозапуск
docker update --restart=no имя_контейнера               # docker update --restart=no mongodb

# Включить автозапуск Docker при старте Ubuntu
sudo systemctl enable docker
```

### Политики restart

|Значение|Описание|
|---|---|
|`no`|Никогда не перезапускать (по умолчанию)|
|`always`|Всегда, даже после `docker stop`|
|`unless-stopped`|Всегда, кроме ручной остановки ✅ рекомендуется|
|`on-failure`|Только при ошибке завершения|

---

## Docker Compose

```bash
# Запустить все сервисы в фоне
docker compose up -d

# Запустить и пересобрать образы (после изменений в Dockerfile)
docker compose up -d --build

# Запустить только один сервис
docker compose up -d postgres

# Остановить все сервисы (данные в volumes сохраняются)
docker compose down

# Остановить и удалить volumes (⚠️ данные удаляются!)
docker compose down -v

# Посмотреть статус сервисов
docker compose ps

# Логи всех сервисов
docker compose logs

# Логи конкретного сервиса в реальном времени
docker compose logs -f postgres

# Перезапустить один сервис
docker compose restart postgres

# Остановить без удаления контейнеров
docker compose stop

# Запустить остановленные контейнеры
docker compose start
```

### Флаги `docker compose up`

|Флаг|Описание|
|---|---|
|`-d`|Фоновый режим|
|`--build`|Пересобрать образы перед запуском|
|`--force-recreate`|Пересоздать контейнеры даже если не изменились|

### Флаги `docker compose down`

|Флаг|Описание|
|---|---|
|`-v`|Удалить volumes (данные удалятся!)|
|`--rmi all`|Удалить образы|

---

## Обновление контейнера до новой версии

```bash
# 1. Остановить и удалить старый контейнер (volume сохранится)
docker stop mongodb
docker rm mongodb

# 2. Скачать новый образ
docker pull mongo:8.0

# 3. Запустить с тем же volume
docker run -d --name mongodb --restart unless-stopped \
  -p 127.0.0.1:27017:27017 \
  -v mongo_data:/data/db \
  mongo:8.0
```

> ⚠️ При обновлении через мажорные версии (например mongo 6→8) нужно обновлять поэтапно: 6→7→8, иначе контейнер не запустится. После каждого шага нужно обновить `featureCompatibilityVersion`.

---

## Сеть между контейнерами

```bash
# Посмотреть все сети
docker network ls

# Информация о сети
docker network inspect имя_сети         # docker network inspect sql_default

# Подключить контейнер к сети вручную
docker network connect имя_сети имя_контейнера
```

> 💡 Контейнеры в одном `docker-compose.yml` автоматически видят друг друга по **имени сервиса**. Например pgAdmin подключается к PostgreSQL по хосту `postgres`, а не `localhost`.

---

## Полезные трюки

```bash
# Удалить всё неиспользуемое (образы, контейнеры, volumes)
docker system prune -a

# Посмотреть сколько места занимает Docker
docker system df

# Скопировать файл из контейнера на хост
docker cp имя_контейнера:/путь/внутри ./локальный/путь
# docker cp postgres-db:/var/lib/postgresql/data/pg_hba.conf ./pg_hba.conf

# Скопировать файл с хоста в контейнер
docker cp ./локальный/файл имя_контейнера:/путь/внутри
# docker cp ./schema.sql postgres-db:/tmp/schema.sql
```

---

## Примеры docker-compose.yml

### PostgreSQL + pgAdmin

```yaml
services:
  postgres:
    image: postgres:16
    container_name: postgres-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: learning
      POSTGRES_USER: kindcoder
      POSTGRES_PASSWORD: kindcoder123
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  pgadmin:
    image: dpage/pgadmin4
    container_name: pgadmin
    restart: unless-stopped
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@admin.com
      PGADMIN_DEFAULT_PASSWORD: admin123
    ports:
      - "5050:80"
    volumes:
      - pgadmin_data:/var/lib/pgadmin
    depends_on:
      - postgres

volumes:
  pgdata:
  pgadmin_data:
```

---

### MongoDB

```yaml
services:
  mongodb:
    image: mongo:8.0
    container_name: mongodb
    restart: unless-stopped
    ports:
      - "127.0.0.1:27017:27017"
    volumes:
      - mongo_data:/data/db

volumes:
  mongo_data:
```

---

### MongoDB + Mongo Express (GUI)

```yaml
services:
  mongodb:
    image: mongo:8.0
    container_name: mongodb
    restart: unless-stopped
    ports:
      - "127.0.0.1:27017:27017"
    volumes:
      - mongo_data:/data/db

  mongo-express:
    image: mongo-express
    container_name: mongo-express
    restart: unless-stopped
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_SERVER: mongodb
    depends_on:
      - mongodb

volumes:
  mongo_data:
```

> Открыть в браузере: **http://localhost:8081**

---

### Node.js + PostgreSQL

```yaml
services:
  postgres:
    image: postgres:16
    container_name: postgres-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: admin123
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  app:
    build: .
    container_name: node-app
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgres://admin:admin123@postgres:5432/myapp
    depends_on:
      - postgres

volumes:
  pgdata:
```

---

### React + Node.js + PostgreSQL (fullstack)

```yaml
services:
  postgres:
    image: postgres:16
    container_name: postgres-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: admin123
    volumes:
      - pgdata:/var/lib/postgresql/data

  backend:
    build: ./backend
    container_name: backend
    restart: unless-stopped
    ports:
      - "4000:4000"
    environment:
      DATABASE_URL: postgres://admin:admin123@postgres:5432/myapp
    depends_on:
      - postgres

  frontend:
    build: ./frontend
    container_name: frontend
    restart: unless-stopped
    ports:
      - "3000:3000"
    depends_on:
      - backend

volumes:
  pgdata:
```

---

### Структура docker-compose.yml — все поля

```yaml
services:
  имя_сервиса:
    image:           # образ с Docker Hub (image: postgres:16)
    build:           # собрать из Dockerfile (build: . или build: ./backend)
    container_name:  # имя контейнера (container_name: postgres-db)
    restart:         # политика перезапуска (restart: unless-stopped)
    ports:           # проброс портов хост:контейнер (- "5432:5432")
    environment:     # переменные окружения
    volumes:         # монтирование volumes (- pgdata:/var/lib/postgresql/data)
    depends_on:      # запускать после этих сервисов (- postgres)
    networks:        # к каким сетям подключить

volumes:             # объявление именованных volumes
  pgdata:            # просто имя — Docker сам создаст
networks:            # объявление кастомных сетей (обычно не нужно)
```

---

## Типичный рабочий процесс

```bash
# 1. Создать docker-compose.yml
nano docker-compose.yml

# 2. Запустить
docker compose up -d

# 3. Проверить что всё запустилось
docker ps

# 4. Если что-то не так — смотрим логи
docker logs postgres-db
docker logs -f postgres-db   # в реальном времени

# 5. Остановить когда не нужно (данные сохранятся)
docker compose down

# 6. Запустить снова
docker compose up -d
```