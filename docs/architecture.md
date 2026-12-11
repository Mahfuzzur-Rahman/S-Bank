# S Bank Dispute Agent: Architecture (v1)

## What it does
A customer or analyst files a card dispute. The agent gathers the evidence, checks it against the rules, and recommends an outcome. A person on Dana's fraud operations team makes the final decision. Every step is written to an audit log.

## Diagram

```mermaid
flowchart LR
    U["Customer or analyst files a dispute"] --> IN["Intake API"]
    IN --> GI["Input guardrails"]
    GI --> BR["Agent brain (LLM)"]
    BR <--> MCP["MCP tool layer"]
    MCP --> TX[("Card transactions")]
    MCP --> CU[("Customer records")]
    MCP --> ME[("Merchant data")]
    BR --> GO["Output guardrails"]
    GO --> RK{"Risky or low confidence?"}
    RK -- "Yes" --> JU["LLM-as-judge"]
    RK -- "No" --> HR["Human review: fraud ops team"]
    JU --> HR
    HR --> DC["Final decision sent to customer"]

    IN -.-> AL[("Audit log")]
    BR -.-> AL
    GO -.-> AL
    JU -.-> AL
    HR -.-> AL
```

## Components

| Part | Job |
|---|---|
| Intake API | Takes the dispute in and gives it a case ID |
| Input guardrails | Plain code: masks card numbers, checks the filing deadline, blocks prompt injection in the customer's text |
| Agent brain | LLM that plans the investigation, calls tools and writes a recommendation with reasons |
| MCP tool layer | The only way the agent reaches bank data, with read-only tools for transactions, customers and merchants |
| Output guardrails | Plain code: checks amount limits, required fields and that no card number leaks out |
| LLM-as-judge | Small model that scores risky or low-confidence cases against a rubric (G-Eval style) |
| Human review | Dana's team approves, changes or rejects the recommendation |
| Audit log | Records every input, tool call, score and decision |

## Design principles
1. The agent recommends. A person decides.
2. Guardrails are plain code, not prompts, so they can't be talked around.
3. The judge runs only on risky or low-confidence cases, to keep cost and delay down.
4. If it isn't in the audit log, it didn't happen.

## Future upgrades (not in v1)
- Jev, TypeSafe AI's fast scoring model, as a possible replacement for the LLM-as-judge.
