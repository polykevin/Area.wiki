# Getting Started

## Prerequisites
- Docker + Docker Compose
- Node.js (for local web dev if needed)

## Run the full stack
```bash
docker compose up --build
```

## URLs
- Backend: `http://localhost:8080`
- Web client: `http://localhost:8081`

## Environment variables

We do not commit .env files. Each developer must create local environment values:
- web/.env.local for frontend variables
- backend/.env (or docker environment variables) for backend secrets

## Typical dev workflow
- Start DB + backend
- Run migrations
- Run the web client
- Test login/register and catalog endpoints