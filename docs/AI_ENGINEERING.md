# AI Engineering

AI is part of the architecture, but it should not dominate the first phase.

## Principle

Treat AI providers as replaceable external systems.

The application should depend on an interface, not a concrete provider.

## Early Strategy

1. Define the AI use case.
2. Create a port for the AI capability.
3. Use a fake adapter first.
4. Add deterministic tests.
5. Add real provider integration later.

## First AI Capability

Generate a draft postmortem from incident details and timeline events.

## Concerns To Track Later

- Prompt versioning
- Provider abstraction
- Cost control
- Retry behavior
- Timeouts
- Response validation
- Audit logs
- Sensitive data handling
- Human approval before saving generated output
