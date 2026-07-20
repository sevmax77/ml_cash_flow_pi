# Speaker Notes — 30-Minute Presentation

Target allocation: ~4 min intro, ~3 min delivery approach, ~8 min
architecture/decisions, ~3 min AI engineering practices, ~5 min coaching/
UX, ~4 min collaboration/process, ~3 min Q&A/open questions.

---

## 1. Opening (≈5 min) — Slide 1

Talking points:
- Frame the business problem first, not the tech: SMB owners struggle to
  see cashflow trouble coming; we want to give them an early warning +
  concrete next step, not just data.
- State assumptions explicitly up front — this shows rigor and invites
  correction early rather than after the design is "done": AWS platform,
  batch cadence, non-technical audience, existing product integration.
- One-liner to anchor the whole talk: *"This is a batch forecasting +
  rules-based coaching system, not a real-time black box — explainability
  and simplicity are first-class design goals, not afterthoughts."*

Anticipate: "Why not real-time?" → Answer: coaching happens on a
daily/weekly rhythm; real-time adds cost/complexity without user benefit
right now, but the design allows upgrading later (mention Batch
Transform → real-time endpoint path).

---

## 2. Delivery Approach (≈3 min) — Slide 2

This slide exists specifically to make the *pace* of execution explicit,
not just the end-state architecture:
- Lead with: "We don't build this as one big launch. Week 1–2 ships a
  deliberately dumb, rules-only version end-to-end, behind a feature flag,
  to a small beta group — the goal is proving the plumbing and UX work,
  in days, before any model is involved."
- Then: forecasting, pattern detection, the LLM layer, and guardrails are
  added **one at a time**, each run in shadow mode and compared against
  the current live version before being promoted — nothing goes from zero
  to 100% of users in one step.
- After launch: prompt tweaks, new rules, retrained models ship on a
  **weekly** cadence, gated by automated evals rather than waiting for a
  scheduled release train. Rollback is a flag flip, not a redeploy/hotfix.
- Close with the rationale, since it preempts "why so incremental": *"With
  something as subjective as 'is this coaching tip good,' we get more
  value from fast, measured, reversible steps than from a large upfront
  build we can't validate until the end."*

Anticipate: "Isn't flag-gating everything overhead for a small team?" →
The overhead is in the platform (flags + shadow mode + evals), set up once;
after that it's *less* overhead per change than coordinating manual
release reviews, and it's what makes weekly shipping safe rather than
reckless.

---

## 3. Architecture Walkthrough (≈8 min) — Slide 3

Walk the diagram **left to right, following the data**:
1. Ingestion — webhooks + scheduled pulls from bank/accounting APIs. Mention
   this reuses/extends whatever connectivity already exists in the product.
2. Storage — S3 raw → curated split. Emphasize *why*: raw is immutable
   audit trail; curated is what everything downstream trusts.
3. Feature engineering — this is where "cashflow forecasting" actually
   becomes tractable: rolling balances, burn rate, seasonality. Call out
   Feature Store specifically — this is the mechanism that prevents the
   classic "worked in the notebook, broke in production" bug (train/serve
   skew).
4. Modeling — deliberately **multi-tiered, not one model**: Prophet for
   seasonal revenue, a DeepAR-style model for per-client invoice payment
   latency (answers "when will this specific client actually pay"),
   LightGBM for shorter-horizon tactical/classification work, and
   **deterministic heuristics — no ML — for fixed costs** like payroll,
   tax deadlines, and rent, since those are near-certain and a
   probabilistic estimate there would just add noise. Pattern/anomaly
   detection runs in parallel, answering "what's unusual right now"
   alongside "what will happen next". Coaching needs all of these.
5. Serving — raw forecast/pattern output is first converted into a small
   set of **structured, anonymized trigger records** with exact figures
   (deficit warning, concentration risk, receivable latency, surplus
   opportunity). Only then does a **Coaching Insight Generator** — a
   hosted LLM (GPT/Claude) driven by a strict system prompt — turn those
   structured variables into plain language. The LLM never sees a raw
   time-series and is never allowed to invent a number; it's a phrasing
   layer on top of deterministic computation. This is arguably the most
   product-critical component, not the forecasting model itself.
6. Guardrail check — before any tip is shown, it's validated for PII/PCI
   leakage, grounding against the actual forecast/pattern data, compliance/
   tone rules, and a minimum confidence threshold. Anything that fails is
   suppressed or routed to human review, not shown as-is. This is the
   safety gate that makes it responsible to put ML output directly in front
   of non-technical users handling sensitive financial data.
7. Delivery — app + notifications. Insights need to reach users where they
   already are, not require them to seek out a dashboard.
8. Monitoring & feedback — close the loop. User actions (dismiss/act-on)
   become training signal, not just usage metrics; guardrail trigger rate
   is tracked as a leading indicator of model/prompt regressions.

Then hit the **Key Decisions slide**: for each row, state the decision, the
alternative considered, and why we didn't pick the alternative (e.g., "we
considered an always-on SageMaker endpoint, but batch transform is
cheaper and matches our latency needs — we can upgrade later without
rearchitecting").

Anticipate: "What if data volume grows 100x?" → Point to the scale-up paths
(Glue→EMR, Batch→real-time) — designed in from day one, not a rewrite.

