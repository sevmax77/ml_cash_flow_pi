# Full Speaker Script — 30-Minute Presentation
*(Read-aloud script, aligned to `SLIDES.md`. Time cues are cumulative.
Total ≈28–29 minutes speaking, leaving 1–2 minutes buffer.)*

---

## SLIDE 1 — Title / Opening (0:00–4:00)

Good [morning/afternoon], everyone. Thanks for taking the time to go
through this with me.

Today I'm going to walk you through the design of a coaching feature that
uses machine learning to help small business owners understand and manage
their cashflow. The core idea is simple: analyze a business's historical
transactions, forecast where their cash position is heading, and turn that
forecast into a plain-language, actionable tip — not a chart, not a
dashboard full of numbers, but something closer to "here's what's coming,
and here's what you could do about it."

Before I get into the architecture, I want to frame the problem the way I
approached it. Small business owners are usually not financially
sophisticated, and they're definitely not looking at a cashflow forecast
chart every morning. What they actually struggle with is *seeing trouble
coming* — a client who always pays late, a seasonal dip they forgot about,
a expense that quietly crept up over three months. If we can give them an
early warning and a concrete next step, we've done our job. If we give
them a dashboard, we haven't.

I also want to be upfront about the assumptions I made, since the brief
left several things open, and stating them explicitly is, in my view,
better than quietly guessing. I'm assuming AWS as the target cloud
platform. I'm assuming that daily or weekly batch forecasting is genuinely
sufficient — there's no real business reason this needs to be real-time.
I'm assuming the users are largely non-technical small business owners
using a mobile or web app. And I'm assuming this is a feature being added
to an *existing* product — so there's already a customer-facing app and
some data pipeline in place, rather than building bank connectivity from
zero.

If any of those assumptions are wrong, I'd genuinely like to know now
rather than after the design is "done" — that's the whole point of
surfacing them up front.

So here's the one-line thesis for the whole talk, and I'll come back to
it at the end: **this is a system that ships fast and incrementally, is
explainable by construction, and treats the LLM layer with the same
engineering rigor as any other production model — not a slow, big-bang
build, and not a black box.**

