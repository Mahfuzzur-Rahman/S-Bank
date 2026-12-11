# S Bank Dispute Agent: Build Plan (v1)

Tickets are grouped into milestones that follow the pipeline. Each one links back to the doc it comes from. Size: S = half a day, M = 1 day, L = 2 days.

## M1: Foundation
| ID | Ticket | Size | Done when |
|---|---|---|---|
| B-01 | Repo setup: Python project, linting, tests, CI on every push | S | CI runs green on an empty test |
| B-02 | Synthetic data generator for customers, cards, transactions, merchants | M | 500 customers and 20k transactions created from one command |
| B-03 | Database schema from data-model.md | M | All 10 tables created with a migration |
| B-04 | Audit log writer (append-only, payload hash) | S | Every write test leaves an AuditEvent |

## M2: Intake and tools
| ID | Ticket | Size | Done when |
|---|---|---|---|
| B-05 | `POST /disputes` and `GET /disputes/{id}` | M | Case created with case_id and due_at |
| B-06 | Input guardrails: masking, deadline check, injection flag | M | Test set of 20 bad inputs all caught |
| B-07 | MCP server with the 7 read-only tools | L | Each tool returns only listed fields |
| B-08 | Tool call limit (10 per case) and error capture | S | 11th call is refused and logged |

## M3: Agent brain
| ID | Ticket | Size | Done when |
|---|---|---|---|
| B-09 | Agent loop: plan, call tools, write recommendation | L | Runs end to end on 5 sample cases |
| B-10 | Recommendation format with reasons linked to evidence_id | M | Output passes the schema check |
| B-11 | Fallback to manual queue when the LLM is down | S | Simulated outage sends case to manual queue |

## M4: Output checks and judge
| ID | Ticket | Size | Done when |
|---|---|---|---|
| B-12 | Output guardrails: amount limits, data-leak scan, unlinked reasons | M | Test set of 15 bad outputs all blocked |
| B-13 | Risk router: risky or low-confidence goes to the judge | S | Routing rules covered by tests |
| B-14 | LLM-as-judge with rubric and score | M | Judge scores 20 labelled cases, results saved |

## M5: Human review
| ID | Ticket | Size | Done when |
|---|---|---|---|
| B-15 | Review queue API sorted by due date | S | Oldest due case comes first |
| B-16 | `POST /disputes/{id}/decision` with override tracking | M | overrode_agent set correctly |
| B-17 | Simple reviewer screen (Streamlit) | M | Analyst can read a case and decide in one screen |

## M6: Evaluation and demo
| ID | Ticket | Size | Done when |
|---|---|---|---|
| B-18 | Golden test set: 50 labelled disputes across all 5 reason codes | M | Set saved with expected outcomes |
| B-19 | Eval script: accuracy, override rate, cost and time per case | M | One command prints a report |
| B-20 | Demo video and README walkthrough | M | 3-minute video linked in README |
