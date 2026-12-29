# Inside Riverside

Inside Riverside is a community application for sharing posts, connecting with friends, browsing local businesses, listing items for sale and chatting.

## Explore the application

- The [API reference](docs/api.md) describes the endpoints and bearer authentication.
- The [TypeScript server](src/) groups handlers by feature. Start with [the server entry point](src/index.ts) to see how the routes fit together.
- The [React frontend](frontend/) runs separately from the API.

## Local development

Use [.env.example](.env.example) as a template for a local `.env` file. Set the database and authentication values before starting the API and PostgreSQL with `docker compose up --build` from the repository root.

In a second terminal, start the Vite development server.

```sh
cd frontend
npm ci
npm run dev
```
