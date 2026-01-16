# Database Schema (Prisma)

```mermaid
erDiagram
  USER ||--o{ SERVICEAUTH : has
  USER ||--o{ AREA : owns

  USER {
    int id
    string email
    string provider
    string providerId
    datetime createdAt
  }

  SERVICEAUTH {
    int id
    int userId
    string service
    string accessToken
    string refreshToken
  }

  AREA {
    int id
    int userId
    string name
    string actionService
    string actionType
    json actionParams
    string reactionService
    string reactionType
    json reactionParams
    boolean active
  }