# Розгортання WordPress з Docker Compose

**Автор:** Михайло Андрушко  
**Дата:** Грудень 2025

## Опис проекту
Демонстрація розгортання багатоконтейнерного додатка WordPress за допомогою Docker Compose. Проект включає:
- WordPress (PHP-FPM)
- MySQL база даних
- Nginx веб-сервер з SSL

## Структура проекту
├── docker-compose.yml
├── .env.example
├── nginx-conf/
└── README.md
## Швидкий старт
1. `git clone https://github.com/mishand61/wordpress-docker.git`
2. `cd wordpress-docker`
3. `cp .env.example .env`
4. `docker-compose up -d`

## Результати
### Ubuntu 24.04
✅ Все працює

### Windows 11 (ВМ)
⚠️ Проблеми з віртуалізацією

## Висновки
Docker Compose спрощує розгортання на Linux.

