# Decision Log

Use this file for lightweight architecture decisions.

## 2026-05-24: Backend-first project

Decision: Start with backend architecture before frontend polish.

Reason: The project goal is to improve backend design, system design, and AI engineering.

## 2026-05-24: Modular monolith

Decision: Start as a modular monolith.

Reason: It keeps deployment simple while still allowing strong boundaries.

## 2026-05-24: Hexagonal Architecture

Decision: Use Hexagonal Architecture.

Reason: It protects the domain from framework, database, and AI provider details.

## 2026-05-24: Fake AI before real provider

Decision: Add a fake AI adapter before OpenAI or any real provider.

Reason: This keeps early tests deterministic and focuses learning on architecture first.
