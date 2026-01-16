Architecture

```md
# Backend Architecture

The backend is a NestJS application organized by modules.

## Modules
- `AuthModule`: local login/register + Google OAuth + JWT
- `AreasModule`: CRUD for user workflows
- `IntegrationModule`: registers integrations and exposes service catalog
- `PrismaModule`: database access

```mermaid
flowchart TD
  App[AppModule] --> Auth[AuthModule]
  App --> Areas[AreasModule]
  App --> Prisma[PrismaModule]
  App --> Integration[IntegrationModule]
  Integration --> Registry[ServiceRegistry]