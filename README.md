# Infrastructure

![Build](https://github.com/raikonen93/infra/actions/workflows/compose-check.yml/badge.svg)

This repository contains infrastructure configuration for the system:
- PostgreSQL
- Redis
- RabbitMQ
- MongoDB
- Parky API
- NotifyX API
- DocSearch API

## Running locally
```bash
cd infra
docker compose up --build
```

## Services
- PostgreSQL: localhost:5432 (user: admin / pass: admin / db: parkydb)
- Redis: localhost:6379
- RabbitMQ UI: http://localhost:15672 (user: guest / pass: guest)
- MongoDB: localhost:27017
- Parky API: http://localhost:5001/swagger
- NotifyX API: http://localhost:5002/swagger
- DocSearch API: http://localhost:5003/swagger

## Environment variables (unified across services)
Use `.env` file:
```bash
# ASP.NET Core
ASPNETCORE_ENVIRONMENT=Development

# PostgreSQL
POSTGRES_USER=admin
POSTGRES_PASSWORD=admin
POSTGRES_DB=parkydb
ConnectionStrings__Postgres=Host=postgres;Port=5432;Database=parkydb;Username=admin;Password=admin

# Redis
ConnectionStrings__Redis=redis:6379

# RabbitMQ
RabbitMQ__HostName=rabbitmq
RabbitMQ__Port=5672
RabbitMQ__UserName=guest
RabbitMQ__Password=guest

# MongoDB
ConnectionStrings__Mongo=mongodb://mongo:27017
```
