
```md
# Frontend Architecture (Next.js)

## Structure
- App Router pages under `src/app`
- Shared components under `src/components`
- API client in `src/lib/api.ts`
- Auth state stored via `AuthProvider` (token + user)

```mermaid
flowchart TD
  Pages[App Router Pages] --> Components[UI Components]
  Pages --> Lib[API client]
  Components --> Auth[AuthProvider]
  Lib --> API[Backend API]

Auth handling
	•	Login/Register store JWT in localStorage
	•	apiFetch() automatically adds Authorization: Bearer <token>
	•	Protected pages redirect to /login if unauthenticated