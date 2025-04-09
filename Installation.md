## Prerequisites

* [Node.js v22.11.0](https://nodejs.org/en/download)
* NPM v10.9.0
* [PostgreSQL](https://www.postgresql.org/download/) / [Docker](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/linux/)
* [Cohere API Key](https://dashboard.cohere.com/api-keys)

## Dependencies

```bash
# Install dependencies
npm install
```

## Environment Variables

Create a `.env` file in the project’s root directory.

```bash
touch .env
```

Copy the content of .env-example to .env.

```bash
cat .env-example > .env
``` 

Fill it with the configured database values and the Gemini API Key.

```bash
# GEMINI AI
GEMINI_API_KEY=""

# DATABASE
DB_HOST=""
DB_PORT=""
DB_USERNAME=""
DB_PASSWORD=""
DB_NAME=""
```

## Launching the Infrastructure (optional)

Starting the database with `docker compose`

```bash
docker compose up db -d
docker compose up redis -d
```

## Running the App

```bash
# development
npm run start

# watch mode
npm run start:dev

# production mode
npm run start:prod
```

## Testing

```bash
# unit tests
npm run test

# e2e tests
npm run test:e2e

# coverage tests
npm run test:cov
```

## Migrations

```bash
# generate a migration file
npm run typeorm migration:generate src/database/migrations/[migration-name]

# run migration
npm run typeorm migration:run
```