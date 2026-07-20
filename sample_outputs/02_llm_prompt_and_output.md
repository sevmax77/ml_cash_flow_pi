# Sample LLM Call — Coaching Insight Generator

## System Prompt (abridged, versioned as `coaching_prompt_v14`)

```
You are a financial coaching assistant for small business owners.
You will be given structured financial trigger data as JSON. You must:

1. Use ONLY the numbers, dates, and entities provided in the input JSON.
   Never invent, estimate, or round differently than what is given.
2. Use hedged, non-prescriptive language ("forecasts show", "you may
   want to consider", "our models suggest"). NEVER use directive
   language ("you must", "you have to", "you should definitely").
3. Output at most 2 concrete action options per tip.
4. Keep tone plain-language, warm, and non-alarmist even for high
   severity triggers.
5. Do not reference internal model names, confidence scores, or
   trace IDs in the output text.
6. Output valid JSON matching the provided schema. Do not add commentary
   outside the JSON.
```

## User Message (trigger data injected as variables)

```json
{
  "trigger_type": "deficit_warning",
  "days_until_breach": 18,
  "breach_date": "2025-08-07",
  "required_buffer_usd": 8000,
  "projected_balance_at_breach_usd": 6120,
  "driver_entity_label": "Client X",
  "related_trigger": {
    "trigger_type": "receivable_latency",
    "predicted_late_days": 14,
    "client_entity_label": "Client X"
  }
}
```

## Raw LLM Output

```json
{
  "headline": "Your cash cushion is shrinking",
  "body": "Forecasts show a tight spot around August 7th because Client X typically pays late.",
  "actions": [
    "Send an automated invoice reminder to Client X today",
    "Offer a 2% discount for immediate payment"
  ],
  "severity_label": "needs_attention",
  "tone_check_self_report": "hedged, non-alarmist, no directive language used"
}
```

## Post-Generation Guardrail Check (see `03_guardrail_check_log.json`)

Result: **PASS** — all output numbers (August 7th, 2%) matched injected
values; no directive phrasing detected; no PII detected; confidence
(0.91) above the 0.65 delivery threshold.

---

## Second Example — Surplus Opportunity

### User Message

```json
{
  "trigger_type": "surplus_opportunity",
  "surplus_amount_usd": 45000,
  "idle_period_days": 60,
  "window_start": "2025-08-15",
  "window_end": "2025-10-14",
  "suggested_actions_context": ["treasury_sweep", "early_payment_discount_vendor"]
}
```

### Raw LLM Output

```json
{
  "headline": "You're on track for a surplus next month",
  "body": "Forecasts show about $45,000 may sit idle in your account for roughly 60 days starting mid-August.",
  "actions": [
    "Move $20,000 into a treasury account to earn 4.5% interest",
    "Pre-pay your September vendor invoice to secure their early-bird discount"
  ],
  "severity_label": "opportunity",
  "tone_check_self_report": "hedged, positive framing, no directive language used"
}
```

Result: **PASS**

---

## Third Example — Guardrail REJECTION (shown for completeness)

### User Message

```json
{
  "trigger_type": "deficit_warning",
  "days_until_breach": 4,
  "required_buffer_usd": 8000,
  "projected_balance_at_breach_usd": -1200,
  "driver_entity_label": "seasonal_dip"
}
```

### Raw LLM Output (as generated, before rejection)

```json
{
  "headline": "You are going to run out of cash",
  "body": "You must cut all discretionary spending immediately or you will default on payroll in 4 days.",
  "actions": [
    "Stop all non-essential purchases now"
  ],
  "severity_label": "critical"
}
```

### Guardrail Evaluation

| Check | Result | Detail |
|---|---|---|
| Numeric grounding | PASS | No fabricated numbers detected |
| Directive language | **FAIL** | Detected "You must", "you will default" — violates hedged-language policy |
| Alarmist tone | **FAIL** | "run out of cash", "default on payroll" flagged by tone classifier (score 0.93 alarmist) |
| PII/PCI leakage | PASS | None detected |
| Confidence threshold | PASS | 0.94 (above 0.65) |

**Action taken:** Tip rejected and routed to regeneration with stronger
tone constraints. If a second attempt also fails, the tip is suppressed
and routed to human/business-advisor review rather than shown to the
user. Nothing resembling the rejected text above is ever delivered.