*[If asked: "Why not real-time?" → Coaching happens on a daily or weekly
rhythm anyway — a business owner doesn't need a sub-second forecast, they
need an accurate one. Real-time adds cost and complexity without adding
user value right now. The design does allow upgrading to a real-time
endpoint later without a rearchitecture — I'll show that path later.]*

Let's start with how we'd actually build and ship this, because I think
the *pace* of delivery matters just as much as the end-state architecture.

---

## SLIDE 2 — Delivery Approach: Ship Fast, Learn, Iterate (4:00–7:00)

I want to be really clear about this up front: we do not build this as one
big launch. Given how subjective "is this coaching tip actually good?" is
— nobody knows for certain until real users see real tips — a large
upfront build that we can't validate until the very end is the wrong
approach. Fast, reversible, measured steps are the right approach.

So here's how it actually rolls out.

Weeks one and two: we ship a deliberately "dumb" version first. Simple
heuristics — think a basic burn-rate or runway rule — plus template-based
copy, wired end-to-end through the *real* pipeline: ingestion, storage,
serving, all the way to the app. This goes out behind a feature flag to a
small internal or beta group. The goal here is not model quality — it's
proving the plumbing and the UX actually work, in days, not months.

Weeks three through six: we add the real machine learning layer — but one
piece at a time, each behind its own flag. First the forecasting models,
starting with Prophet because it's the fastest to stand up and validate.
Then pattern and anomaly detection. Then the LLM phrasing layer. Then the
guardrails on top of that. Every addition runs in *shadow mode* first —
scored, but not shown to users — and gets compared against whatever's
currently live before it's promoted. Nothing goes from zero to a hundred
percent of users in one step.

After launch, this doesn't slow down into a quarterly release cycle.
Prompt tweaks, new coaching rules, retrained models — these ship on a
*weekly* cadence, gated by automated evaluation checks rather than manual
sign-off meetings. And because everything is behind a flag, rollback is a
flag flip, not a redeploy or a hotfix.

The reason I'm spending slide time on this, rather than jumping straight
to architecture: the infrastructure I'm about to show you — feature
flags, shadow testing, automated evals — isn't nice-to-have polish. It's
*exactly* what makes weekly shipping safe instead of reckless. Without it,
"ship fast" just becomes "ship risky."

*[If asked: "Isn't flag-gating everything overhead for a small team?" →
The overhead is in building the platform once — flags, shadow mode, evals.
After that, it's *less* overhead per change than coordinating manual
release reviews every time, and it's the thing that actually enables
shipping weekly without breaking things.]*

Okay — let's look at the architecture that supports this.

---

## SLIDE 3 — Architecture Walkthrough (7:00–15:00)

I'll walk through this left to right, following the data as it moves
through the system.

**Ingestion.** Transactions arrive either as webhooks — real-time pushes
from Plaid, Xero, QuickBooks — or as scheduled batch pulls through managed
Airflow. This deliberately reuses whatever bank and accounting
connectivity already exists in the product rather than rebuilding it.
Everything lands first in an immutable raw zone in S3.

**Storage.** Notice the split between a raw zone and a curated zone. The
raw zone is our audit trail — it's never touched, so if anything
downstream goes wrong, we can always replay from source. The curated
zone, in partitioned Parquet, is what every downstream system actually
trusts and queries.

**Preprocessing — and this is where PII and PCI protection starts.** Before
any general cleaning happens, there's a dedicated detection and
tokenization step — using Comprehend and Macie — that identifies and
tokenizes sensitive fields: account numbers, names, addresses. Raw
identifiers never propagate past this point into feature engineering,
model training, logs, or eventually the LLM prompt. Given we're handling
financial transaction data for small business owners, this isn't optional
hardening bolted on afterward — it's a first-class step in the pipeline.

**Feature engineering.** This is where "cashflow forecasting" becomes
tractable: rolling cash balance, inflow and outflow seasonality, burn
rate, revenue volatility, days of runway, customer concentration risk.
These get stored in a Feature Store, used both offline for training and
online for serving. I want to call this out specifically, because the
Feature Store is the mechanism that prevents the classic "it worked in
the notebook but broke in production" bug — training and serving pulling
slightly different versions of the same feature.

**Modeling — and this is deliberately multi-tiered, not one model trying to
do everything.** SMB cashflow mixes three very different kinds of
uncertainty, and one model family can't represent all of them well:

- **Prophet** handles the baseline — recurring, seasonal revenue patterns,
  weekly and monthly cycles, holidays. It's interpretable, and it doubles
  as a sanity check against the more complex models.
- A **DeepAR-style sequence model** handles invoicing and receivables risk
  — trained per client, or per client cohort, on historical payment
  latency, to answer "when is this *specific* client actually going to
  pay?" That's what powers a trigger like "Client X is 92% likely to pay
  fourteen days late." Its cross-series learning also helps with newer
  businesses that don't have much history of their own yet.
- **LightGBM** covers shorter-horizon, tactical forecasts and
  classification tasks — cases where tabular features like invoice size
  or day-of-month outperform a pure time-series approach.
- And — this is a deliberate choice — **fixed costs are not forecast with
  ML at all.** Payroll runs, tax deadlines, rent, loan repayments: these
  are near-certain, known obligations, so we hardcode them as
  deterministic rules from the business's known schedule. A wrong
  probabilistic estimate here would only undermine trust, for zero
  benefit. We reserve the ML effort for the things that are genuinely
  uncertain.

Running in parallel to all of this is pattern and anomaly detection —
statistical baselines plus supervised classifiers — flagging things like
irregular expense spikes or a declining revenue trend. Forecasting answers
"what will happen"; pattern detection answers "what's unusual right now."
Coaching needs both.

**Serving — and this is probably the most product-critical part of the
whole system.** Raw forecast and pattern output doesn't go anywhere near
an LLM directly. It first gets converted into a small set of structured,
anonymized trigger records, with exact numbers already computed — things
like: "cash balance drops below the required thirty-day operating buffer
in eighteen days," or "sixty percent of next month's projected cash relies
on a single client invoice." *Only then* does a Coaching Insight Generator
— a hosted LLM, driven by a strict system prompt — turn those structured
variables into plain language. The LLM's job is phrasing, and phrasing
only. It never sees a raw time-series, and it's never in a position to
invent a number.

**Guardrail check.** Every generated tip passes through a validation layer
before a user ever sees it. This checks that no PII or account identifiers
leaked into the text, that every number in the output can be traced back
to one of the injected values — no hallucinated figures — that the
language passes tone and compliance rules, and that confidence is above a
minimum threshold. Anything that fails is suppressed or routed to human
review. Given we're handing financial guidance to non-technical users, this
gate isn't optional — it's what makes it responsible to put model output
directly in front of them.

**Delivery** is through the existing app and push notifications — insights
need to reach people where they already are, not require them to go find
a dashboard.

**And monitoring closes the loop.** User actions — dismissed, acted on —
become training signal, not just a usage metric. Guardrail trigger rate is
tracked as a leading indicator: if it spikes, that tells us something
regressed in a model or a prompt before a user ever complains about it.

Now, on the decisions themselves — a few of these were deliberate
trade-offs, not defaults:

We went serverless-first — Glue, Lambda, Batch Transform — specifically so
data scientists can prototype in notebooks and ship an early version
without provisioning long-lived infrastructure. We chose batch over
real-time because it matches the actual latency need — we considered an
always-on SageMaker endpoint, but Batch Transform is cheaper and we can
upgrade to real-time later without a rearchitecture. The Feature Store
avoids training-serving skew. And a Model Registry with CI/CD gives us
reproducibility and safe rollback on every model we ship.

*[If asked: "What if data volume grows 100x?" → Every component has a
documented scale-up path without a rewrite: Glue can move to EMR, Batch
Transform can move to a real-time endpoint. We designed that in from day
one.]*

*[If asked, technical audience: "Why DeepAR over one global model?" →
Cross-series learning handles cold start for newer businesses with little
history of their own — important given typical SMB churn and onboarding
patterns. And to be precise: DeepAR here is scoped specifically to
per-client payment-latency forecasting, not the whole cashflow problem.
Prophet and LightGBM cover the other pieces, and fixed costs are
deliberately kept out of ML entirely.]*

*[If asked: "Why not let the LLM read the forecast data directly?" → Raw
time-series in a prompt is both unsafe — harder to guarantee no
identifier leakage — and unreliable, because LLMs can misread or
hallucinate trends. Extracting structured trigger records first, and
injecting exact numbers as variables, means the LLM's only job is
phrasing. It literally cannot introduce a number that didn't come from
the model.]*

---

## SLIDE 4 — AI Engineering Practices (15:00–18:00)

I want to spend a few minutes going one level deeper than "we call an LLM
API," because that's really where a lot of the actual engineering
judgment lives.

**First, evaluations run in CI — this isn't vibes-based prompt tweaking.**
Every time a prompt or model changes, it runs against a curated and
synthetic set of financial scenarios — deficit warnings, surplus
opportunities, cold-start cases, ambiguous edge cases — and gets scored
automatically, combining an LLM acting as a judge for tone and
helpfulness with deterministic checks for numeric grounding and banned
phrasing. We treat a prompt change exactly like a code change that needs
tests. If a tweak regresses tone or grounding, it fails before it merges.

**Second, retrieval-augmented generation for cold start.** For businesses
with too little transaction history for the forecasting models to be
confident, we retrieve anonymized "playbooks" from similar businesses —
found through embedding similarity search over a vector store — so a new
business still gets a grounded, relevant tip instead of a generic
fallback message.

**Third, we treat every piece of free text reaching the model as
untrusted.** Transaction memo and description fields are user-controlled
text. They're sanitized and isolated in the prompt structure specifically
to prevent prompt injection — imagine a transaction description crafted
to make the model ignore its instructions — and we test that with an
actual adversarial evaluation suite, rather than assuming it away.

**Fourth, cost and latency-aware model routing.** Not every tip needs the
biggest, most expensive model. Routine phrasing runs on a smaller, cheaper
model, and we escalate to a stronger model only when confidence is low or
the stakes are high — a large deficit warning, for example. This is a
standard pattern in production LLM serving, and it's a deliberate
unit-economics decision made at design time, not something we bolt on
after the first surprising bill.

**Fifth, LLM-specific observability**, distinct from standard model
monitoring: which prompt version is live, the hallucination and guardrail
trigger rate, average tokens, cost, and latency per tip, and the eval
suite pass rate over time. We want to see a regression the moment it
happens, not discover it from user complaints.

*[If asked: "Isn't this over-engineering for a v1?" → The eval harness
and the flag infrastructure are exactly what make the fast, incremental
rollout I described a few minutes ago *safe*. Without them, "ship weekly"
quietly becomes "ship risky." This is the minimum bar, not the maximum.]*

---

## SLIDE 5 — Delivering Insights to Non-Technical Users (18:00–23:00)

Let's make this concrete with an actual example, because it's easy to talk
about "plain-language coaching" in the abstract.

Here's a cash-crunch warning:

*"Your cash cushion is shrinking. Forecasts show a tight spot around
August 5th because Client X typically pays late. Action item: send an
automated reminder to Client X today, or offer a 2% discount for
immediate payment."*

Notice two things about that sentence. First, the language is hedged —
"forecasts show," not "you will run out of cash" or "you must do this."
That's deliberate; I'll come back to why in a second. Second, every
number and date in that sentence — August 5th, the 2% discount — came
from injected variables computed upstream, not from the language model
itself.

And this pattern isn't only about warning people — it applies to good
news too:

*"You're on track for a $45,000 surplus next month. Action item: move
$20,000 into a treasury account to earn 4.5% interest, or pre-pay a
vendor invoice for an early-bird discount."*

Coaching, done well, isn't just risk avoidance — it's also helping someone
capture an opportunity they'd otherwise miss.

A few more principles behind how this gets delivered:

We limit this to one to three prioritized tips at a time, never a wall of
alerts. That's a deliberate trust and adoption decision — the moment you
show someone ten alerts, they start ignoring all ten. For anyone who wants
more — the more curious or technically comfortable users — we offer a
drill-down: instead of one line, they can see best-case, expected, and
worst-case forecast ranges. That way we're not forcing complexity onto
everyone, but we're not hiding it from people who want it either.

And every one of these tips — every single one — passes through the
guardrail check before it's shown. No PII leakage, every number grounded
in an injected variable so nothing is invented, hedged and
non-prescriptive language, and a minimum confidence bar. If a tip fails
any of that, it's suppressed or sent for human review — it is never shown
to a user unchecked.

Finally, we track feedback — helpful, not helpful, dismissed, acted on —
and that feedback becomes training signal, which is how this actually gets
better over time instead of staying static.

*[If asked: "How do you know a tip is actually good advice?" → This is
exactly where business advisors come in, which is a good bridge to the
next section — model output on its own isn't sufficient. Domain review
matters, and it's built into the process, not left as an afterthought.]*

*[If asked: "What about PII or sensitive data leaking into a tip?" →
Back to the guardrail layer — PII and PCI data is tokenized as early as
ingestion, and every generated tip is checked *again*, right before
delivery, for leakage, for grounding, and for tone and compliance.
Failures are suppressed or human-reviewed, never shown unchecked.]*

---

## SLIDE 6 — Communication & Collaboration (23:00–27:00)

Let me talk about how this actually gets built day to day, across roles,
because a design like this only works if data science, engineering, and
business domain expertise are genuinely collaborating — not handing off a
spec over a wall.

On documentation: I think about it in tiers. There's a full design
document that's the technical source of truth, a condensed one-page
summary for stakeholders who don't need every implementation detail, and
architecture decision records — ADRs — that capture *why* a decision was
made, not just what the decision was, so six months from now nobody has to
guess or re-litigate something we already settled.

On cadence — and I want to be specific here — we run *weekly* demos of
real, working output. Not monthly status decks, not a slide about what's
planned. Given the incremental rollout I described earlier, there's almost
always something new and real to show every week, and grounding the
conversation in shipped behavior, rather than a plan, keeps the feedback
loop tight.

And that feedback loop is the core of how this improves: business advisors
define what "useful coaching" actually looks like from their experience
with real customers. Data scientists translate that into model features
and labels. Engineers ship it behind a flag. Advisors and real users
evaluate the output. And that feedback drives the *next* weekly iteration
— continuously, not boxed into fixed sprint boundaries.

I want to be direct about why continuous matters here versus, say, a
two-week sprint cadence: feedback that sits for two weeks before anyone
acts on it is feedback that's partially wasted. We want the loop as tight
as our eval and flag infrastructure allows — and because we built that
infrastructure, it *can* be tight.

One more thing I'd call out: business advisors are treated as first-class
contributors to model quality — through labeling sessions and tone
review — not as a downstream group who just receives output and reacts to
it. That distinction matters a lot for whether the coaching actually stays
useful over time.

---

## SLIDE 7 — Open Questions & Close (27:00–30:00)

I want to close with a few open questions — and I'm presenting these as
genuine next steps I'd want input on, not as gaps in the design.

What's the actual required forecast freshness — is nightly enough, or do
we need weekly at minimum, or is there a business case for tighter? How do
we define and label "actionable" for training data — that's something I'd
want business advisors' input to operationalize properly, not something
engineering should decide alone. Cold start is a known hard problem — the
DeepAR cross-series learning and the retrieval-based playbooks help, but
I wouldn't call it fully solved, and I want to be honest about that. And
finally, regulatory considerations — does any of this start to look like
regulated financial advice, and does it need a compliance review? I'd
rather raise that myself now than have it raised for me later.

So, to close: the thesis I opened with. This is a system that's shipped
incrementally and fast — feature-flagged, shadow-tested, iterating weekly,
not launched as one big release. It's built with real engineering rigor
around the LLM layer specifically — evaluations in CI, retrieval for cold
start, injection defense, cost-aware routing — the same seriousness you'd
expect around any other production model. And the whole thing runs on a
tight feedback loop between data science, engineering, and business
domain expertise, so it stays aligned with what's actually useful to a
small business owner, not just what's technically elegant.

Thank you — happy to take questions.
