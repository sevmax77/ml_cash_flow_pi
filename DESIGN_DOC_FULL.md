# ML-Powered Cashflow Coaching Feature — Full Design Document

**Author:** ML Engineering
**Status:** Draft for review
**Scope:** End-to-end ML system that forecasts small-business cashflow and
delivers actionable coaching tips.

---

## 1. Assumptions

Stating assumptions up front since several inputs were not specified in the
brief:

1. **Cloud platform:** AWS is the target platform (per stakeholder direction).
2. **Data source:** Historical financial transactions come from connected
   bank feeds / accounting software (e.g., via Plaid, Xero, QuickBooks APIs),
   plus any first-party transaction data already stored by the business
   product.
3. **Data volume:** Tens of thousands of SMB customers, each with daily
   transaction volumes in the tens-to-hundreds — a "medium data" problem,
   not big-data scale, at least initially. Architecture should not
   over-engineer for petabyte scale on day one, but shouldn't block it either.
4. **Latency needs:** Coaching insights are **not real-time critical**.
   Daily or weekly batch forecasts are acceptable; there's no requirement for
   sub-second inference.
5. **Users:** Small business owners, largely non-technical, using a mobile
   or web app. They want plain-language insights, not raw charts/statistics.
6. **Team:** A cross-functional team exists with data scientists, software/ML
   engineers, and business/financial advisors who need to collaborate
   iteratively (per the brief).
7. **Compliance:** Financial data implies PII/PCI-adjacent handling
   requirements — encryption at rest/in transit, access controls, PII
   tokenization, and an explicit guardrail layer on generated output are
   assumed necessary even though not explicitly stated.
8. **Existing product:** This is a *feature* added to an existing SMB
   product (not a greenfield company), so we assume there's already a
   customer-facing app and some transactional data pipeline to integrate
   with, rather than building bank connectivity from scratch.

---

## 2. Delivery Approach — Ship Fast, Learn, Iterate

Before the architecture: this isn't designed as a single big-bang build.
Given the ambiguity in "what makes a coaching tip good" (nobody knows for
certain until real users react to real tips), the plan is explicitly
**MVP-first and iteration-speed-first**, not a slow, fully-specified
rollout:

- **Week 1–2 — Rules-only walking skeleton.** Ship a deliberately
  "dumb" version first: simple heuristics (e.g., burn-rate/runway rule) +
  template-based copy, wired end-to-end through the real pipeline (ingest →
  storage → serving → app) behind a **feature flag**, to a small internal/
  beta cohort. Goal is validating the *plumbing and UX*, not model quality,
  in days, not months.
