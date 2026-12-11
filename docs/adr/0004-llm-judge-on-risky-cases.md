# ADR 0004: LLM-as-judge runs only on risky or low-confidence cases

- Status: Accepted
- Date: 2026-12-11

## Context
A second model checking every case adds cost and delay. Most simple cases don't need it.

## Decision
A small judge model scores a recommendation against a rubric (G-Eval style) only when the case is high value, flagged as risky, or the agent's confidence is low. Its score goes to the human reviewer with the case.

## Consequences
- Lower cost and faster simple cases.
- The routing rule must be tuned so risky cases aren't missed.
- Future option: replace the judge with Jev, TypeSafe AI's fast scoring model.
