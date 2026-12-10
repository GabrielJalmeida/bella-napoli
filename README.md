# Bella Napoli

Backend of an ordering system for a pizzeria, developed in Python with PostgreSQL and SQLAlchemy, focusing on business rules, data persistence, checkout, payments and automated tests.

> **Status:** In development — the backend's domain and services core is implemented and validated. The HTTP API layer will be built in the next step.

## Overview

Bella Napoli is being developed as an ordering system capable of representing the flow of a purchase from product configuration to order completion and payment processing.

The backend currently covers catalog, product variants, customers, addresses, orders, pizza customization, delivery, opening hours, pricing, status history and payments.

The application uses PostgreSQL for persistence, SQLAlchemy for object-relational mapping and Alembic for versioning the database schema.

## Main features

* Catalog with categories, products and variants.
* Configuration of whole and half-and-half pizzas.
* Selection of flavors and crusts with pricing rules.
* Customer and address registration.
* Orders with items and data recorded at the time of purchase.
* Calculation of subtotal, delivery fee and total.
* Validation of served delivery zones.
* Opening hours control.
* History of order status changes.
* Checkout with pickup or delivery.
* Payments in cash, card and demonstrative PIX.
* Control of payment attempts and states.
* Idempotent confirmation of PIX payments.
* Expiration of PIX payments.
* Database migrations with Alembic.
* Scripts for initial loading of catalog, crusts, delivery zones and hours.
* Automated test suite for domain rules and services.

## Architecture

The backend separates responsibilities between business rules, application services and persistence.

```mermaid
flowchart LR
    A[Application / future API] --> B[Services]
    B --> C[Domain]
    B --> D[SQLAlchemy Models]
    D --> E[(PostgreSQL)]

    F[Alembic] --> E
    G[Pytest] --> C
    G --> B
```

### Layer organization

| Directory       | Responsibility                                                     |
| --------------- | ------------------------------------------------------------------ |
| `app/domain/`   | Business rules, validations, pricing and state transitions         |
| `app/services/` | Order, checkout and payment flows                                  |
| `app/models/`   | SQLAlchemy models persisted in the database                        |
| `app/db/`       | Database integration configuration                                 |
| `app/core/`     | Central application settings                                       |
| `alembic/`      | Migrations and schema evolution                                    |
| `scripts/`      | Initial load scripts and utilities                                 |
| `tests/`        | Automated tests                                                    |

## Tech Stack

### Backend

* Python
* SQLAlchemy
* PostgreSQL
* Alembic

### Testing

* Pytest

## Project structure

```text
bella-napoli/
├── backend/
│   ├── alembic/
│   │   └── versions/
│   ├── app/
│   │   ├── core/
│   │   ├── db/
│   │   ├── domain/
│   │   ├── models/
│   │   └── services/
│   ├── scripts/
│   ├── tests/
│   ├── .env.example
│   ├── alembic.ini
│   └── requirements.txt
├── docs/
├── frontend/
└── README.md
```

## Database

The project uses PostgreSQL as its main database.

Schema evolution is controlled by Alembic migrations, currently covering entities related to:

* categories and products;
* product variants;
* cl
