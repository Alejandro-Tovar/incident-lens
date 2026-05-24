# Codex Instructions For IncidentLens

Read these files before making project changes:

1. `docs/PROJECT_CHARTER.md`
2. `docs/ARCHITECTURE.md`
3. `docs/ROADMAP.md`
4. `docs/CODEX_WORKFLOW.md`
5. `docs/DECISION_LOG.md`
6. Latest note in `docs/sessions/`

## Project Rules

- Keep the project backend-first until the roadmap says otherwise.
- Prefer small, reviewable milestones.
- Preserve Hexagonal Architecture boundaries.
- Keep domain logic independent from Spring, HTTP, persistence, queues, caching, and AI providers.
- Treat AI providers as external systems behind ports and adapters.
- Do not add infrastructure tools without documenting the reason.
- Update docs when architecture or roadmap decisions change.
- Update `docs/sessions/` after meaningful work so another agent can resume.

## Learning Rule

After each milestone or major chunk, add or update a learning recap in `docs/LEARNING_NOTES.md`.

The recap must include:

- Engineer-level explanation.
- Plain English explanation.
- Interview-ready terminology.
- Cat terms analogy.
- What the user should be able to explain.

Keep it concise.
