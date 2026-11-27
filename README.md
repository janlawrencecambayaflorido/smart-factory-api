# Automated Smart Factory and Production Line Tracking System - Backend API

ITEC 116 Final Project - Systems Integration Backend Prototype.
A REST API that tracks production lines, machines, products, production output and
machine status history, secured with JWT authentication and role-based access control
(Admin, Supervisor, Operator).

## Tech Stack
- NestJS 11 (Node.js)
- TypeORM 0.3
- MySQL / MariaDB (XAMPP)
- JWT (passport-jwt) + bcryptjs password hashing
- class-validator (input validation), @nestjs/throttler (login rate limit)
- Postman (API testing)

## How to Run Locally
1. Install Node.js (LTS) and XAMPP. Start **MySQL** in the XAMPP Control Panel.
2. In phpMyAdmin create an empty database named `smart_factory_db`.
3. Clone and install:
   ```bash
   git clone https://github.com/janlawrencecambayaflorido/smart-factory-api.git
   cd smart-factory-api
   npm install
   ```
4. Copy `.env.example` to `.env` and fill in your values.
5. Start the server:
   ```bash
   npm run start:dev
   ```
   API base URL: `http://localhost:3000/api/v1`
6. In Postman, import `postman/Smart_Factory_API.postman_collection.json`
   and run **1. Auth → Login as Admin** first.

A default Admin account is created on first run from `ADMIN_EMAIL` / `ADMIN_PASSWORD` in `.env`.

## Project Structure
```
smart-factory-api/
├── src/                  NestJS source code (one folder per module)
│   ├── auth/             Login, JWT strategy, guards
│   ├── users/            User accounts and roles
│   ├── production-lines/ Production lines
│   ├── machines/         Machines and status
│   ├── products/         Products
│   ├── production-records/ Daily output and defects
│   ├── machine-logs/     Machine activity history
│   ├── common/           Shared guards, decorators, filters, enums
│   └── main.ts           App entry point
├── postman/              Postman workspace
│   ├── collection/       Collection source (one YAML file per request)
│   ├── globals/          Workspace globals
│   └── Smart_Factory_API.postman_collection.json   Import this file
├── .env.example          Environment variables template
└── README.md
```

## Modules and Endpoints (29)
| # | Module | Method | Endpoint |
|---|---|---|---|
| 1 | Auth | POST | /api/v1/auth/login |
| 2 | Auth | GET | /api/v1/auth/me |
| 3 | Auth | POST | /api/v1/auth/logout |
| 4 | Users | POST | /api/v1/users |
| 5 | Users | GET | /api/v1/users |
| 6 | Production Lines | GET | /api/v1/production-lines |
| 7 | Production Lines | GET | /api/v1/production-lines/:id |
| 8 | Production Lines | POST | /api/v1/production-lines |
| 9 | Production Lines | PUT | /api/v1/production-lines/:id |
| 10 | Production Lines | PATCH | /api/v1/production-lines/:id |
| 11 | Production Lines | DELETE | /api/v1/production-lines/:id |
| 12 | Production Lines | GET | /api/v1/production-lines/:id/machines |
| 13 | Machines | GET | /api/v1/machines |
| 14 | Machines | GET | /api/v1/machines/:id |
| 15 | Machines | POST | /api/v1/machines |
| 16 | Machines | PATCH | /api/v1/machines/:id |
| 17 | Machines | DELETE | /api/v1/machines/:id |
| 18 | Products | GET | /api/v1/products |
| 19 | Products | GET | /api/v1/products/:id |
| 20 | Products | POST | /api/v1/products |
| 21 | Products | PATCH | /api/v1/products/:id |
| 22 | Products | DELETE | /api/v1/products/:id |
| 23 | Production Records | GET | /api/v1/production-records |
| 24 | Production Records | GET | /api/v1/production-records/:id |
| 25 | Production Records | POST | /api/v1/production-records |
| 26 | Production Records | DELETE | /api/v1/production-records/:id |
| 27 | Machine Logs | GET | /api/v1/machine-logs |
| 28 | Machine Logs | GET | /api/v1/machine-logs/:id |
| 29 | Machine Logs | POST | /api/v1/machine-logs |
