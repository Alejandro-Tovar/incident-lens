# Domain Model

Initial domain scope stays small.

## Core Concepts

### Incident

Represents a production or service-impacting event.

Key fields later:

- Title
- Severity
- Status
- Started time
- Resolved time
- Affected service
- Summary

### Timeline Event

Represents something that happened during an incident.

Examples:

- Alert received
- Impact confirmed
- Mitigation started
- Service recovered

### Service

Represents a system owned by a team.

Examples:

- Payments API
- Notification Worker
- Customer Portal

### Postmortem

Represents the structured learning artifact after an incident.

Possible sections:

- Problem statement
- Impact
- Root cause
- Resolution
- Action items
- AI generation metadata

## Modeling Rule

Add only the fields needed by the current milestone. Avoid speculative modeling.
