# ADR 0005: Every step is written to an audit log

- Status: Accepted
- Date: 2026-12-11

## Context
Banks must be able to show how each dispute was decided. Debugging an agent also needs a full record of what it saw and did.

## Decision
Every input, tool call, guardrail result, judge score and human decision is written to an append-only audit log, linked by case ID. Card numbers are masked before logging.

## Consequences
- Full trail for compliance and debugging.
- More storage, and the log itself must be protected.
