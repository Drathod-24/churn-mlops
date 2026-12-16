# Model card: churn-classifier v2

## Model details
Logistic regression (`C=1.0`) in a scikit-learn pipeline: ratio features, scaling of the
numeric columns, one-hot encoding of `contract`, `payment_method` and `internet_service`.
Trained on 2026-12-16. MLflow run `d1bb1b1266b24f86b417e9f16fc15dd9`, Git commit `f4f47ea`.
Registry: `churn-classifier` version 2, alias `@champion` (replaced version 1, a random
forest, test ROC AUC 0.8428). Exported for serving to `models/champion/` with `make export`.

## Intended use
Rank existing residential customers of TelcoNova by their risk of cancelling in the next
month, so that the retention team can choose which customers to call (about 300 per week).
A human decides every action; the model only orders the list.

## Out-of-scope uses
Not for pricing, credit, or any decision taken automatically without a human. Not for
business customers, nor for new customers in their first month (no history). The
probabilities are not calibrated: do not use them as a forecast of the number of churners.

## Training data
CRM export of 5 025 rows (DVC tag `data-v1`); 5 000 customers after removing duplicates,
validated by the pandera contract (`src/churn/schema.py`). 80 % for training (4 000
customers), stratified on churn. Churn rate 27.2 %. Features: tenure, monthly and total
charges, contract, payment method, internet service, support calls, senior flag. The
customer id is never a feature.

## Evaluation data
The remaining 20 % (1 000 customers, churn rate 27.3 %), stratified on churn, never used for
model selection: the choice between algorithms used 5-fold cross-validation on the training
set (CV ROC AUC 0.8243).

## Metrics
Test set, decision threshold 0.5 (from `reports/metrics.json`):

| Metric | Value |
|---|---|
| ROC AUC | 0.8571 |
| Precision / recall | 0.6976 / 0.5238 |
| F1 | 0.5983 |
| Accuracy (baseline "nobody churns": 0.727) | 0.808 |

Per slice (same test set):

| Slice | Customers | ROC AUC | Precision / recall |
|---|---|---|---|
| Seniors | 169 | 0.8440 | 0.75 / 0.55 |
| Others | 831 | 0.8592 | 0.68 / 0.52 |
| Gap | | -0.015 (tolerance 0.10, tested) | |

Quality gate of the pipeline: ROC AUC ≥ 0.75. Behavioural tests (`tests/test_model.py`):
invariance to the customer id, more support calls raise the risk, a two-year contract lowers it.

## Limitations
Trained on one export of synthetic data standing in for one year of CRM history; performance
will degrade if prices, offers or the support process change (drift monitoring is planned
for Day 4). The senior slice is small (169 customers): its metrics are noisy. The gain over
version 1 (+0.014 ROC AUC) is small, and has not yet been checked with the paired bootstrap
(`promote --bootstrap`).

## Ethical considerations
Uses the age group (`is_senior`): checked for a performance gap, which is small; the model
must not lead to less favourable offers for seniors. Customer data is personal data (GDPR):
pseudonymised ids, access restricted, raw data kept out of Git (DVC remote) and reports
that list customers kept out of Git (`reports/` ignored).

## Owners
ML team (course project, aivancity MLOps). Business owner: head of retention. Questions and
incidents: open an issue in this repository.
