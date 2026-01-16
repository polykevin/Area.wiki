---


```md
# Error Handling and Logging

## Backend
- Use HTTP exceptions for expected errors:
  - 401 Unauthorized
  - 409 Conflict
  - 404 Not Found
- Log important lifecycle events:
  - registered services
  - hook trigger events
  - reaction execution results

## Frontend
- Show friendly error messages in forms
- Avoid leaking sensitive error details