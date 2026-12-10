# Deployment Playbook

Four one-page templates I use to take an AI system from a business problem to something people rely on. Copy a template into a doc, fill it in with the customer, and keep it current as the deployment runs.

Each template ends with an example from a real deployment.

- [1. Value case](#1-value-case)
- [2. Eval gate](#2-eval-gate)
- [3. Escalation design](#3-escalation-design)
- [4. Adoption plan](#4-adoption-plan)

---

## 1. Value case

Write it before anyone builds anything. If you can't fill in the baseline, the first job is to measure it.

| | |
|---|---|
| **Outcome** | What changes for the business, in one sentence |
| **Owner** | The executive who will judge success |
| **KPI** | The one number that proves it, and how it is measured |
| **Baseline** | That number today, measured the same way |
| **Target** | The number that makes this worth the investment |
| **Phase one must prove** | The smallest result that justifies phase two |
| **Expand when** | The trigger for widening scope (more users, more workflows, more markets) |
| **We commit** | What the deployment team delivers, and by when |
| **You commit** | Data access, subject-matter experts' time, a decision-maker, a pilot group |
| **Cost to watch** | Inference cost per task, people time, vendor tools |
| **Kill criteria** | What would make us stop or change course |

> **Example (Lenskart):** KPI was conversion on the recommendation flow, baseline 3%. The GPT-4 face-shape recommender launched only after it passed a 500+ case eval suite, then lifted conversion to 7.5% in three months.

---

## 2. Eval gate

Nothing reaches users until it passes. Every change to the logic that matters re-runs the gate.

- [ ] **Test set from real traffic.** Real multi-turn conversations, including the awkward ones, not invented happy paths
- [ ] **Rubric owned by domain experts.** The people who do the work today decide what "good enough" means
- [ ] **Hard fails listed.** The answers that must never happen (for health: advice that is unsafe for a stated condition)
- [ ] **Scores with thresholds.** For example faithfulness and answer relevancy, each with a pass line agreed in advance
- [ ] **Regression on every change.** Prompt, retrieval, tool or model changes all re-run the full set
- [ ] **Cost and latency on the same report.** Quality alone doesn't decide a launch or a model swap
- [ ] **Failure patterns, not just failures.** Group failures into patterns and fix the pattern

> **Example (Bugzy):** the in-house nutritionists wrote the rubric and made the call on whether a response was good enough. Their flags moved from single bad answers to patterns, such as "it keeps getting fermented foods wrong for PCOS users".
>
> **Example (model migration):** because faithfulness and relevancy evals ran on every change, moving a production workload from GPT-4o to Llama 3.2 11B was a measured decision: 30% lower cost at 85%+ quality parity.

---

## 3. Escalation design

Decide where the agent stops before launch, not after the first angry customer.

| | |
|---|---|
| **The agent handles** | Tasks it may complete end to end |
| **The agent never handles** | Tasks that always go to a person, whatever the confidence |
| **Escalate when** | Triggers: low confidence, user frustration, money or safety at stake, repeated failure, user asks for a person |
| **Handoff carries** | What the person receives so the user never repeats themselves: summary, history, what the agent tried |
| **Who picks it up** | Team, hours, and response time |
| **Line owner** | The person who reviews escalations and moves the line as models improve |
| **Review cadence** | How often the line is re-checked against the escalation data |

> **Example (Goodsy):** the agent completes refunds, order changes and subscription changes, and resolves 65% of 24K monthly tickets without a human. The rest go to the support team, who were trained on the handoff.

---

## 4. Adoption plan

A deployment nobody uses has failed. The people who work alongside the AI decide whether it sticks.

- [ ] **Name who is affected.** Teams whose work changes, and what changes for each
- [ ] **Hear the fear early.** "So you are replacing us" is a real concern, so answer it with a real role
- [ ] **Give them ownership.** Make the experts the quality bar: eval authors, reviewers, the people who request features
- [ ] **Train on the new workflow,** not on the tool: handoffs, edge cases, when to override
- [ ] **Pilot group first.** Start with people who want it, then widen
- [ ] **Measure adoption, not access.** Usage, override rate, escalation rate, and the value-case KPI
- [ ] **Feed what you learn back.** Field signal goes to product and to the next deployment's templates

> **Example (Bugzy):** the nutritionists went from screenshotting every wrong answer to the founders, to owning the evals, to requesting features by month three. [Full story](https://www.shivamtiwari.si/posts/nutritionists-should-own-evals/)
>
> **Example (Ergode):** alongside building AI agents such as a listing optimizer, I trained the client's team to use AI in their day-to-day work.
