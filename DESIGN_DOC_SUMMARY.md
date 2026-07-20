# Cashflow Coaching Feature — Condensed Design Summary
*(2–3 page version — see `DESIGN_DOC_FULL.md` for full detail)*

## 1. Problem & Assumptions

We're adding an ML-powered coaching feature that forecasts SMB cashflow and
delivers plain-language, actionable tips. Key assumptions: AWS as the
platform, batch (daily/weekly) forecasting is sufficient (no real-time
requirement), users are largely non-technical business owners, and this
integrates into an existing product with existing bank/accounting data
connections.

## 2. Delivery Approach

This is built and shipped **incrementally, not as one big-bang launch**:
week 1–2 ships a rules-only "walking skeleton" end-to-end behind a
feature flag to a small beta cohort; forecasting models, pattern
detection, the LLM phrasing layer, and guardrails are then added one at a
time over the following weeks, each shadow-tested against the previous
version before being promoted via the flag. After launch, prompt/rule/
model changes ship weekly (not per-sprint), gated by automated evals and
guardrail checks rather than manual sign-off — rollback is a flag flip,
not a redeploy. See `DESIGN_DOC_FULL.md` Section 2 for the full rollout
plan.

## 3. Architecture

<img src="assets/summary_arch.svg" alt="Condensed architecture diagram" width="100%" />

*(Mermaid source: [`diagrams/summary_arch.mmd`](diagrams/summary_arch.mmd))*

**Flow:** Transactions ingested from bank/accounting APIs → PII/PCI
detection & tokenization → stored in an S3 lake → cleaned and turned into
time-series features → fed into a **multi-tiered forecasting layer**
(Prophet for seasonal revenue, a DeepAR-style model for per-client
invoice payment latency, LightGBM for tactical/classification needs, and
deterministic heuristics — no ML — for fixed costs like payroll/tax/rent)
and a pattern/anomaly detector → outputs are converted into **structured,
anonymized trigger records** with exact figures (e.g. "cash balance drops
below 30-day buffer in 18 days") → a Coaching Insight Generator (hosted
LLM, given only those structured variables, never raw time-series) phrases
plain-language, prioritized tips → a **guardrail check** (PII leakage,
numeric grounding, hedged non-prescriptive language, compliance/tone,
confidence threshold) before anything reaches a user → delivered via app/
notifications → user actions feed back in to improve future models.
Failed/flagged tips are suppressed or routed to human review rather than
shown. Monitoring runs across the whole pipeline for both system health and
model quality, including guardrail trigger rates.

## 4. Key Design Decisions & Rationale

| Decision | Rationale |
|---|---|
| Serverless-first (Glue, Lambda, Batch Transform) | Fast to prototype, low ops burden, cost scales with usage |
| Batch forecasting, not real-time | Matches actual coaching cadence needs; simpler and cheaper |
| SageMaker Feature Store | Prevents train/serve feature skew, reusable across models |
| Multi-tiered forecasting (Prophet / DeepAR / LightGBM / heuristics) | No single model fits seasonality, client-specific payment behavior, and near-certain fixed costs equally well; heuristics avoid needlessly probabilistic output for known obligations |
| Structured trigger extraction before any LLM step | An LLM should never read a raw time-series directly — pre-computing anomalies/opportunities as structured records keeps the LLM's job limited to phrasing |
| Rules layer on top of ML output | Keeps coaching tips explainable and controllable, not a black box |
| Guardrail check before delivery (PII scrub, numeric grounding via injected variables, hedged language, compliance/tone, confidence threshold) | Financial + potentially-PII data reaching non-technical users demands an explicit safety gate, not just "trust the model" |
| Model Registry + CI/CD | Reproducibility, safe rollback, auditability |
| Prompt/eval pipeline (offline evals, LLM-as-judge + rule checks, versioned prompts) | Prompt changes are code changes and need the same regression safety net — catches tone/grounding regressions before they reach users |
| RAG-based cold-start grounding (vector store of anonymized cohort playbooks) | Gives new businesses with little history relevant, grounded coaching instead of a generic fallback |
| Feature flags gating every model/prompt/rule change | Decouples deploy from release, enabling weekly shipping and instant rollback instead of infrequent, risky releases |

These choices support **rapid prototyping** (serverless, notebook-first
workflow), **scalability** (each component has a documented upgrade path,
e.g. Glue→EMR, Batch Transform→real-time endpoint), and **maintainability**
(IaC, modular pipeline stages, shared feature store).

## 5. Delivering Insights to Non-Technical Users

- Lead with a plain-language, action-oriented statement, not a chart.
- One simple visual (cash health indicator + basic forecast line) as
  supporting context only.
- Limit to 1–3 prioritized tips at a time to avoid overwhelm.
- Optional drill-down for curious/technical users.
- Feedback (helpful/dismiss/act-on) captured to keep improving relevance.
- Every tip passes a **guardrail check** (no PII leakage, numbers grounded
  in injected variables so nothing is invented, hedged non-prescriptive
  language, best/expected/worst-case ranges rather than false precision,
  compliant tone, minimum confidence) before it's shown; failures are
  suppressed or sent to human review, never shown unchecked.

## 6. Communication & Collaboration

- **This doc** is the technical source of truth; a **1-page exec summary**
  (this document) serves non-technical stakeholders.
- **ADRs** capture the "why" behind key technical decisions for future
  reference.
- **Weekly demos** of real, working (even partial) output ground
  stakeholder discussion — not monthly status decks.
- **Iterative loop:** Business advisors define what "useful coaching" looks
  like → Data scientists build/label features and models around that →
  Engineers ship behind a flag → Advisors and real users evaluate →
  feedback drives the next weekly iteration, continuously rather than on
  fixed sprint boundaries.

## 7. Open Questions

- Required forecast freshness SLA (daily vs weekly)?
- How do we define/label "actionable" for training data?
- Cold-start handling for businesses with little transaction history?
- Any regulatory/compliance review needed given this borders on financial
  advice?
