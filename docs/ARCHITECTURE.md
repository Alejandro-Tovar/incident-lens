# Architecture

## Style

IncidentLens will use a modular monolith with Hexagonal Architecture.

The backend should keep business logic independent from Spring, databases, HTTP, and AI providers.

## Dependency Direction

```text
api -> application -> domain
infrastructure -> application
```

The domain does not depend on infrastructure.

## Backend Modules

Planned package direction:

```text
domain/
  incident/
  servicecatalog/
  postmortem/

application/
  incident/
  postmortem/
  ports/

infrastructure/
  persistence/
  ai/
  config/

api/
  rest/
  dto/
```

## Rules

- Controllers call application use cases.
- Use cases coordinate domain behavior.
- Domain objects should not know about HTTP, JPA, OpenAI, Redis, or queues.
- External systems are accessed through ports.
- Infrastructure adapters implement those ports.
- Tests should prefer application behavior over framework wiring.

## First Architectural Bet

AI postmortem generation should be modeled as an outbound port.

Example concept:

```text
PostmortemDraftGenerator
```

Early implementation can be fake. Real providers come later.
