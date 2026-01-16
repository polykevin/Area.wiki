
# Architecture Overview

## High-level architecture

### System overview

```mermaid
flowchart LR
  U["User"] --> W["Web Client (Next.js)"]
  W -->|"REST API"| API["Backend API (NestJS)"]

  API --> DB[("PostgreSQL")]

  API --> SR["Service Registry"]
  SR --> INT["Integrations"]
  INT --> EXT["External APIs"]

  API --> ENG["Automation Engine"]
  ENG --> DB

AREA lifecycle (Action → Reaction)

sequenceDiagram
    participant User
    participant Web as Web Client
    participant API as Backend API
    participant DB as PostgreSQL
    participant Engine as Automation Engine
    participant Provider as External Service

    User->>Web: Create AREA
    Web->>API: POST /areas
    API->>DB: Save AREA
    API-->>Web: 201 Created

    Engine->>Provider: Poll / Webhook / Listen
    Provider-->>Engine: Event triggered
    Engine->>DB: Fetch enabled AREAs
    Engine->>Provider: Execute reaction
```

Design goals
	•	Modularity
Services are implemented as plug-ins and dynamically registered.
	•	Maintainability
Clear separation of concerns using NestJS modules and Prisma ORM.
	•	Scalability
The Service Registry and Automation Engine allow easy addition of new services.
	•	Security
JWT authentication and OAuth tokens are securely stored per user and service.


Runtime summary
	1.	The user creates an AREA from the web interface
	2.	The backend validates and stores the workflow
	3.	The automation engine listens for external service events
	4.	Matching actions trigger reactions automatically