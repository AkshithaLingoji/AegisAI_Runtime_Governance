# Project Scope

**Status:** Draft — to be refined before implementation.

## 1. Problem

Tool-using AI agents can request operations against external systems such as files, APIs, databases, and business applications. A system that governs these operations needs to decide whether a proposed action is permitted in its current context, rather than trusting the agent's generated request by default.

## 2. Intended outcome

Build an independent Python system that can inspect a proposed action and produce a traceable governance decision before execution.

Initial decision vocabulary under consideration:
- `ALLOW`
- `DENY`
- `REQUIRE_APPROVAL`
- `DEFER`

The semantics and precedence of these outcomes must be specified and tested before implementation.

## 3. In-scope questions

- Who or what is requesting the action?
- Which task and user intent does the action claim to serve?
- Which tool operation and resource are involved?
- Which permissions and policies apply?
- What should happen when required information is absent, invalid, or ambiguous?
- How can the system ensure the action executed is the action that was evaluated?
- What evidence should be recorded for later review?

## 4. Out of scope for the first milestone

- A production-ready hosted service
- Broad support for every agent framework
- A polished administrative dashboard
- Claims of detecting all prompt injection or malicious content
- Automatic execution of arbitrary tools

## 5. Initial milestones

1. P0: scope, threat model, architecture, and acceptance criteria
2. P1: Python package foundation and domain contracts
3. P2: identity, registrations, and permissions
4. P3: deterministic policy evaluation and decision model
5. P4: persistence and execution-boundary design
6. Later: approvals, APIs, integrations, audit improvements, and adversarial evaluation

## 6. Definition of done

A capability is considered implemented only when:
- Its behaviour is specified.
- Its implementation exists in this repository.
- Relevant automated tests pass in the supported environment.
- Important failure modes are tested.
- Documentation accurately describes limitations.

## 7. Ownership and provenance

This repository is an independent implementation. Any external code, designs, papers, or reference projects used during development must be acknowledged appropriately. Do not copy code from another project without confirming the applicable permission and license.
