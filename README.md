# CeylonCart

CeylonCart is an e-commerce application currently implemented with a NestJS API and PostgreSQL database.

## Technology stack

- NestJS 12
- TypeScript
- Prisma ORM
- PostgreSQL 17
- Docker Compose
- Vitest
- bcrypt

## Project structure

```text
CeylonCart/
├── backend/
│   ├── prisma/
│   │   ├── migrations/
│   │   └── schema.prisma
│   ├── src/
│   │   ├── prisma/
│   │   └── users/
│   └── test/
├── docker-compose.yml
└── README.md
```

## Prerequisites

- Node.js 20 or newer
- npm
- Docker with Docker Compose

## Getting started

### 1. Start PostgreSQL

From the project root, run:

```bash
docker compose up -d
```

This creates a PostgreSQL database named `ceyloncart` and exposes it on port `5432`.

### 2. Configure the backend

Create `backend/.env`:

```dotenv
DATABASE_URL="postgresql://ceyloncart_user:Paboda123@localhost:5432/ceyloncart"
PORT=3000
```

The database credentials above match the development configuration in `docker-compose.yml`.

For production, replace the credentials and database URL with environment-specific values. Keep `.env` and real credentials out of source control.

### 3. Install dependencies

```bash
cd backend
npm install
```

### 4. Generate the Prisma client and run migrations

```bash
npx prisma generate
npx prisma migrate deploy
```

For local schema development, use `npx prisma migrate dev` instead of `migrate deploy`.

### 5. Start the API

Development mode:

```bash
npm run start:dev
```

The API is available at `http://localhost:3000`.

Production build:

```bash
npm run build
npm run start:prod
```

## API endpoints

### Health/root

```http
GET /
```

Returns `Hello World!`.

### Register a user

```http
POST /users/register
Content-Type: application/json

{
  "firstName": "Paboda",
  "lastName": "Perera",
  "email": "paboda@example.com",
  "password": "secure-password"
}
```

Password requirements:

- Minimum 8 characters
- Maximum 72 characters

The API validates the request body and returns the created user without the password.

## Testing

Run unit tests from `backend`:

```bash
npm test
```

Run end-to-end tests:

```bash
npm run test:e2e
```

Generate a coverage report:

```bash
npm run test:cov
```

Lint and build:

```bash
npm run lint
npm run build
```

## Database commands

Open Prisma Studio:

```bash
cd backend
npx prisma studio
```

Create a new migration after changing `prisma/schema.prisma`:

```bash
npx prisma migrate dev --name <migration-name>
```

Stop the PostgreSQL container:

```bash
docker compose down
```

To remove the database data as well:

```bash
docker compose down -v
```
