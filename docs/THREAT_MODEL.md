# Threat Model

**Status:** Initial draft — assumptions require review.

## 1. Assets to protect

- User and tenant data
- Credentials, tokens, and identity context
- Tool permissions and registration data
- Integrity of governance decisions
- Integrity of the action passed to an executor
- Audit records and decision provenance

## 2. Trust boundaries

1. User or calling application to agent
2. Agent to governance evaluator
3. Governance evaluator to policy and identity data
4. Governance decision to execution gateway
5. Execution gateway to external tool or resource
6. Runtime components to persistent storage

The agent is not itself the authority that grants permission to perform an operation.

## 3. Initial threat scenarios

| Threat | Example | Security question |
|---|---|---|
| Excessive authority | Agent requests an operation beyond its granted scope | Is authorization checked independently of agent claims? |
| Intent drift | Proposed operation no longer serves the user's task | How is mismatch or ambiguity handled? |
| Policy conflict | Two applicable policies disagree | Is the conflict resolved deterministically and safely? |
| Stale authorization | Permissions change after evaluation | Is authorization revalidated at the execution boundary? |
| Action substitution | Arguments or target change after approval | Is the executed action bound to the evaluated action? |
| Replay | A previously authorized request is submitted again | Are idempotency and replay controls needed? |
| Missing context | Identity, policy, or resource data is unavailable | Does the system fail safely? |
| Audit tampering | Decision evidence is altered or deleted | What integrity guarantees are required? |

## 4. Security principles to evaluate

- Least privilege
- Default deny or defer when authorization cannot be established
- Separation of identity, policy evaluation, and execution
- Explicit decision reasons
- Revalidation at sensitive boundaries
- Integrity protection for action identity and audit evidence

These are design principles to validate, not claims that controls are implemented.

## 5. Non-goals and limitations

This project will not claim to eliminate prompt injection, guarantee semantic understanding of natural language, or make an unsafe external tool safe by itself. The precise threat coverage must be stated and tested.

## 6. Open questions

- What identity provider or credential model is assumed?
- Which actor is authoritative for user intent?
- How are policy versions selected and revoked?
- What constitutes an immutable action fingerprint?
- What is the recovery model when a tool call has an unknown outcome?
- Which audit integrity guarantees are achievable in the intended deployment?
