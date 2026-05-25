# CRUD REST API

A REST API built with Node.js, Express, and PostgreSQL for managing items.

## Prerequisites

- [Node.js](https://nodejs.org/) 18+
- [PostgreSQL](https://www.postgresql.org/) 14+

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Copy the environment file and adjust values:

   ```bash
   cp .env.example .env
   ```

3. Create the database and table:

   ```bash
   psql -U postgres -f db/init.sql
   ```

   Or connect to PostgreSQL and run the SQL in `db/init.sql` manually.

4. Start the server:

   ```bash
   npm run dev
   ```

## API Endpoints

| Method | Endpoint        | Description      |
|--------|-----------------|------------------|
| GET    | `/health`       | Health check     |
| GET    | `/api/items`    | List all items   |
| GET    | `/api/items/:id`| Get one item     |
| POST   | `/api/items`    | Create an item   |
| PUT    | `/api/items/:id`| Update an item   |
| DELETE | `/api/items/:id`| Delete an item   |

## Examples

**Create an item**

```bash
curl -X POST http://localhost:3000/api/items \
  -H "Content-Type: application/json" \
  -d '{"name": "Widget", "description": "A useful widget"}'
```

**List all items**

```bash
curl http://localhost:3000/api/items
```

**Get one item**

```bash
curl http://localhost:3000/api/items/1
```

**Update an item**

```bash
curl -X PUT http://localhost:3000/api/items/1 \
  -H "Content-Type: application/json" \
  -d '{"name": "Updated Widget", "description": "New description"}'
```

**Delete an item**

```bash
curl -X DELETE http://localhost:3000/api/items/1
```

## Cursor MCP (postgres)

This project includes a **postgres** MCP server in `.cursor/mcp.json` so the agent can inspect schemas and run read-only SQL against your database.

1. Ensure PostgreSQL is running and `DATABASE_URL` in `.env` is correct.
2. Open **Settings → Features → MCP Servers** and enable **postgres**.
3. Restart Cursor if the server does not appear.

The MCP uses `DATABASE_URL` from your project `.env` file.

## Environment Variables

| Variable       | Description                          | Default |
|----------------|--------------------------------------|---------|
| `PORT`         | Server port                          | `3000`  |
| `DATABASE_URL` | PostgreSQL connection string         | —       |
