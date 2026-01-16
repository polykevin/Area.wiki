# Services and Integrations

A "service" is a plug-in describing:
- service metadata (id, displayName)
- actions (triggers)
- reactions (executions)
- hooks (polling/webhook listeners)

## Service Registry

```mermaid
flowchart LR
  IntegrationModule -->|register()| ServiceRegistry
  ServiceRegistry -->|getAll()| CatalogEndpoint[GET /services/catalog]
  CatalogEndpoint --> WebUI[Services page]

ServiceDefinition contract

classDiagram
  class ServiceDefinition {
    +string id
    +string displayName
    +ActionDefinition[] actions
    +ReactionDefinition[] reactions
  }
  class ActionDefinition {
    +string id
    +string name
    +match(payload, params) bool
  }
  class ReactionDefinition {
    +string id
    +string name
    +execute(ctx) Promise
  }

Current services
	•	Google (Gmail):
	•	Action: new_email
	•	Reaction: send_email