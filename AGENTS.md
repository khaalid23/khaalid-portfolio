# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project Overview

This is a full-stack portfolio project with:

- `client/`: React + TypeScript + Vite + Tailwind frontend
- `server/`: Node.js + Express + TypeScript backend with MongoDB

Main backend endpoint:

- `POST /api/contact` in `server/src/server.ts`

## Repository Map

- `README.md`: setup and deployment overview
- `client/src/components/`: reusable UI pieces (header, footer, cards)
- `client/src/sections/`: page sections rendered in `App.tsx`
- `server/src/server.ts`: Express app bootstrap and contact API handler
- `server/.env.example`: required environment variables

## Setup Commands

Run from repository root:

```bash
cd client && npm install
cd ../server && npm install
```

Environment setup:

```bash
cd server
cp .env.example .env
```

Set `MONGODB_URI` in `server/.env`.

## Common Development Commands

Frontend (`client/`):

```bash
npm run dev
npm run lint
npm run build
```

Backend (`server/`):

```bash
npm run dev
npm run build
npm start
```

## Change Guidelines

1. Keep changes scoped to the request; avoid broad refactors.
2. Preserve TypeScript strictness and existing coding style.
3. Do not commit secrets or real credentials (`.env` must stay local).
4. If API payload/response shape changes, update frontend usage in the same task.
5. Prefer small, focused commits with descriptive commit messages.

## Validation Checklist

Before finishing a task, run the checks relevant to touched areas:

- Frontend changes:
  - `cd client && npm run lint`
  - `cd client && npm run build`
- Backend changes:
  - `cd server && npm run build`

If local dependencies are not installed yet, install them first.

## Notes for Agents

- The app is a single-page portfolio assembled in `client/src/App.tsx`.
- Contact form submissions should continue to POST to `/api/contact`.
- Backend currently stores messages in MongoDB database `portfolio`, collection `messages`.