Anticipate (technical audience): "Why DeepAR over a single global model?" →
Cross-series learning handles cold start for new businesses with little
history — important given SMB churn/onboarding patterns. Also clarify:
DeepAR here is scoped specifically to per-client payment-latency
forecasting, not the whole cashflow problem — Prophet and LightGBM cover
the other sub-problems, and fixed costs are deliberately kept out of ML
entirely (heuristics).

Anticipate: "Why not let the LLM read the forecast data directly?" →
Raw time-series in a prompt is both unsafe (harder to guarantee no
PII/derived-identifier leakage) and unreliable (LLMs can misread or
hallucinate trends). Extracting structured trigger records first, and
injecting exact numbers as variables, means the LLM's only job is
phrasing — it can't introduce a number that didn't come from the model.

---

## 4. AI Engineering Practices (≈3 min) — Slide 4

This section exists to go beyond "we call an LLM API" and show the actual
LLMOps maturity behind it:
- **Evals in CI, not vibes-based prompt tweaking.** Every prompt or model
  change runs against a scenario set (deficit, surplus, cold-start, edge
  cases) scored by an LLM-as-judge plus deterministic checks, before merge.
  Frame it as: "we treat prompt changes as code changes that need tests."
- **RAG for cold start**, not just "wait for more data": new businesses
  get grounded suggestions retrieved from anonymized similar-business
  playbooks via embedding similarity search.
- **Prompt-injection defense** is designed in, not assumed away — any
  user-controlled free text (transaction memos) reaching the prompt is
  isolated/sanitized and tested with an adversarial suite.
- **Cost/latency-aware routing** — cheap model by default, escalate to a
  stronger model only for low-confidence or high-stakes cases; this is a
  deliberate unit-economics decision, not an afterthought once bills show
  up.
- **LLM-specific observability** — prompt version, guardrail/hallucination
  trigger rate, cost/latency per tip, eval pass rate — tracked continuously.

Anticipate: "Isn't this over-engineering for a v1?" → The eval harness and
flag infrastructure are exactly what makes the fast, incremental rollout
in Section 2 safe; without them, "ship weekly" becomes "ship risky."

---

## 5. Coaching UX (≈5 min) — Slide 5

- Make the point concrete with an example: *"Your cash cushion is
  shrinking. Forecasts show a tight spot around August 5th because Client
  X typically pays late. Action item: send an automated reminder to Client
  X today, or offer a 2% discount for immediate payment."* Note the
  hedged phrasing ("forecasts show", not "you will run out of cash") and
  that the dollar/date figures came from injected variables, not the LLM.
- Same pattern applies to positive signals, not just warnings: *"You're on
  track for a $45,000 surplus next month. Action item: move $20,000 into a
  treasury account to earn 4.5% interest, or pre-pay a vendor invoice for
  an early-bird discount."* Coaching isn't only about risk avoidance.
- Emphasize prioritization (1–3 tips max) as a deliberate trust/adoption
  decision — too many alerts trains users to ignore all of them.
- Mention drill-down as an escape hatch for more sophisticated users
  (e.g., showing best/expected/worst-case forecast ranges instead of a
  single line), without complicating the default experience.

Anticipate: "How do you know a tip is actually good advice?" → This is where
business advisors come in (bridge to next section) — model output alone
isn't sufficient, domain review matters.

Anticipate: "What about PII or sensitive data leaking into a tip?" → Point
back to the guardrail layer: PII/PCI is tokenized as early as ingestion, and
every generated tip is checked again before delivery for leakage, grounding,
and tone/compliance — failures are suppressed or human-reviewed, never
shown unchecked.

---

## 6. Process & Collaboration (≈4 min) — Slide 6

- Position documentation as tiered: full design doc (engineers), condensed
  summary (stakeholders/execs), ADRs (historical "why" record).
- Describe the iterative loop as **continuous, weekly, not sprint-boxed** —
  this is the answer to "how do we keep the model aligned with what's
  actually useful," which is the hardest part of this kind of feature.
  Explicitly contrast with a slower quarterly/bi-weekly cadence: "feedback
  that sits for two weeks before being acted on is feedback that's
  partially wasted — we want the loop as tight as the eval/flag
  infrastructure allows."
- Call out that business advisors are treated as a first-class contributor
  to model quality (via labeling/review), not just a downstream consumer of
  output.

---

## 7. Open Questions / Q&A (≈3 min) — Slide 7

Present these as genuine next steps, not weaknesses:
- Forecast freshness SLA — invite input from product/stakeholders.
- Definition of "actionable" for training labels — needs business advisor
  input to operationalize.
- Cold-start handling — flag as a known hard problem, mention DeepAR
  cross-series learning as a partial mitigation but not a full solution.
- Compliance review — flag proactively; better to raise it than have it
  raised for you.

Close by restating the core thesis: a system shipped **incrementally and
fast** (feature-flagged, shadow-tested, weekly iterations, not a single
big launch), built with real **LLMOps rigor** (evals in CI, RAG for cold
start, injection defense, cost-aware routing) around a tight feedback loop
between data science, engineering, and business domain expertise —
explainable and safe by construction, not slow by default.
