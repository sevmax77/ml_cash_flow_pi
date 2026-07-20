# ADR-014: Use Structured Trigger Extraction Before LLM Phrasing

**Status:** Accepted
**Date:** 2025-06-11
**Deciders:** ML Engineering, Data Science Lead, Business Advisory Lead

## Context

The Coaching Insight Generator needs to turn raw forecast and pattern
output into plain-language tips. An early prototype fed the LLM a
compact summary of recent time-series values directly, letting it both
interpret trends and phrase the tip in one call.

## Decision

Split the process into two explicit stages:
1. A deterministic **structured trigger extraction** step that computes
   exact figures (dates, dollar amounts, probabilities) from model
   output and packages them as structured records.
2. An **LLM phrasing** step that receives only those structured records
   as prompt variables, with no access to raw time-series data, and is
   responsible only for natural-language phrasing.

## Alternatives Considered

- **A — LLM reads raw time-series directly.** Rejected: in prototype
  testing, the model occasionally misread trend direction or invented
  plausible-but-wrong numbers (e.g., rounding $6,120 to "about $10,000").
  Also increases PII-leakage surface since more raw data reaches the prompt.
- **B — Pure rules-based templating, no LLM.** Rejected as the sole
  approach: output felt robotic and didn't adapt phrasing to combine
  multiple related triggers naturally; business advisors rated template-only
  copy lower on "sounds like a helpful person" in early user testing.
- **C (chosen) — Hybrid: deterministic computation + LLM phrasing only.**
  Combines reliability of deterministic figures with natural-sounding
  language, and keeps the LLM's blast radius limited to wording.

## Consequences

- Adds one extra pipeline stage (trigger extraction) and a stricter
  contract between forecasting/pattern models and the generator.
- Guardrail grounding checks become straightforward: every number in the
  output must trace back to an input variable — a simple diff, not a
  fuzzy check.
- Slightly higher engineering effort upfront; considered worth it given
  the compliance/trust stakes of financial coaching content.

## Follow-ups
- Revisit if/when a future use case needs the LLM to reason over
  time-series shape directly (e.g., freeform Q&A about "why is my cash
  low this month" — would need a separate, more constrained design).
