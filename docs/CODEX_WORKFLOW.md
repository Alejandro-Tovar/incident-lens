# Codex Workflow

This repo should be easy for Codex or another AI coding agent to continue.

## Before Coding

Read these files first:

1. `docs/PROJECT_CHARTER.md`
2. `docs/ARCHITECTURE.md`
3. `docs/ROADMAP.md`
4. `docs/DECISION_LOG.md`
5. `docs/GLOSSARY.md`
6. Latest file in `docs/sessions/`

## Working Rules

- Keep changes milestone-sized.
- Update docs when architecture changes.
- Prefer existing structure over new patterns.
- Do not add tools without a clear reason.
- Add tests with each behavior change.
- Keep AI provider logic behind ports.
- Update `docs/sessions/` after each meaningful session.

## Prompt Pattern

Use prompts like:

```text
Read the project docs first. Implement the next roadmap item while preserving the documented architecture. Keep the change small and include tests.
```

## Review Checklist

- Does the change respect dependency direction?
- Is business behavior outside controllers?
- Are external systems behind ports?
- Are tests focused on behavior?
- Did docs need an update?
- Did the session note need an update?

## Session Continuity Rule

At the end of each meaningful session, create or update a note in `docs/sessions/`.

The note should make it possible for another agent to continue without chat history.

Include:

- Session goal.
- Completed work.
- Decisions made.
- Current git state.
- Next steps.
- Context for the next agent.

## Milestone Learning Recap Rule

After each milestone or major chunk, provide a concise learning recap.

The recap should help the user explain the work in interviews, not just know that files changed.

Use this structure:

```text
Engineer Level
- What we built.
- Which architecture, patterns, or tools were used.
- Why those choices fit this project.
- Pros, cons, and tradeoffs.
- Interview talking points.

Plain English
- What changed in simple terms.
- Why it matters.
- What the user should understand before moving on.

Terminology
- Define key terms used in the milestone.
- Explain what each term means generally.
- Explain how each term applies in IncidentLens.
- Keep definitions short and interview-ready.

Cat Terms
- Explain the same idea with a simple playful analogy.

What You Should Be Able To Explain
- The key concepts the user should be ready to say out loud.
```

Example terminology style:

```text
Hexagonal Architecture:
A backend architecture style that keeps business logic in the center and external tools like databases, HTTP APIs, queues, and AI providers on the outside. In IncidentLens, this helps us replace PostgreSQL, Redis, or an AI provider without rewriting core use cases.
```
