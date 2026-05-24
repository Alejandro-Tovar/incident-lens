# Learning Notes

This file will collect milestone recaps and interview-ready terminology.

Keep entries short, practical, and tied to IncidentLens.

## Template

### Milestone

Name:

Date:

### Engineer Level

- What we built:
- Architecture, patterns, or tools used:
- Why those choices fit:
- Pros:
- Cons or tradeoffs:
- Interview talking points:

### Plain English

Short explanation of what changed and why it matters.

### Terminology

Define the important terms introduced in this milestone.

For reusable definitions, also update `docs/GLOSSARY.md`.

Use this format:

```text
Term:
General meaning:
How we use it in IncidentLens:
Why it matters:
```

### Cat Terms

Simple analogy for the same idea.

### What You Should Be Able To Explain

- Key concept 1
- Key concept 2
- Key tradeoff

## Milestone 1: Foundation

Date: 2026-05-24

### Engineer Level

We created the project foundation: repository structure, architecture docs, roadmap, AI strategy, and workflow rules.

We chose a backend-first modular monolith using Hexagonal Architecture.

This gives us strong boundaries without adding distributed-system complexity too early.

Pros:

- Clear structure for future development.
- Easier to explain in interviews.
- AI coding agents have project rules to follow.

Tradeoffs:

- More planning before code.
- Architecture may feel abstract until the first vertical slice exists.

Interview talking point:

- "I started with a documented architecture and milestone plan before writing code, so the project could grow intentionally instead of becoming a random CRUD app."

### Plain English

We prepared the ground before building the app.

The project now has a purpose, a roadmap, architecture rules, and a place for future backend code.

### Terminology

```text
Modular Monolith:
General meaning: One deployable backend application organized into clear internal modules.
How we use it in IncidentLens: We start with one Spring Boot backend, but separate areas like incidents, postmortems, persistence, and AI.
Why it matters: It keeps deployment simple while still teaching clean boundaries.
```

```text
Hexagonal Architecture:
General meaning: An architecture style where business logic stays in the center and external systems connect through ports and adapters.
How we use it in IncidentLens: Incident and postmortem use cases should not depend directly on Spring controllers, PostgreSQL, Redis, or AI providers.
Why it matters: It makes the system easier to test, explain, and change.
```

```text
AI Provider Boundary:
General meaning: A design boundary that hides the concrete AI service behind an interface.
How we use it in IncidentLens: Postmortem generation will call a port first, then a fake or real AI adapter later.
Why it matters: We can learn AI engineering without locking the app to one provider too early.
```

### Cat Terms

We picked the layout of the cat room before buying toys.

Food, bed, litter box, and scratching post each get their own place. Later, we can swap toys without rebuilding the room.

### What You Should Be Able To Explain

- Why we started with docs before code.
- What a modular monolith is.
- What Hexagonal Architecture is.
- Why AI should be behind a boundary.
