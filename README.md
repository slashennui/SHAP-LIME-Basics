# SHAP & LIME Basics

A reproducible notebook for learning how to interpret model explanations without confusing **predictive attribution** with **causal effect**.

## What it demonstrates

- held-out evaluation of a random-forest regressor
- SHAP `TreeExplainer`
- additive reconstruction of a fitted-model prediction
- global mean-absolute SHAP attribution summary
- local SHAP waterfall explanation
- LIME tabular regression explanation
- LIME local-surrogate fidelity diagnostic
- a small LIME random-seed stability check
- held-out permutation importance
- correlated-feature and interpretation caveats

## Core interpretation principles

SHAP and LIME explain a **fitted model under a particular explanation setup**. They do not prove that a predictor causes the outcome, that the model is scientifically correct, or that a feature is intrinsically important.

SHAP attribution depends on the explainer/model/background or perturbation assumptions, including how feature dependence is handled.

LIME fits a locally weighted surrogate on synthetic perturbations. Its explanation can change with the neighborhood, kernel, discretization, sampling and random seed, so local fidelity and stability matter.

Permutation importance answers a different predictive question and can also be diluted when predictors are correlated.

## Environment

This repo targets Python 3.12 and current SHAP 0.52.x. SHAP 0.52 requires NumPy 2.x, so the old `numpy < 2` constraint used for SHAP 0.46 has been removed.

The environment is declared with standard Binder/repo2docker files:

- `requirements.txt`
- `runtime.txt`

The notebook contains no `pip install` cell and keeps outputs / execution counts cleared in Git.

## Run locally

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Then open:

`SHAP-LIME Basics.ipynb`
