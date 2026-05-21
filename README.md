# Event-Driven-Payment-Infrastructure-Platform

Production-grade event-driven payment infrastructure platform built with Laravel, PostgreSQL, Redis, queues, workers, and plugin-based gateway architecture.

This project is designed to practice scalable backend engineering concepts used in real-world fintech and SaaS systems.

---

# Repository

Repository URL:

[GitHub Repository](https://github.com/imronit2001/Event-Driven-Payment-Infrastructure-Platform)

---

# Tech Stack

| Layer | Technology |
|---|---|
| Backend | Laravel 12 |
| PHP | PHP 8.4 |
| Database | PostgreSQL 16 |
| Cache | Redis |
| Queue System | Laravel Queues + Redis |
| Queue Dashboard | Laravel Horizon |
| Monitoring | Laravel Telescope |
| Web Server | Nginx |
| Containerization | Docker |
| Authentication | Laravel Sanctum |

---

# Core Features

- Event-driven architecture
- Queue workers & async jobs
- Redis caching & distributed locks
- PostgreSQL advanced usage
- Payment lifecycle simulation
- Plugin-based payment gateways
- Webhook processing system
- Retry & failed job handling
- API-first architecture
- Audit logging
- Scalable Laravel architecture

---

# Local Development URLs

| Service | URL |
|---|---|
| Laravel App | http://localhost:8080 |
| Horizon Dashboard | http://localhost:8080/horizon |
| Telescope Dashboard | http://localhost:8080/telescope |

---

# Database Access

## PostgreSQL Credentials

| Key | Value |
|---|---|
| Host | postgres |
| Port | 5432 |
| Database | event_driven_payment_infrastructure_platform |
| Username | event_driven_payment_infrastructure_platform |
| Password | secret |

---

# Redis Access

| Key | Value |
|---|---|
| Host | redis |
| Port | 6379 |

Redis is internally used for:
- cache
- queues
- locks
- sessions
- rate limiting

---

# Docker Services

| Service | Container |
|---|---|
| App | event_driven_payment_infrastructure_platform_app |
| Nginx | event_driven_payment_infrastructure_platform_nginx |
| PostgreSQL | event_driven_payment_infrastructure_platform_postgres |
| Redis | event_driven_payment_infrastructure_platform_redis |
| Worker | event_driven_payment_infrastructure_platform_worker |

---

# Project Architecture

```txt
Event-Driven-Payment-Infrastructure-Platform/
├── app/
│   ├── Actions/
│   ├── Contracts/
│   ├── DTOs/
│   ├── Domain/
│   ├── Enums/
│   ├── Events/
│   ├── Exceptions/
│   ├── Http/
│   ├── Jobs/
│   ├── Listeners/
│   ├── Models/
│   ├── Notifications/
│   ├── Policies/
│   ├── Repositories/
│   ├── Services/
│   └── Support/
│
├── bootstrap/
├── config/
├── database/
├── docker/
│   ├── nginx/
│   ├── php/
│   └── supervisor/
│
├── docs/
├── public/
├── resources/
├── routes/
├── storage/
├── tests/
│
├── docker-compose.yml
├── Dockerfile
├── Makefile
└── README.md
```

---

# Domain Modules

```txt
app/Domain/
├── Auth/
├── Users/
├── Payments/
├── Refunds/
├── Gateways/
├── Webhooks/
├── Audit/
├── Notifications/
└── Analytics/
```

---

# Gateway Plugin Architecture

```txt
app/Domain/Gateways/
├── Contracts/
│   └── PaymentGatewayInterface.php
│
├── Stripe/
├── PayPal/
├── Razorpay/
└── Registry/
```

---

# Queue Architecture

## High Priority
- payment processing
- webhook processing

## Medium Priority
- notifications
- emails

## Low Priority
- analytics
- cleanup jobs

---

# Event-Driven Flow

```txt
API Request
    ↓
Controller
    ↓
Action
    ↓
Service
    ↓
Domain Event
    ↓
Listener
    ↓
Queue Job
    ↓
Redis Queue
    ↓
Worker
```

---

# Advanced PostgreSQL Features Planned

- JSONB columns
- partial indexes
- materialized views
- triggers
- transactional workflows
- audit logging

---

# Redis Features Planned

- queue backend
- distributed locks
- cache layer
- rate limiting
- webhook deduplication
- session storage

---

# Installed Laravel Packages

## Official Packages
- Laravel Sanctum
- Laravel Horizon
- Laravel Telescope

## Community Packages
- spatie/laravel-data
- spatie/laravel-permission

---

# Local Setup

## Clone Repository

```bash
git clone git@github.com:imronit2001/Event-Driven-Payment-Infrastructure-Platform.git

cd Event-Driven-Payment-Infrastructure-Platform
```

---

# Start Docker Containers

```bash
docker compose up -d --build
```

---

# Enter App Container

```bash
docker compose exec app bash
```

---

# Install Dependencies

```bash
composer install
```

---

# Generate Application Key

```bash
php artisan key:generate
```

---

# Run Database Migrations

```bash
php artisan migrate
```

---

# Worker System

Worker container automatically runs:

```bash
php artisan queue:work
```

---

# Useful Docker Commands

## Stop Containers

```bash
docker compose down
```

## Restart Containers

```bash
docker compose restart
```

## View Logs

```bash
docker compose logs -f
```

## Access App Container

```bash
docker compose exec app bash
```

---

# Makefile Commands

## Start Containers

```bash
make up
```

## Stop Containers

```bash
make down
```

## Enter App Container

```bash
make bash
```

## Run Migrations

```bash
make migrate
```

## Run Tests

```bash
make test
```

---

# Development Roadmap

## Phase 1
- Docker infrastructure
- Laravel setup
- PostgreSQL
- Redis
- Sanctum authentication

## Phase 2
- Payment APIs
- Payment lifecycle
- DTO architecture

## Phase 3
- Queues & workers
- Horizon
- Event/listener system

## Phase 4
- Gateway plugin system
- Stripe integration
- PayPal integration

## Phase 5
- Webhook infrastructure
- Retry system
- Dead-letter queue handling

## Phase 6
- Redis optimization
- Distributed locking
- Caching strategy

## Phase 7
- PostgreSQL advanced features
- Triggers
- Analytics
- Materialized views

## Phase 8
- Monitoring
- Logging
- Metrics
- Production architecture patterns

---

# Engineering Goals

This project focuses on learning:

- scalable Laravel architecture
- enterprise backend design
- distributed systems concepts
- async processing
- production-grade APIs
- Redis in real systems
- advanced PostgreSQL
- event-driven architecture
- fintech backend patterns

---

# License

MIT