# S Bank Dispute Agent: Project Risks (v1)

Likelihood and impact: Low, Medium, High. Reviewed at the end of every sprint.

| # | Risk | Likelihood | Impact | What we do about it | Owner |
|---|---|---|---|---|---|
| R1 | Agent accuracy too low to be useful | Medium | High | Golden test set early (B-18); measure from the first working agent; tune prompts and tools before adding features | Sam |
| R2 | Synthetic data too clean, so results look better than real life | High | Medium | Add messy cases on purpose: vague text, missing merchant data, typos, mixed reasons | Sam |
| R3 | LLM costs grow too high | Medium | Medium | Track cost per case in the eval (B-19); use a small model for the judge; cache tool results within a case | Sam |
| R4 | Scope creep: adding chat, card network filing or auto-close | Medium | High | Anything not in the charter goes to a "later" list, not the current sprint | Sam |
| R5 | Prompt injection gets past guardrails | Medium | High | Grow the injection test set each sprint; judge reviews every flagged case | Sam |
| R6 | Schedule slips (58-day plan alongside job search and work shifts) | High | Medium | Each sprint ends with something demoable; cut M6 polish before cutting tests | Sam |
| R7 | Judge disagrees with humans too often to be trusted | Medium | Medium | Compare judge scores to labelled cases (B-14); only use it as a flag, never a decision | Sam |
| R8 | LLM provider outage or API change | Low | Medium | Manual queue fallback (B-11); model name kept in config, not code | Sam |
| R9 | Unclear policy rules lead to inconsistent recommendations | Medium | High | Write the get_policy rules as plain data first and get Dana's sign-off | Sam, Dana |
| R10 | Demo is hard for non-technical viewers to follow | Medium | Medium | Reviewer screen (B-17) plus a 3-minute walkthrough of one real case | Sam |

## Top 3 to watch now
1. R1, accuracy: build the golden set before the agent gets fancy.
2. R6, schedule: protect small daily progress over big weekend pushes.
3. R4, scope: say no to new features until M6 is done.
