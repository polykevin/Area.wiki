
```md
# OAuth (Google)

## Web redirect flow

```mermaid
sequenceDiagram
  participant User
  participant Web
  participant API as NestJS
  participant Google

  User->>Web: Click Google sign-in
  Web->>API: GET /auth/google
  API->>Google: Redirect (client_id, redirect_uri)
  Google-->>API: /auth/google/callback?code=...
  API-->>Web: Redirect /services?token=JWT
  Web->>Web: Save token and navigate to /areas

Common issue: redirect_uri_mismatch

The redirect URI must match EXACTLY between:
	•	Google Cloud Console
	•	Backend GOOGLE_CALLBACK_URL
	•	The actual URL used in the OAuth flow

Example:
	•	http://localhost:8080/auth/google/callback

Frontend redirect handling

After OAuth, the frontend reads the token query param, stores it, then redirects to /areas.