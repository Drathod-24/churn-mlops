# Model card: churn-classifier v3

## Model details
Logistic regression (`C=1.0`) in a scikit-learn pipeline: ratio features, scaling of the
numeric columns, one-hot encoding of `contract`, `payment_method` and `internet_service`.
Trained on 2026-12-16 on data-v2. MLflow run `afcb422db17b4c94b34ad3b93522b49c`, Git commit
`c2775fd` (tag `data-v2`). Registry: `churn-classifier` version 3, alias `@champion`. It
replaced version 2 (same algorithm, trained on data-v1) after the drift report of week 8
recommended retraining. Exported for serving to `models/champion/` with `make export`.
Rollback: `uv run python -m churn.registry alias champion 2`, then `make export` and
`docker compose up --build -d api` (rehearsed: 28 s).

## Intended use
Rank existing residential customers of TelcoNova by their risk of cancelling in the next
month, so that the retention team can choose which customers to call (about 300 per week).
A human decides every action; the model only orders the list.

## Out-of-scope uses
Not for pricing, credit, or any decision taken automatically without a human. Not for
business customers, nor for new customers in their first month (no history). The
probabilities are not calibrated: do not use them as a forecast of the number of churners.

## Training data
CRM export of 5 025 rows after the price increase (DVC tag `data-v2`); 5 000 customers after
removing duplicates, validated by the pandera contract (`src/churn/schema.py`). 80 % for
training (4 000 customers), stratified on churn. Churn rate 31.1 %. Features: tenure, monthly and total
charges, contract, payment method, internet service, support calls, senior flag. The
customer id is never a feature.

## Evaluation data
The remaining 20 % of data-v2 (1 000 customers, churn rate 31.1 %), stratified on churn
(CV ROC AUC on the training set 0.8763). Also the most recent labelled week, the first week
after the price increase (`labeled_8.csv`, 600 customers), used to compare v3 with v2 on the
same customers before promotion.

## Metrics
Test set, decision threshold 0.5 (from `reports/metrics.json`):

| Metric | Value |
|---|---|
| ROC AUC (test set of data-v2) | 0.8714 |
| ROC AUC on the week after the price increase (600 customers) | 0.8942 (v2: 0.796) |
| Precision / recall | 0.6961 / 0.6334 |
| F1 | 0.6633 |
| Accuracy (baseline "nobody churns": 0.689) | 0.800 |

Promotion: paired bootstrap on week 8, difference +0.0983 ROC AUC, 95 % interval
[+0.0624, +0.1367], P(v3 better) = 1.0.

Per slice (same test set):

| Slice | Customers | ROC AUC | Precision / recall |
|---|---|---|---|
| Seniors | 159 | 0.8801 | 0.65 / 0.74 |
| Others | 841 | 0.8702 | 0.71 / 0.61 |
| Gap | | +0.010 (tolerance 0.10, tested) | |

Quality gate of the pipeline: ROC AUC ≥ 0.75. Behavioural tests (`tests/test_model.py`):
invariance to the customer id, more support calls raise the risk, a two-year contract lowers it.

## Limitations
Trained on one export of synthetic data standing in for the market after the price
increase; performance will degrade again if prices, offers or the support process change
(watched by the Prometheus alerts and the weekly drift report, `churn.monitoring`). The
drift report now uses data-v2 as its reference. The senior slice is small (159 customers):
its metrics are noisy.

## Ethical considerations
Uses the age group (`is_senior`): checked for a performance gap, which is small; the model
must not lead to less favourable offers for seniors. Customer data is personal data (GDPR):
pseudonymised ids, access restricted, raw data kept out of Git (DVC remote) and reports
that list customers kept out of Git (`reports/` ignored).

## Owners
ML team (course project, aivancity MLOps). Business owner: head of retention. Questions and
incidents: open an issue in this repository.
