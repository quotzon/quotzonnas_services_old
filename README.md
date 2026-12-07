# quotzonnas — архив конфигураций старого Docker-стека (`services_old`)

Архивный срез каталога `/tank0/docker/services` домашнего сервера `quotzonnas` (по состоянию на **07.12.2026**, перед модернизацией прокси и пересборкой сервисов). Все пароли, криптографические ключи, JWT-секреты, TLS-сертификаты, ACME-аккаунты и личные email-адреса вынесены из конфигурационных файлов в переменные окружения `${...}`.

## Состав сервисов

| Каталог | Назначение в старом стеке | Домен / порт | Статус на 07.12.2026 |
| :--- | :--- | :--- | :--- |
| `nginx-proxy/` | Входной обратный прокси (`nginxproxy/nginx-proxy` + `acme-companion`) с шаблоном `nginx.tmpl` | `80/tcp`, `443/tcp` | Активен |
| `nginx-local/` | Внутренний прокси-мост (`nginx:alpine`) до веб-интерфейса OpenMediaVault (`172.17.0.1:10443`) | `nas.quotzon.space` | Активен |
| `cloud/nextcloud/` | Nextcloud (`nextcloud:26-fpm` + `postgres:12` + кастомный `nginx:alpine`) | `cloud.quotzon.space` | Активен |
| `git/gitlab/` | GitLab (`sameersbn/gitlab:13.6.3` + PostgreSQL 14 + Redis 5 + GitLab Runner + `plantuml-server:jetty`, плюс каталог сборки `postgresql_12/`) | `git.quotzon.space` (`11443`, `10022`), `uml.quotzon.space` | Активен |
| `notes/obsidian-livesync/` | Сервер синхронизации заметок Obsidian Self-hosted LiveSync на базе `couchdb` | `notes.quotzon.space` (`12443:5984`) | Активен |
| `office/onlyoffice/` | ONLYOFFICE DocumentServer (`onlyoffice/documentserver` + PostgreSQL + Redis + RabbitMQ) | `office.quotzon.space` | Активен (требовал обновления версии под Nextcloud 26) |
| `notes/docker-compose.yml` | Исторический неиспользуемый черновик (старый дубль GitLab 13.0.3 + `obsidian-sync-share-server`) | — | Не использовался |
| `nginx-test/` | Тестовый стенд `nginx:alpine` | `test.quotzon.space` | Не запущен |
| `portainer/` | Пустой каталог из-под ранней установки Portainer | — | Не запущен |

## Что исключено из репозитория по соображениям безопасности и объёма

- `cloud/backup/` и `cloud/backup_05072023/` — старые полные копии дерева Nextcloud и сырых файлов БД PostgreSQL (~3,7 ГБ);
- `nginx-proxy/certs/` и `nginx-proxy/acme/` — приватные TLS-ключи, выпущенные сертификаты и ключи аккаунта Let's Encrypt;
- `nginx-proxy/local-config/default.conf` — автогенерируемый `docker-gen` файл виртуальных хостов;
- `cloud/nextcloud/db.env`, а также резервные файлы `*.old`, `*.save`, `*-old.*`.

## Использование шаблонов `.env.example`

В каждом каталоге сервиса добавлен файл `.env.example` (а в `cloud/nextcloud/` дополнительно `db.env.example` под `env_file: db.env`). Для тестового воспроизведения любого стека:

```bash
cp .env.example .env
# для Nextcloud также:
cp db.env.example db.env
```

После копирования заполните реальные значения `CHANGE_ME_*` локально (файлы `*.env` и `.env` добавлены в `.gitignore`).
