# ADR 0003: Guardrails are plain code, not prompts

- Status: Accepted
- Date: 2026-12-11

## Context
Rules like filing deadlines, amount limits and card-number masking must hold every time. A prompt can be ignored or talked around.

## Decision
Input and output guardrails are written as normal code that runs before and after the model: card-number masking, deadline checks, amount limits, required fields and prompt-injection checks.

## Consequences
- Rules are testable with ordinary unit tests.
- The model can't bypass them.
- New rules need a code change, not a prompt edit.
