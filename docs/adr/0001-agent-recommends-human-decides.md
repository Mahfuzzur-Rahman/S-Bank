# ADR 0001: The agent recommends, a person decides

- Status: Accepted
- Date: 2026-12-11

## Context
Card disputes move real money and affect customers. A wrong refund or a wrong denial is costly, and Dana's team is accountable for every outcome.

## Decision
The agent gathers evidence and writes a recommendation with its reasons. A member of the fraud operations team approves, changes or rejects it. The agent never closes a case on its own in v1.

## Consequences
- Safer, and easier to explain to compliance.
- Slower than full automation, since every case needs a person.
- Later we can let low-risk cases auto-close once the data shows the agent is reliable.
