# AegisAI Runtime Governance

An independent Python implementation exploring runtime governance for tool-using AI agents.

The system's long-term goal is to evaluate proposed agent actions against task intent, identity, permissions, organizational policy, and execution-time constraints before those actions reach external tools.

## Project status

**Stage:** P0 — scope, threat model, and architecture

This repository is a clean, independent implementation. An existing team project may be studied separately as a reference, but its code is not copied into this repository.

Planned capabilities are goals, not claims about what is already implemented:
- Agent and principal identity
- Task and intent context
- Policy evaluation
- Risk and approval decisions
- Action authorization
- Controlled execution boundary
- Audit records
- Security and adversarial evaluation
- API and agent-framework integrations

## Engineering principles

1. Requirements before implementation.
2. Small, reviewable changes.
3. Tests for security-relevant behaviour.
4. Explicit trust boundaries and fail-safe defaults.
5. No claim of support or effectiveness without evidence.
6. Keep proposed, implemented, and experimentally validated capabilities distinct.

## Development

The project targets Python 3.12. Development commands and dependencies will be finalized with the first implementation milestone.

## Documentation

- [Project scope](docs/PROJECT_SCOPE.md)
- [Threat model](docs/THREAT_MODEL.md)
- [System architecture](docs/SYSTEM_ARCHITECTURE.md)

## Current status

No application features have been implemented yet.
