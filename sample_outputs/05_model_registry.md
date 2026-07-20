# Sample SageMaker Model Registry — Model Package Groups

## Model Package Group: `cashflow-deepar-payment-latency`

| Version | Status | Registered | Approved By | Key Metric (14d MAPE) | Notes |
|---|---|---|---|---|---|
| v4 (candidate) | `PendingManualApproval` | 2025-07-19 | — | 9.8% | Retrained on expanded cohort data; shadow-testing since 2025-07-15 |
| v3 (production) | `Approved` | 2025-06-02 | j.smith@company.com | 10.4% | Currently serving 100% of traffic |
| v2 | `Rejected` | 2025-05-10 | j.smith@company.com | 13.1% | Rejected — MAPE regression vs v1, root cause: missing holiday calendar feature |
| v1 | `Approved` (archived) | 2025-04-01 | j.smith@company.com | 11.9% | Initial production release |

## Model Package Group: `cashflow-prophet-seasonality`

| Version | Status | Registered | Approved By | Key Metric (14d MAPE) | Notes |
|---|---|---|---|---|---|
| v5 (production) | `Approved` | 2025-06-20 | m.chen@company.com | 6.1% | Currently serving 100% of traffic |
| v4 | `Approved` (archived) | 2025-05-01 | m.chen@company.com | 6.9% | Superseded by v5 |

## Model Package Group: `cashflow-lightgbm-tactical`

| Version | Status | Registered | Approved By | Key Metric (AUC) | Notes |
|---|---|---|---|---|---|
| v7 (production) | `Approved` | 2025-07-08 | m.chen@company.com | 0.887 | Late-payment classifier |
| v6 | `Approved` (archived) | 2025-06-01 | m.chen@company.com | 0.861 | Superseded by v7 |

## Approval Gate Details — `cashflow-deepar-payment-latency` v4

```
Model Package ARN: arn:aws:sagemaker:ap-southeast-2:123456789012:model-package/
                    cashflow-deepar-payment-latency/4
Status:            PendingManualApproval
Created:           2025-07-19T04:02:11Z
Training Job:       cashflow-deepar-train-2025-07-19-03-40-12
Approval Criteria:
  [x] Offline eval MAPE <= 12% (actual: 9.8%)          PASS
  [x] Shadow-mode guardrail block rate <= 3%            PASS (2.1%)
  [x] No PII leakage detected in shadow outputs          PASS
  [ ] Manual review sign-off (Data Science lead)         PENDING
  [ ] Manual review sign-off (Business Advisor)          PENDING
Rollback plan: Feature flag `model.deepar_version` remains pinned to
               v3 until both sign-offs complete; flip is a config
               change, no redeploy required.
```
