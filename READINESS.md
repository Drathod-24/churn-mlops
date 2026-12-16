# Production readiness review: churn-classifier v3

Reviewed on 2026-12-16, at the end of Day 4. Each answer points to evidence in this
repository; _none_ marks a gap, which is a risk to fix before a real release.

| Area | Question | Where in your project | Evidence |
|---|---|---|---|
| Reproducibility | Can anyone rebuild this exact model from a commit? | Git, `uv.lock`, DVC, `dvc.lock` | `uv.lock` pins every package; `data/raw/customers.csv.dvc` + tag `data-v2` (commit `c2775fd`) pin the data, pushed to the DVC remote (`dvc push`: 4 files); `dvc.lock` pins every stage; `uv run dvc repro` rebuilt v3 with test ROC AUC 0.8714 (Lab 4.3). Gap: the DVC remote is a local folder, not shared storage. |
| Data | Is the input validated? Is the data versioned and documented? | pandera, Pydantic, DVC, case study | `src/churn/schema.py` (pandera contract in `prepare`, `tests/test_data.py`); `Customer` in `src/churn/api.py` rejects invalid inputs with 422 (`tests/test_api.py`; 4 × 422 counted by Prometheus in Lab 4.1); `src/churn/batch.py` quarantines invalid rows; data tags `data-v1`, `data-v2`. |
| Quality | Does it pass a quality gate, beat a baseline, behave sensibly on slices? | `evaluate`, model tests | Gate `min_roc_auc` 0.75 in `params.yaml`, enforced by `evaluate` (PR #2 failed it on purpose: "QUALITY GATE FAILED: roc_auc 0.8571 < 0.95"); accuracy 0.800 vs baseline 0.689; slices seniors 0.8801 / others 0.8702 (`MODEL_CARD.md`, `tests/test_model.py` gap ≤ 0.10); behavioural tests in `tests/test_model.py`. 55 tests pass. |
| Lineage | From a prediction, can we find the model, run, data and code? | model version in responses, registry tags, MLflow | Every `/predict` answer and log line carries `model_version` (`logs/predictions.jsonl`); `/model` returns version, alias and run; registry v3 = MLflow run `afcb422db17b4c94b34ad3b93522b49c`, commit `c2775fd`, data `data-v2`; v2 tagged `replaced_by: 3`. Gap: `mlflow.db` is a local file, not a shared tracking server. |
| Delivery | Is it built, tested and published automatically? Can we roll back in minutes? | CI/CD, image tags, aliases | `.github/workflows/ci.yml`: quality → train → image to `ghcr.io/drathod-24/churn-mlops` (run 49853425229 green on `f00b070`); rollback rehearsed in Lab 4.3: v3 → v2 in 28 s, v2 → v3 in 24 s (`registry alias` + `export` + rebuild); canary router with automatic rollback (`src/churn/router.py`, `tests/test_router.py`, Lab 4.4 Step 6). Gap: no branch protection (free private repo). |
| Operations | Do we see latency, errors, inputs, predictions? Who is alerted? | Prometheus, Grafana, alerts | `monitoring/prometheus.yml`, `monitoring/grafana/dashboards/churn-api.json` (6 panels); `monitoring/alerts.yml`: `ChurnRateShift` fired in Lab 4.1 (value 0.406), `ApiDown` fired after ~41 s when the API was stopped; Kubernetes probes + HPA in `k8s/` (Lab 3.4). Who is alerted: _none_ (no Alertmanager, no on-call rota, no runbook). |
| Drift | Will we notice when it degrades? Is retraining defined? | drift report, retraining loop | `src/churn/monitoring.py` (`tests/test_monitoring.py`): flagged week 8 (PSI monthly_charges 0.372, support_calls 0.433, ROC AUC 0.796) and not week 7; loop run in Lab 4.3 (data-v2 → v3 promoted with bootstrap +0.098 [+0.062, +0.137]); report clean afterwards. Gap: `.github/workflows/drift-check.yml` is a design only (schedule disabled, no access to production data). |
| Documentation | Is there a model card with intended and out-of-scope uses? | `MODEL_CARD.md` | `MODEL_CARD.md` describes v3: intended use, out-of-scope uses, data-v2, metrics, slices, limitations, rollback command. |
| Responsibility | Are risks for people assessed? Is there human oversight? | the AI Act assessment of Step 9 | AI Act assessment written in Lab 4.4 Step 9 (minimal risk: ranking for retention calls, a human decides every action); `is_senior` slice gap tested. Gap: _none_ reviewed by a legal or compliance team; no GDPR record of processing. |

## Main risks before a real release
1. Nobody is alerted: add Alertmanager, an owner and a runbook per alert.
2. Local-only state (DVC remote folder, `mlflow.db`): move both to shared storage.
3. The scheduled drift check cannot run in CI: give it read access to the registry and
   the recent labelled data through secrets.
4. The AI Act / GDPR assessment has not been reviewed by compliance.
