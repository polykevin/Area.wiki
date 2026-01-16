
```md
# Architecture Overview

## High-level architecture

```mermaid
flowchart LR
  U[User] --> W[Web Client (Next.js)]
  W -->|REST| API[Backend API (NestJS)]
  API --> DB[(PostgreSQL)]
  API --> SR[Service Registry]
  SR --> INT[Integrations]
  INT --> EXT[External APIs]

Runtime: Action → Reaction

sequenceDiagram
  participant User
  participant Web as Web Client
  participant API as Backend API
  participant DB as Postgres
  participant Engine as Automation Engine
  participant Provider as External Provider

  User->>Web: Create AREA
  Web->>API: POST /areas
  API->>DB: Save AREA
  API-->>Web: 201 Created

  Engine->>Provider: Poll/Hook/Listen
  Provider-->>Engine: Trigger event
  Engine->>DB: Fetch enabled AREAs
  Engine->>Provider: Execute reaction

Design goals
	•	Modularity (services are plug-ins)
	•	Maintainability (NestJS modules + Prisma)
	•	Scalability (services registry + engine)
	•	Security (JWT auth + OAuth tokens storage)