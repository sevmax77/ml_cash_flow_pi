# Sample CloudWatch Output

## Alarms Dashboard (state at 2025-07-20 09:14 UTC)

| Alarm Name | State | Metric | Threshold | Current Value |
|---|---|---|---|---|
| `cashflow-guardrail-block-rate-high` | OK | `GuardrailBlockRate` (5-min avg) | > 5% for 15 min | 1.8% |
| `cashflow-forecast-batch-job-failure` | OK | `BatchJobFailedCount` | > 0 | 0 |
| `cashflow-llm-latency-p99-high` | **ALARM** | `LLMResponseLatencyP99` | > 3000 ms for 10 min | 3,412 ms |
| `cashflow-model-monitor-drift` | **ALARM** | `FeatureDriftPSI` (days_of_runway) | > 0.2 | 0.24 |
| `cashflow-ingestion-lag` | OK | `IngestionLagMinutes` | > 30 min | 6 min |
| `cashflow-llm-cost-daily-budget` | OK | `LLMDailySpendUSD` | > $150/day | $118.40 |

## Sample Log Excerpt — `/aws/lambda/coaching-insight-generator`

```
2025-07-20T02:14:31.102Z  INFO   [trace_id=trg_7a1c9e] Trigger extraction complete. 4 triggers found for biz_8841203.
2025-07-20T02:14:31.340Z  INFO   [trace_id=trg_7a1c9e] Prompt assembled. prompt_version=coaching_prompt_v14 model=claude-3-5-sonnet-2024-10-22
2025-07-20T02:14:32.891Z  INFO   [trace_id=trg_7a1c9e] LLM response received. tokens_in=612 tokens_out=94 latency_ms=1551
2025-07-20T02:14:33.303Z  INFO   [trace_id=trg_7a1c9e] Guardrail evaluation started.
2025-07-20T02:14:33.715Z  INFO   [trace_id=trg_7a1c9e] Guardrail evaluation PASSED. decision=APPROVED_FOR_DELIVERY latency_ms=412
2025-07-20T02:14:33.812Z  INFO   [trace_id=trg_7a1c9e] Tip persisted. tip_id=tip_2025072002_8841203_01
2025-07-20T02:14:34.001Z  INFO   [trace_id=trg_7a1c9e] Delivery queued: push_notification, in_app_card

2025-07-20T02:15:02.447Z  WARN   [trace_id=trg_7b2f11] Guardrail evaluation FAILED. reason=directive_language,alarmist_tone
2025-07-20T02:15:02.448Z  INFO   [trace_id=trg_7b2f11] Regeneration attempt 1/2 triggered with stricter tone constraint.
2025-07-20T02:15:03.912Z  INFO   [trace_id=trg_7b2f11] Guardrail evaluation PASSED on regeneration attempt 1.
2025-07-20T02:15:04.020Z  INFO   [trace_id=trg_7b2f11] Tip persisted. tip_id=tip_2025072002_9902441_01

2025-07-20T02:16:40.208Z  ERROR  [trace_id=trg_7c9a02] Guardrail evaluation FAILED after 2 attempts. reason=alarmist_tone
2025-07-20T02:16:40.209Z  WARN   [trace_id=trg_7c9a02] Tip suppressed. Routed to human_review_queue. business_id=biz_3341207
```

## Alarm Notification (sent to Slack #ml-oncall via SNS)

```
🔺 ALARM: cashflow-model-monitor-drift
Feature: days_of_runway  |  PSI: 0.24  (threshold 0.20)
Model: deepar-payment-latency-v3
Monitor run: 2025-07-20T02:00:00Z
Runbook: https://wiki.internal/runbooks/cashflow-drift-response
Suggested action: review recent transaction volume changes; consider
triggering retraining job `retrain-deepar-payment-latency`.
```
