# Webhook Inspector

A study project that recreates the idea behind [webhook.cool](https://webhook.cool): a single URL to capture, inspect, and debug webhook requests in real time, with an extra twist — automatically generating a TypeScript handler from the received payloads using AI.

## How it works

1. The application exposes a capture URL (`http://localhost:3333/capture/*`) that accepts HTTP requests of any method.
2. Every request sent to that URL is persisted to the database (method, path, IP, headers, query params, content-type/length, and body).
3. The web dashboard lists captured requests in real time and lets you inspect each one in detail (overview, headers, query params, and formatted body).
4. You can select one or more requests and ask the AI to generate a TypeScript handler with Zod validation based on the real payloads received.

## Stack

Monorepo managed with **pnpm workspaces**.

### Backend (`api/`)

- [Fastify](https://fastify.dev/) with [`fastify-type-provider-zod`](https://github.com/turkerdev/fastify-type-provider-zod) for typed routes
- [Zod](https://zod.dev/) for schema validation
- [Drizzle ORM](https://orm.drizzle.team/) + PostgreSQL
- [Scalar API Reference](https://github.com/scalar/scalar) for interactive API documentation (`/docs`)
- [AI SDK](https://sdk.vercel.ai/) with [Google Gemini](https://ai.google.dev/) for generating handlers
- TypeScript, tsx, and Biome

### Frontend (`web/`)

- [React 19](https://react.dev/) + [Vite](https://vite.dev/)
- [TanStack Router](https://tanstack.com/router) and [TanStack Query](https://tanstack.com/query)
- [Tailwind CSS v4](https://tailwindcss.com/)
- [Radix UI](https://www.radix-ui.com/) (dialog, checkbox)
- [Shiki](https://shiki.style/) for syntax highlighting of the generated code
- `react-resizable-panels` for the resizable panel layout

## Requirements

- [Node.js](https://nodejs.org/) 20+
- [pnpm](https://pnpm.io/) 10+
- [Docker](https://www.docker.com/) (to run PostgreSQL) or your own database instance
- A [Google AI Studio](https://aistudio.google.com/) API key for the handler-generation feature

## Getting started

Clone the repository and install dependencies from the root (pnpm resolves both workspaces):

```bash
pnpm install
```

### 1. Database

Start PostgreSQL with Docker:

```bash
cd api
docker compose up -d
```

### 2. Backend

Copy the environment variables file and fill in the values:

```bash
cp api/.env.example api/.env
```

```env
NODE_ENV=development
PORT=3333
DATABASE_URL=postgresql://docker:docker@localhost:5432/webhook_inspector
GOOGLE_GENERATIVE_AI_API_KEY="your-key-here"
```

Run the migrations and, optionally, seed the database with fake data (Stripe-style payloads):

```bash
cd api
pnpm db:migrate
pnpm db:seed   # optional
```

Start the API:

```bash
pnpm start:dev
```

The API runs at `http://localhost:3333`, and the interactive docs are available at `http://localhost:3333/docs`.

### 3. Frontend

In another terminal:

```bash
cd web
pnpm dev
```

The web app runs at `http://localhost:5173` (Vite default).

## Usage

1. Copy the capture URL shown at the top of the dashboard (`http://localhost:3333/capture`).
2. Send HTTP requests to that URL (e.g., configure it as a webhook endpoint in a service like Stripe, GitHub, etc., or use `curl`/Postman).
3. Requests show up in the sidebar list in real time; click one to see its full details.
4. Select one or more requests and click **Generate handler** to have the AI build a TypeScript handler with Zod validation based on the real payloads.

## Project structure

```
.
├── api/                  # Fastify backend
│   └── src/
│       ├── db/           # Schema, migrations, and seed (Drizzle)
│       ├── env/          # Environment variables validation
│       └── routes/       # API routes (capture, fetch, get, delete, generate)
└── web/                  # React frontend
    └── src/
        ├── components/   # Sidebar, webhook list, detail panel, UI
        ├── http/schemas/ # Zod schemas shared with the frontend
        └── routes/       # Routes (TanStack Router)
```

## Main endpoints

| Method   | Route                 | Description                                             |
| -------- | ---------------------- | -------------------------------------------------------- |
| `ALL`    | `/capture/*`           | Captures any request and persists it to the database     |
| `GET`    | `/api/webhooks`        | Lists captured requests (cursor-based pagination)         |
| `GET`    | `/api/webhooks/:id`    | Details of a captured request                             |
| `DELETE` | `/api/webhooks/:id`    | Removes a captured request                                 |
| `POST`   | `/api/generate`        | Generates a TypeScript handler from selected payloads      |

## Status

A study project built to practice Fastify + Drizzle + Zod on the backend and React + TanStack on the frontend, along with generative AI integration. Not intended for production use.

## License

Distributed under the [MIT](./LICENSE.md) license.
