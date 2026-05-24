# Project Charter

## Name

IncidentLens

## Purpose

Build a backend-first portfolio project that demonstrates senior-level backend architecture, system design, and AI engineering.

The project will start small and expand in deliberate phases.

## Product Idea

IncidentLens helps engineering teams manage incidents, track timelines, and generate structured postmortem drafts through an AI integration boundary.

The AI layer is treated as an external dependency behind application ports. Early versions may use fake or local implementations before real providers are added.

## Primary Learning Goals

- Practice Hexagonal Architecture.
- Model a realistic backend domain.
- Build testable use cases.
- Separate domain logic from frameworks.
- Design AI integrations safely.
- Document the system so AI tools can continue work consistently.

## Non-Goals For Early Phases

- No frontend at first.
- No microservices.
- No Kubernetes.
- No real OpenAI dependency in the first backend slice.
- No large framework abstractions before the domain needs them.

## Success Criteria

- The repo explains itself clearly.
- Each milestone is small and reviewable.
- Architecture decisions are documented.
- Tests protect core behavior.
- AI is integrated through clear boundaries, not controller-level shortcuts.
