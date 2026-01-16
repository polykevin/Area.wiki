# Troubleshooting

## Next.js start error: no production build
Run:
```bash
npm run build
npm run start

```bash

Docker: port already allocated (5432)

Stop previous containers or change DB port mapping.

OAuth redirect mismatch

Ensure the redirect URI matches exactly in:
	•	Google Cloud Console
	•	backend env (GOOGLE_CALLBACK_URL)
	•	actual callback URL