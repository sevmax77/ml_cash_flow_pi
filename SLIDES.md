---
marp: true
theme: default
paginate: true
---

# ML-Powered Cashflow Coaching
### End-to-end design overview

**Goal:** Forecast SMB cashflow and deliver plain-language coaching tips.

**Assumptions:** AWS platform · batch cadence is sufficient (no real-time
requirement) · non-technical end users · integrates with existing bank/
accounting data connections.

---

## Delivery Approach — Ship Fast, Learn, Iterate

- **Week 1–2:** rules-only walking skeleton, end-to-end, behind a feature
  flag, to a small beta cohort — validates plumbing/UX before any ML
- **Week 3–6:** forecasting, pattern detection, LLM phrasing, guardrails
  added **one at a time**, each shadow-tested before promotion
- **Post-launch:** weekly ship cadence for prompts/rules/models — gated by
  automated evals, not manual sign-off; rollback = flag flip, not redeploy

Big-bang launches don't work when "is this tip good?" is subjective —
fast, reversible, measured iterations do.

---

## Architecture

![w:1100](assets/slide_arch.svg)

Batch ingestion (PII/PCI scrubbed) → lake → features → multi-tiered
forecasting (Prophet / DeepAR / LightGBM / heuristics) + pattern detection
→ structured trigger extraction → LLM phrases plain-language coaching tips
from injected variables → **guardrail check** (PII, numeric grounding,
hedged language, compliance/tone, confidence) → app delivery → feedback
loop back into retraining. Failed guardrail checks are suppressed or
human-reviewed.

---

## Key Decisions

- **Serverless-first** (Glue, Lambda, Batch Transform) → fast prototyping,
  low ops overhead, cost scales with usage
- **Batch, not real-time** forecasting → matches actual need, cheaper
- **SageMaker Feature Store** → no train/serve feature skew
- **Multi-tiered forecasting** → Prophet (seasonality), DeepAR-style model
  (per-client payment latency/cold-start), LightGBM (tactical), and
  **deterministic heuristics for fixed costs** (payroll/tax/rent —
  no ML needed for near-certain obligations)
- **Structured trigger extraction before the LLM** → LLM never sees raw
  time-series, only pre-computed anomaly/opportunity records
- **Rules layer over ML output** → coaching stays explainable, not a black
  box
- **Guardrail check before delivery** → PII scrub, numeric grounding
  (injected variables, no hallucinated numbers), hedged non-prescriptive
  language, compliance/tone, confidence threshold — non-negotiable given
  sensitive financial + PII data reaching non-technical users
- **Model Registry + CI/CD** → reproducible, safe rollback
- **Feature flags gating every change** → deploy ≠ release, enables weekly
  shipping + instant rollback

Supports rapid prototyping, clear scale-up path, and long-term
maintainability.

---

## AI Engineering Practices

- **Offline evals in CI** — every prompt/model change scored against a
  curated + synthetic scenario set (LLM-as-judge + rule checks) before merge
- **RAG for cold start** — vector-store retrieval of anonymized cohort
  playbooks grounds tips for businesses with thin history
- **Prompt-injection defense** — free-text inputs (transaction memos)
  treated as untrusted, isolated in the prompt, tested with an adversarial
  eval suite
- **Cost/latency-aware model routing** — small/cheap model by default,
  escalate to a larger model only for low-confidence/high-stakes tips
- **LLM-specific observability** — prompt version, hallucination/guardrail
  trigger rate, tokens/cost/latency per tip, eval pass-rate over time

---

## Delivering Insights to Non-Technical Users

- Plain-language, action-oriented tip first (not a chart)
- One simple supporting visual (cash health indicator)
- Max 1–3 prioritized tips at a time
- Optional drill-down for curious/technical users
- Feedback loop (helpful / dismiss / act-on) improves relevance over time
- Guardrails run on every tip before delivery — nothing unchecked reaches
  a user
- Example: *"Your cash cushion is shrinking. Forecasts show a tight spot
  around August 5th because Client X typically pays late. Action item:
  send an automated reminder, or offer a 2% discount for immediate
  payment."* Language is hedged ("forecasts show", not "you must") and
  numbers come from injected variables, not the LLM.

---

## Communication & Collaboration

- Full design doc = technical source of truth; this deck = stakeholder-
  facing summary
- ADRs capture the "why" behind key technical decisions
- **Weekly demos** of real, working output ground discussion — not monthly
  status decks
- **Iterative loop, continuous not sprint-boxed:**
  Advisors define "useful coaching" → Data Scientists build/label models →
  Engineers ship behind a flag → Advisors + users evaluate → feedback
  drives the next weekly iteration

---

## Open Questions

- Forecast freshness SLA — daily or weekly?
- How do we label "actionable" for training data?
- Cold-start handling for new businesses with little history?
- Any compliance review needed (borders on financial advice)?
