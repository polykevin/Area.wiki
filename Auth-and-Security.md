Security

```md
# Auth and Security

## Local auth (email/password)
- `POST /auth/register` returns `{ access_token, user }`
- `POST /auth/login` returns `{ access_token, user }`

```mermaid
sequenceDiagram
  participant Web
  participant API
  participant DB

  Web->>API: POST /auth/register
  API->>DB: Create user (bcrypt)
  API-->>Web: access_token + user

JWT

JWT is used as Bearer token on protected routes.

sequenceDiagram
  participant Web
  participant API

  Web->>API: GET /areas (Authorization: Bearer JWT)
  API-->>Web: 200 OK or 401

Security basics
	•	Hash passwords with bcrypt
	•	Never commit secrets
	•	JWT secret must be set in production
	•	OAuth tokens stored per-user per-service