# Domidy CRM API

NestJS API for Domidy CRM, with JWT auth, MySQL, billing, and email campaigns.

## Screenshot

TODO: add a screenshot or API overview image if you want one on the repo page.

## Features

- Clients, employees, leads, budgets, projects, and cash flow
- JWT auth and tenant admin routes
- Dashboard summary
- Email sending, templates, and campaign queue
- Asaas billing webhooks
- Firebase Storage and Google GenAI modules

## Tech Stack

- NestJS 10, TypeScript
- Prisma 5 with MySQL
- JWT, bcrypt, Nodemailer
- RabbitMQ, Firebase Admin, Google GenAI
- Jest and SuperTest

## Getting Started

```bash
npm install
npm run prisma:deploy
npm run prisma:generate
npm run seed
npm run start:dev
```

Copy `.env.example` to `.env`. Required groups include `DATABASE_URL`, `DATABASE_TEST_URL`, `PORT`, `JWT_SECRET`, SMTP, Firebase, and RabbitMQ variables.

The API listens on port `5001` by default and uses the `/api` prefix.

## Tests

```bash
npm test
npm run test:cov
npm run test:e2e
```

`test:e2e` expects `DATABASE_TEST_URL` and a local ngrok tunnel, as described in `scripts/run-e2e.js`.

## Project Status

This API serves `crm_frontend`.
