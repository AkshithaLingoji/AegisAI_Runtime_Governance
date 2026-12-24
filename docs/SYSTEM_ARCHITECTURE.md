# System Architecture

**Status:** Conceptual baseline — not an implemented architecture.

## 1. Design objective

Place a governance decision point between a tool-using agent and the external operation it wants to perform.

## 2. Proposed high-level flow

```text
User / Calling Application
          |
          v
     AI Agent
          |
          | proposed action + task context
          v
   Governance Evaluator
      |      |      |
      v      v      v
   Identity Policy Intent
      |      |      |
      +------+------+ 
             |
             v
       Decision Record
             |
       +-----+-------------------+
       |         |       |       |
       v         v       v       v
     ALLOW     DENY   APPROVAL  DEFER
       |
       v
 Execution Boundary
       |
       v
 External Tool / Resource
       |
       v
 Evidence / Audit Store
```

This is a conceptual flow. Exact components, synchronous boundaries, and persistence semantics remain to be decided.

## 3. Candidate module responsibilities

| Module | Responsibility |
|---|---|
| Domain | Core types, invariants, and decision vocabulary |
| Identity | Resolve the requesting principal and its authority |
| Context | Represent task, intent, resource, and execution context |
| Policy | Evaluate applicable rules and resolve conflicts |
| Evaluation | Coordinate checks and produce a decision |
| Enforcement | Bind the decision to the action crossing the execution boundary |
| Storage | Persist registrations, decisions, and audit evidence |
| Interfaces | Define contracts for external tools and future integrations |

These are proposed boundaries, not existing packages.

## 4. Key architectural constraint

An evaluator that only returns a decision does not, by itself, guarantee that the external operation is safe. The execution boundary must ensure that the action being executed is the same action that was evaluated, and decide how to handle stale decisions, retries, and uncertain tool outcomes.

## 5. Decisions still open

- Modular monolith versus another deployment shape
- Domain model and package boundaries
- Policy representation and versioning
- Persistence technology and transaction boundaries
- Action canonicalization and fingerprinting
- Approval lifecycle
- External tool adapter contract
- Audit retention and integrity model

## 6. Architecture decision records

Significant decisions should be recorded under `docs/adr/` with context, options, decision, consequences, and status.