- **Week 3–6 — Model + LLM layer added incrementally**, one piece at a
  time, each behind its own flag: first the forecasting models (starting
  with Prophet, since it's fastest to stand up and validate), then pattern
  detection, then the LLM phrasing layer, then guardrails. Each addition
  ships to the beta cohort and is compared against the previous version
  using the same feedback signal (helpful/dismiss/act-on), not held back
  for a "perfect" launch.
- **Week 6+ — Progressive rollout, not a switch flip.** Canary/shadow
  deployment: new models run in shadow mode (scored but not shown to
  users) alongside the live version to compare offline metrics and
  guardrail trigger rates before being promoted via the flag to a larger
  %, then 100%, of traffic. Rollback is a flag flip, not a redeploy.
- **Continuous after launch — weekly ship cadence**, not multi-sprint
  planning cycles: prompt/rules tweaks, new trigger types, and model
  retraining ship independently and frequently because they're decoupled
  by the flag/registry structure, not bundled into infrequent "releases."
  A/B testing on tip phrasing and thresholds runs continuously once there's
  enough traffic, rather than being a separate future workstream.

This is the operating principle behind every choice below: prefer
reversible, incremental, measurable steps over a large upfront build,
because with a subjective, high-ambiguity target like "is this coaching
tip actually good," fast feedback loops are more valuable than upfront
certainty.

---

## 3. High-Level Architecture

<img src="assets/full_arch.svg" alt="Full end-to-end architecture diagram" width="100%" />

*(Mermaid source: [`diagrams/full_arch.mmd`](diagrams/full_arch.mmd))*

### Component Flow Narrative

1. **Ingestion** — Transactions arrive via webhooks (real-time push from
   Plaid/accounting APIs) or scheduled batch pulls (MWAA/Airflow), landing
   as immutable raw events in an S3 raw zone. Streaming ingestion (Kinesis/MSK)
   is included for future real-time needs (e.g., balance alerts) but batch is
   the primary path for forecasting.
2. **Preprocessing** — Before general processing, a **PII/PCI detection and
   tokenization step** (Amazon Comprehend PII detection / Macie scanning)
   identifies and tokenizes sensitive fields (account numbers, names,
   addresses) so raw identifiers don't propagate into downstream feature
   engineering, models, or logs. Glue/EMR jobs then clean, deduplicate,
   normalize currencies, and categorize transactions (e.g., payroll, rent,
   revenue) using a mix of rules and a lightweight classification model.
   Output is written to a curated, partitioned Parquet zone for efficient
   querying.
3. **Feature Engineering** — Derives time-series features per business:
   rolling cash balance, inflow/outflow seasonality, burn rate, revenue
   volatility, days-of-runway, customer concentration risk. Features are
   stored in SageMaker Feature Store for both offline (training) and online
   (low-latency serving) use.
4. **Model Training & Forecasting** — Deliberately **multi-tiered rather
   than a single model**, since SMB cashflow mixes predictable seasonality,
   client-specific payment behavior, and near-deterministic fixed costs —
   one model family can't represent all three well:
   - **Prophet — baseline revenue/inflow seasonality.** Best for recurring,
     seasonal revenue patterns (weekly/monthly cycles, holidays); used as
     the interpretable baseline forecast and a sanity check against more
     complex models.
   - **DeepAR-style sequence model — invoicing / receivables risk.**
     Trained per-client (or per-client-cohort) on historical payment
     latency to forecast *when* a specific outstanding invoice is likely to
     actually be paid, not just aggregate revenue. This is what powers
     "Client X is likely to pay N days late" type triggers, and DeepAR's
     cross-series learning helps with clients/businesses that have limited
     payment history.
   - **Gradient-boosted models (LightGBM)** — shorter-horizon tactical
     forecasts and classification tasks (e.g., late-payment probability as
     a supervised classifier) where tabular features (invoice size, client
     history, day-of-month) outperform pure time-series models.
   - **Deterministic heuristics for fixed costs — no ML.** Recurring, known
     obligations (payroll runs, tax deadlines, rent, loan repayments) are
     **not forecast** — they're hardcoded/rules-driven from the business's
     known schedule (or accounting calendar data), since they're
     near-certain and a wrong probabilistic estimate here would undermine
     trust for no benefit. ML effort is reserved for genuinely uncertain
     line items (revenue, discretionary spend, receivables timing).
   - **Pattern/anomaly detection** (statistical + ML-based) to flag events
     like irregular expense spikes, declining revenue trends, or upcoming
     cash shortfalls.
   Models are versioned in the SageMaker Model Registry with approval gates
   before promotion.
5. **Serving Layer** — Batch Transform jobs run forecasts on a nightly/weekly
   cadence per business. A **Coaching Insight Generator** turns raw
   forecast/pattern output into natural-language, prioritized coaching
   tips in two explicit steps (an LLM is never handed a raw time-series
   array directly — that's neither safe nor reliable):
   1. **Structured trigger extraction** — raw forecasts and pattern-detector
      output are converted into a small set of anonymized, structured
      financial anomaly/opportunity records, e.g.:
      - *Deficit warning:* cash balance drops below the required 30-day
        operating buffer in 18 days.
      - *Concentration risk:* 60% of next month's projected cash relies on
        a single client invoice.
      - *Receivable latency:* Client X flagged with a 92% probability of
        paying 14 days late.
      - *Surplus opportunity:* seasonal spike creates a $45,000 cash
        surplus that will sit idle for 60 days.
   2. **LLM-based phrasing** — these structured, pre-computed records (with
      exact dollar figures and probabilities as variables) are injected
      into a strict system-prompt template sent to a hosted LLM (e.g.
      OpenAI GPT or Anthropic Claude via Bedrock/API) whose only job is to
      phrase the *given* numbers in plain, action-oriented language — not
      to compute or estimate anything itself. Example outputs:
      - *Cash crunch:* "Your cash cushion is shrinking. Forecasts show a
        tight spot around August 5th because Client X typically pays
        late. Action item: send an automated reminder to Client X today,
        or offer a 2% discount for immediate payment."
      - *Excess cash:* "You're on track for a surplus next month. Action
        item: move $20,000 into a treasury account to earn 4.5% interest,
        or pre-pay your September vendor invoice to secure their
        early-bird discount."
6. **Guardrail Check** — Every generated tip passes through a guardrail
   layer before it reaches a user. This checks that: (a) no PII/PCI or raw
   account identifiers leaked into the generated text, (b) the tip is
   *grounded* in the underlying forecast/pattern data (no hallucinated
   numbers if an LLM is used for phrasing), (c) the content passes
   tone/compliance rules (no language that reads as personalized financial
   advice/regulated guidance without appropriate disclaimers), and (d)
   confidence is above a minimum threshold. Tips that fail are suppressed or
   routed to human review rather than shown to the user; guardrail
   pass/fail rates are logged and monitored.
7. **Client Delivery** — Insights surface via the existing app UI (visual
   summary + one or two headline recommendations) and are pushed via
   notification/email digest for engagement.
8. **Monitoring** — CloudWatch tracks pipeline health and latency; SageMaker
   Model Monitor tracks data drift/model quality degradation; guardrail
   trigger rates are tracked as a first-class metric (spikes indicate model
   or prompt regressions); QuickSight dashboards give product and business
   stakeholders visibility into adoption and forecast accuracy; user
   interactions (dismissed/acted-on tips) feed back into the training loop
   to improve relevance.

---

## 4. Technical Choices

| Layer | Choice | Why |
|---|---|---|
| Orchestration | Amazon MWAA (managed Airflow) | Mature, widely known DAG orchestration; easy to test locally; good ecosystem |
| Streaming (optional/future) | Kinesis / MSK | AWS-native, scales independently of batch path |
| Storage | S3 (raw + curated), Parquet, Glue Data Catalog | Cheap, durable, decouples storage from compute, standard lakehouse pattern |
| Processing | AWS Glue (serverless Spark) / EMR for heavier jobs | No infra to manage for prototyping; EMR available if volume grows |
| Feature Store | SageMaker Feature Store | Avoids online/offline feature skew; reusable across models |
| Training | SageMaker Training Jobs + built-in/custom containers — **Prophet** (seasonality baseline), **DeepAR** (per-client receivables/payment-latency forecasting), **LightGBM** (tactical/classification tasks); **fixed costs handled by deterministic rules, not ML** | Right tool per sub-problem instead of one model forced to cover seasonality, client-specific behavior, and near-certain fixed costs; managed infra, easy to swap algorithms without infra rewrites |
| Coaching text generation | Hosted LLM (OpenAI GPT / Anthropic Claude, via Bedrock or direct API) fed *only* structured, pre-computed trigger records with exact figures as prompt variables — never raw time-series | LLMs are good at phrasing, not at computing financial metrics; keeping computation upstream and deterministic removes the main hallucination risk at the source |
| Model Registry / CI-CD | SageMaker Model Registry + CodePipeline | Governs promotion, rollback, reproducibility |
| Serving | SageMaker Batch Transform (primary) / Real-time endpoint (if needed later) | Matches actual latency needs (batch), cheaper than always-on endpoints |
| Guardrails | PII/PCI detection (Comprehend/Macie) at ingestion; rules + validation layer (grounding checks, compliance/tone rules, confidence thresholds) before delivery; optional Bedrock Guardrails if LLM-augmented phrasing is used | Financial data + non-technical users demand strict controls on what leaves the system — prevents PII leakage and unfounded/ungrounded financial claims from reaching users |
| Prompt/eval management | Prompt templates version-controlled like code (git), with an **offline eval set** (curated + synthetic financial scenarios) scored automatically on every prompt/model change via an LLM-as-judge + rule-based checks | Prompt changes are a form of code change and need the same regression safety net as any other change — avoids "we changed the prompt and nobody noticed the tone shifted" |
| Retrieval-augmented cold start | Lightweight RAG layer over a vector store (e.g., OpenSearch Serverless / pgvector) of anonymized cohort playbooks and past successful tips, retrieved by embedding similarity for businesses with thin transaction history | Gives new/cold-start businesses grounded, relevant coaching by borrowing patterns from similar businesses instead of waiting for enough of their own data to train on |
| Prompt-injection / adversarial input defense | Input sanitization on any free-text fields reaching the prompt (e.g., transaction memos/descriptions) + an isolated "untrusted data" prompt section, tested against an adversarial eval suite | Transaction memo text is user-controlled and could contain injected instructions — treated as untrusted input to the LLM by design, not an afterthought |
| Model/cost-latency tradeoff management | Small/cheap model (or distilled/fine-tuned open-weight model) as default for routine phrasing; escalate to a larger hosted model only for lower-confidence or higher-stakes cases | Running every tip through the most expensive model by default doesn't scale economically; routing by complexity/risk is a standard LLM-serving cost control |
| API / App integration | API Gateway + Lambda | Serverless, low ops overhead, scales with usage, cheap at low volume |
| Monitoring | CloudWatch, SageMaker Model Monitor, QuickSight, LLM-specific eval dashboards (prompt regression, hallucination/guardrail-trigger rate, latency/cost per tip) | Native integration, no separate observability stack needed initially; LLM behavior needs its own metrics beyond standard ML monitoring |
| IaC | Terraform / AWS CDK | Reproducible environments, code-reviewable infra changes |
| Feature flags / experimentation | LaunchDarkly-style flags (or AWS AppConfig) gating every new model/prompt/rule change; built-in A/B assignment | Decouples deploy from release — enables the fast, incremental rollout described in Section 2 without redeploying infra for every change |

**Rapid prototyping:** Serverless-first choices (Glue, Lambda, Batch
Transform) mean data scientists can experiment in notebooks (SageMaker
Studio) and ship an early version without provisioning long-lived clusters.

**Future scalability:** Every component (Glue→EMR, Batch Transform→real-time
endpoint, MWAA DAGs) has a documented scale-up path without a rearchitecture —
we scale by swapping compute backends behind the same interfaces, not by
redesigning the pipeline.

**Maintainability:** IaC + Model Registry + CI/CD gives reproducibility and
auditability; feature store avoids duplicated logic between training and
serving; modular pipeline stages (ingest/process/train/serve/monitor) can be
owned and iterated on independently by different team members.

---

## 5. Coaching Feature Specifics

### Data & Model Approach

- **Forecasting:** Use 12+ months of historical transaction data (where
  available; degrade gracefully to shorter windows for newer businesses
  using cohort-based priors from similar businesses — DeepAR's cross-series
  learning is well suited to this cold-start problem). Forecasting is
  intentionally split by sub-problem rather than handled by one model:
  Prophet for recurring seasonal revenue, a DeepAR-style model for
  client-specific invoice payment timing, LightGBM for shorter-horizon
  tactical/classification needs, and **deterministic heuristics (not ML)
  for known fixed costs** like payroll, tax deadlines, and rent, since
  those are near-certain and best handled as hardcoded rules rather than
  probabilistic output.
- **Pattern identification:** Combine statistical baselines (rolling
  averages, seasonality decomposition, z-score anomaly detection) with
  supervised classifiers trained on labeled patterns (e.g., "seasonal dip",
  "recurring late payment risk", "expense creep") validated with business
  advisors' domain expertise.
- **Triggering recommendations:** A rules layer sits on top of the raw
  forecast/pattern outputs, mapping detected conditions (e.g., "runway < 30
  days at current burn rate") to a prioritized, deduplicated set of coaching
  tips, ranked by financial urgency and confidence score.

### Guardrails — Why They're Non-Negotiable Here

This feature sits at the intersection of two high-risk data categories:
financial transaction data (sensitive, potentially regulated) and
non-technical end users who will trust plain-language output at face
value. That combination means guardrails aren't optional hardening —
they're part of the core design:

- **PII/PCI protection:** Detect and tokenize sensitive fields (account
  numbers, names, addresses, card numbers) as early as ingestion/
  preprocessing, so raw identifiers never reach feature engineering,
  model training, logs, or the LLM templating step. Redaction is verified
  again just before any content is generated for output.
- **No hallucinated numbers, by construction:** Exact calculated dollar
  figures, dates, and probabilities are computed upstream and injected into
  the LLM prompt as variables (per the structured-trigger step above). The
  LLM's role is restricted to phrasing, never to inventing or
  approximating a financial metric itself. The grounding check then
  verifies every number that appears in the generated text matches one of
  the injected values — any mismatch (or any number *not* present in the
  input variables) causes the tip to be rejected rather than shown. A tip
  that can't be traced back to a specific forecast/rule trigger is
  suppressed.
- **Never give definitive advice:** System prompts and post-generation
  checks enforce hedged, non-prescriptive language ("our models suggest",
  "you may want to consider") and reject/rewrite output that uses
  directive phrasing ("you must", "you should definitely") which could read
  as personalized financial advice.
- **Present probabilities as ranges, not false precision:** Forecasts are
  shown/considered with best-case, expected, and worst-case bands rather
  than a single point estimate, both in the supporting visual and in the
  underlying data passed to the LLM — this avoids implying certainty the
  model doesn't have and gives users a realistic sense of uncertainty.
- **Compliance/tone check:** Coaching tips are reviewed against a rules set
  co-developed with business/compliance advisors to avoid language that
  reads as personalized regulated financial advice, and to ensure required
  disclaimers are present where applicable (ties into the open question on
  regulatory review below).
- **Confidence thresholding:** Low-confidence forecasts/patterns don't
  generate a tip at all — better to show nothing than an unreliable
  recommendation to a non-technical user who may act on it directly.
- **Fail-safe routing:** Anything that fails a guardrail check is
  suppressed or routed to human/business-advisor review rather than shown
  to the user, and logged for monitoring (guardrail trigger rate is a
  tracked metric, not just a pass/fail gate).

### AI Engineering Practices — Treating the LLM Layer as a Product, Not a Prompt

Because an LLM sits directly in the coaching-tip generation path, it's
treated with the same engineering rigor as any other production model —
arguably more, since its failure modes (hallucination, tone drift,
injection) are less familiar than a classic ML model's:

- **Offline evals before every change ships.** A curated + synthetic set
  of financial scenarios (deficit, surplus, cold-start, ambiguous/edge
  cases) is scored automatically whenever the prompt, model, or trigger
  logic changes — combining an LLM-as-judge (tone, helpfulness, hedging)
  with deterministic checks (numeric grounding, banned phrases). This runs
  in CI, the same way unit tests gate a code change; a prompt tweak that
  regresses tone or grounding fails the build before merge.
- **Retrieval-augmented cold start.** For businesses with too little
  history for the forecasting models to be confident, a small RAG layer
  retrieves anonymized "playbooks" from similar businesses (embedding
  similarity search over a vector store) to ground tips in analogous
  real-world patterns rather than a generic fallback message.
- **Treat all free-text inputs as untrusted.** Transaction memo/description
  fields are user-controlled text that flows toward the LLM — they're
  sanitized and isolated in the prompt structure specifically to prevent
  prompt-injection (e.g., a transaction description crafted to make the
  model ignore its system prompt), and this is tested with an adversarial
  eval suite, not assumed away.
- **Cost/latency-aware model routing.** Not every tip needs the largest,
  most expensive model — routine phrasing runs on a smaller/cheaper model
  (or a fine-tuned/distilled option), escalating to a stronger model only
  when confidence is low or stakes are high (e.g., large deficit
  warnings). This is a standard LLM-serving pattern to keep unit economics
  sane as usage scales, not something bolted on after a cost review.
- **LLM-specific observability**, distinct from standard model monitoring:
  prompt version in use, hallucination/guardrail-trigger rate, average
  tokens/cost/latency per tip, and eval-suite pass rate over time —
  tracked so prompt or model-provider changes are visible immediately,
  not discovered from user complaints.

### User Impact — Delivering Insights Accessibly

- Lead with **plain-language, action-oriented statements** ("Your cash
  reserves may run low in 3 weeks if current spending continues — consider
  delaying the equipment purchase") rather than charts or raw numbers.
- Provide a **simple visual** (e.g., a traffic-light cash health indicator
  and a basic forecast line) as secondary, supporting context — not the
  primary vehicle.
- Tips are **prioritized and limited** (1–3 headline actions) to avoid
  overwhelming non-technical users.
- Allow **drill-down** for more technical/curious users (e.g., "why am I
  seeing this?") without forcing complexity on everyone.
- Track **user feedback** (helpful / not helpful, dismiss, act-on) to
  continuously refine relevance and trust.

---

## 6. Process & Collaboration

### Documentation & Communication Strategy

- **Living design doc** (this document) in a shared repo, version
  controlled, updated as decisions evolve — single source of truth for
  technical implementation.
- **One-page executive summary** (condensed version of this doc) for
  non-technical stakeholders — visual architecture diagram + 3–5 key
  decisions, no jargon.
- **Decision log / ADRs** (Architecture Decision Records) for significant
  technical choices, so future team members understand *why*, not just
  *what*.
- **Weekly demo cadence** (not monthly/quarterly) showing working
  increments — even rough, partial ones — to both technical and business
  stakeholders. Given the phased rollout in Section 2, there's almost
  always something new and real to show; grounding discussion in shipped
  behavior rather than slide decks keeps feedback loops tight.
- **Shared glossary** translating ML terms (drift, forecast horizon,
  confidence interval) into business language, to keep cross-functional
  conversations productive.

### Collaboration Between Roles

| Role | Contribution | Touchpoint |
|---|---|---|
| Data Scientists | Model design, feature engineering, forecast accuracy, pattern detection logic | Own the modeling notebooks, propose features validated with advisors, review model metrics in registry |
| Software/ML Engineers | Pipeline productionization, serving infra, monitoring, CI/CD | Own the platform code, translate DS prototypes into production pipelines, enforce testing/observability standards |
| Business Advisors | Domain validation of "what makes a good coaching tip", labeling patterns, reviewing tone/usefulness of insights | Review sample insights before release, participate in labeling sessions, provide qualitative feedback from real customer conversations |

**Iterative loop:** Business advisors flag what "good coaching" looks like →
Data scientists translate into model features/labels → Engineers ship a
testable version → Advisors + real users evaluate output → feedback flows
back into model retraining and rules-tuning. This loop runs continuously
rather than on a fixed sprint boundary: flag-gated changes (new prompt
version, new trigger rule, retrained model) ship as soon as they pass
evals and guardrail checks in shadow mode, with weekly checkpoints to
review aggregated feedback and decide what to promote, roll back, or
iterate on next — avoiding both "ship nothing until it's perfect" and
"ship without measuring."

---

## 7. Open Questions / Risks (for follow-up discussion)

- What specific PII/PCI fields must be tokenized/redacted, and does the
  existing bank/accounting integration already handle some of this
  upstream (avoiding duplicate work)?
- Who owns the guardrail rules set (engineering vs. compliance vs. business
  advisors), and what's the review/update cadence as new tip types are
  added?
- What SLA is expected for forecast freshness (nightly vs weekly)?
- How is "actionability" of a coaching tip measured/labeled for training data?
- What's the plan for businesses with very limited transaction history
  (cold start)?
- Regulatory considerations (e.g., is this "financial advice" and does it
  need compliance review)?
