---

```md
# API Reference

## Auth
- `GET /auth/health`
- `POST /auth/register`
- `POST /auth/login`
- `GET /auth/me` (JWT)

## OAuth
- `GET /auth/google`
- `GET /auth/google/callback`

## Areas (JWT required)
- `GET /areas`
- `POST /areas`
- `GET /areas/:id`
- `PUT /areas/:id`
- `DELETE /areas/:id`

## Services catalog (JWT may be required depending on implementation)
- `GET /services/catalog`