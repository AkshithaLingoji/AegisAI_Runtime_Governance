# Working Instructions for Codex

## Project identity

This repository is an independent implementation of AegisAI Runtime Governance. Do not treat an external or team-owned reference repository as this repository's codebase.

## Current stage

The project is at P0: scope, threat model, and architecture. There is no application implementation yet.

## Required workflow

1. Read `README.md`, `docs/PROJECT_SCOPE.md`, `docs/THREAT_MODEL.md`, and `docs/SYSTEM_ARCHITECTURE.md` before proposing code.
2. Explain the current state and identify contradictions, ambiguities, and missing acceptance criteria.
3. Work in small, reviewable increments. Ask before making major architectural or dependency decisions.
4. For each proposed change, state its purpose, files affected, security implications, and how it will be tested.
5. Prefer test-first development for security-relevant behaviour.
6. Run relevant tests and lint/type checks after implementation; report exact commands and outcomes.
7. Never report a test as passing unless it was actually run and passed.
8. Keep documentation synchronized with implemented behaviour.

## Boundaries

- Do not copy code wholesale from another project.
- Do not claim framework integrations, security guarantees, or production readiness without implementation and evidence.
- Do not add FastAPI, a database, an agent framework, or other major dependencies without explaining the need and obtaining approval.
- Do not silently expand the scope.
- Do not use generated code that the maintainer cannot explain; explain non-trivial code and design choices in accessible language.

## Response format

For each task, provide:
- What you inspected
- What you propose to change and why
- Key design decisions and alternatives
- Tests/checks to run
- Limitations or unresolved questions

The maintainer is learning software engineering while building this project. Optimize for understanding and correctness, not speed or code volume.
