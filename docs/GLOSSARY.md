# Glossary

Short, interview-ready definitions for terms used in IncidentLens.

## Modular Monolith

A single deployable backend application organized into clear internal modules.

In IncidentLens, this means we start with one Spring Boot app, but keep incidents, postmortems, persistence, and AI integration separated.

Why it matters: simple deployment, clear boundaries, and room to grow.

## Hexagonal Architecture

An architecture style where business logic sits at the center and external systems connect through ports and adapters.

In IncidentLens, use cases should not depend directly on Spring controllers, PostgreSQL, Redis, queues, or AI providers.

Why it matters: easier testing, easier replacement of tools, and cleaner interview story.

## Port

An interface that describes what the application needs from the outside world.

In IncidentLens, an AI postmortem generator port may define what the app needs from an AI system without knowing which provider is used.

Why it matters: the application depends on capability, not vendor details.

## Adapter

Code that connects a port to a real technology or provider.

In IncidentLens, a fake AI adapter can be used first, then an OpenAI adapter can be added later.

Why it matters: adapters keep external details outside core logic.

## Domain

The core business concepts and rules of the system.

In IncidentLens, domain concepts include incidents, timeline events, services, and postmortems.

Why it matters: the domain should stay stable even if frameworks or databases change.

## Use Case

An application operation that coordinates domain behavior to fulfill a user or system goal.

In IncidentLens, examples will include creating an incident, adding a timeline event, and generating a postmortem draft.

Why it matters: use cases keep business workflows out of controllers.

## AI Provider Boundary

A design boundary that hides the concrete AI provider behind an application interface.

In IncidentLens, postmortem generation should call a port instead of directly calling OpenAI or another provider.

Why it matters: it supports testing, provider replacement, cost control, and safer AI integration.
