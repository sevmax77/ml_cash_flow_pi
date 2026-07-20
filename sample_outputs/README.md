# Sample System Outputs

Illustrative (not real) outputs showing what a user, engineer, business
advisor, or stakeholder would actually see from each part of the system.
All figures/names are fabricated for demonstration. Mapped to the
pipeline stage they come from, matching `DESIGN_DOC_FULL.md`.

| # | File | Pipeline Stage | Audience | What it shows |
|---|---|---|---|---|
| 01 | `01_structured_trigger_records.json` | Serving — trigger extraction | Engineers | The structured, anonymized anomaly/opportunity records computed from forecasts before any LLM involvement |
| 02 | `02_llm_prompt_and_output.md` | Serving — LLM phrasing | Engineers / DS | Full system prompt, injected variables, raw LLM output, and a rejected/re-generated example |
| 03 | `03_guardrail_check_log.json` | Serving — guardrail check | Engineers | Per-tip guardrail evaluation record (PII, grounding, tone, confidence) |
| 04 | `04_cloudwatch_alarms_and_logs.md` | Monitoring | Engineers / on-call | CloudWatch alarms table, Lambda log excerpt, Slack alert notification |
| 05 | `05_model_registry.md` | Model Training & Forecasting | DS / ML Eng | SageMaker Model Registry version history + approval gate detail |
| 06 | `06_llm_eval_report.md` | AI Engineering Practices (CI evals) | DS / ML Eng | Offline eval report comparing two prompt versions, incl. adversarial injection test |
| 07 | `07_adr_sample.md` | Process & Collaboration | All / future engineers | Sample Architecture Decision Record explaining a key design choice |
| 08 | `08_forecast_chart.png` | Serving — forecast output | Users (drill-down) / stakeholders | Cash balance forecast with best/expected/worst-case bands and buffer breach marker |
| 09 | `09_app_ui_mockup.png` | Client Delivery | End users | Mobile app screen: traffic-light cash health indicator + prioritized tip cards with action buttons |
| 10 | `10_drilldown_why_screen.png` | Client Delivery — drill-down | End users (curious/technical) | "Why am I seeing this?" screen showing contributing factors and confidence |
| 11 | `11_quicksight_dashboard.png` | Monitoring — business KPIs | Product / business stakeholders | QuickSight-style dashboard: adoption, tip volume by category, forecast accuracy, cost |
| 12 | `12_model_monitor_report.png` | Monitoring — model quality | DS / ML Eng | SageMaker Model Monitor drift report: PSI over time, distribution shift, MAPE trend, violations table |
| 13 | `13_feature_flag_rollout.png` | Delivery Approach — rollout | Engineers / stakeholders | Canary rollout percentage over time + shadow-mode vs. production comparison |
| 14 | `14_business_advisor_review_queue.png` | Process & Collaboration | Business advisors | Internal review queue for guardrail-flagged tips awaiting human review/labeling |

## Suggested order for a live demo / presentation walk-through

1. **08** (forecast chart) → "here's what the model predicts"
2. **01** (trigger JSON) → "here's how that becomes a structured, safe input"
3. **02** (LLM prompt/output) → "here's how that becomes plain language"
4. **03** (guardrail log) → "here's the safety check before it ships"
5. **09 → 10** (app mockup → drill-down) → "here's what the user actually sees"
6. **11** (QuickSight) → "here's what the business sees"
7. **12** (Model Monitor) → "here's how we catch model drift"
8. **05, 06** (registry, eval report) → "here's how we govern model/prompt changes"
9. **13** (flag rollout) → "here's how a change actually reaches users"
10. **14, 07** (review queue, ADR) → "here's how humans stay in the loop"
