## Wiki Pages
- [[Getting Started]]
- [[Architecture Overview]]
- [[Backend Architecture]]
- [[Frontend Architecture]]
- [[Mobile Architecture]]
- [[Auth and Security]]
- [[OAuth (Google)]]
- [[Services and Integrations]]
- [[Automation Engine]]
- [[Areas (Workflows)]]
- [[API Reference]]
- [[Database Schema]]
- [[Accessibility (Web)]]
- [[Troubleshooting]]
- [[Roadmap]]


# AREA Wiki

AREA is an automation platform inspired by IFTTT/Zapier.

A user creates an **AREA**:
- **Action**: a trigger event (e.g. "New email received")
- **Reaction**: an automated consequence (e.g. "Send an email")

## Project stack
- **Web**: Next.js (App Router)
- **Backend**: NestJS + Prisma
- **Database**: PostgreSQL
- **Infra**: Docker Compose

## Key concepts
- **Service**: an integration provider (Google, Discord, etc.)
- **Action**: a trigger emitted by a service
- **Reaction**: an execution performed by a service
- **AREA**: an automation linking one action to one reaction

## Technologies Used
- Backend: NestJS, Prisma, PostgreSQL
- Frontend: Next.js (React)
- Authentication: JWT, Google OAuth 2.0
- Infrastructure: Docker, Docker Compose
- Accessibility: WCAG-based improvements (Lighthouse 100)

## Where to start
- Getting Started
- Architecture Overview
- Auth and Security
- Services and Integrations
- Automation Engine