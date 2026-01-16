```md
# Automation Engine

The engine is responsible for:
1) receiving events (hooks/polling)
2) matching events to user's enabled AREAs
3) executing the corresponding reaction

```mermaid
flowchart TD
  Hook[Hook / Polling] --> Engine[AutomationEngine]
  Engine --> DB[(Postgres)]
  DB -->|enabled AREAs| Engine
  Engine --> Reaction[Reaction execution]
  Reaction --> Provider[External API]
```
Matching logic

An action definition provides match(payload, params) to determine whether the event matches a configured AREA.