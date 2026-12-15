# churn-mlops

Predicts which TelcoNova customers will cancel their subscription next month.
This is Kevin's churn notebook rebuilt as a reproducible Python package: the same
commands give the same ROC AUC on every machine.

## Requirements

- [uv](https://docs.astral.sh/uv/) (installs Python 3.12 and the locked dependencies)
- `make` (optional: on Windows without make, run the commands listed under each target)

## Install

```bash
make install        # uv sync: the exact versions of uv.lock
```

## Generate the data and train

```bash
make data           # writes data/raw/customers.csv (5 000 customers, seed 42)
make train          # prepare (clean + stratified split) then train and evaluate
```

Expected output: `train: roc_auc=0.8428 accuracy=0.7940 (baseline 0.7270)`.

## Configuration

Every tunable value (seed, test size, model and hyperparameters) is in `params.yaml`.
Change the model by editing that file, never the code.

## Layout

```
src/churn/data.py       # CRM export simulator
src/churn/config.py     # reads params.yaml
src/churn/features.py   # features + model in one scikit-learn Pipeline
src/churn/prepare.py    # removes duplicates, stratified train/test split
src/churn/train.py      # trains, reports ROC AUC and accuracy, saves models/model.joblib
notebooks/              # Kevin's original notebook, kept for history only
```
