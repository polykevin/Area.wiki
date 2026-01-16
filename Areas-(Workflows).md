```md
# Areas (Workflows)

An AREA is an automation configured by the user:
- name + description
- action service + action type + action params
- reaction service + reaction type + reaction params
- active flag

```mermaid
flowchart LR
  A[Action Service] --> AT[Action Type]
  AT --> AP[Action Params]
  AP --> R[Reaction Service]
  R --> RT[Reaction Type]
  RT --> RP[Reaction Params]

Endpoints
	•	GET /areas
	•	POST /areas
	•	GET /areas/:id
	•	PUT /areas/:id
	•	DELETE /areas/:id