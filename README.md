# Detecting Risky Behavioral Onset in Online Blitz Chess

**Behavioral analytics · Rare-event classification · Explainable AI**

A research project that identifies the first decision in a sustained sequence of unusually costly chess moves. Inspired by Prospect Theory, the study examines whether positional disadvantage, time pressure, complexity and player skill provide useful predictive signals.

[![Notebook](https://img.shields.io/badge/Notebook-Jupyter-orange)](chess_onset_analysis.ipynb) [![Python](https://img.shields.io/badge/Python-Data%20Science-blue)](requirements.txt) [![Results](https://img.shields.io/badge/Results-Held--out%20test-2E8B57)](results/Table2_final_test.csv)

## Research at a glance

| Dataset | Move-level observations | Test onsets | Test prevalence |
|---|---:|---:|---:|
| 20,000 rated 3+2 Blitz games | 1,419,718 | 161 | 0.0578% |

Source: [Lichess Open Database](https://database.lichess.org/), December 2023. Positions were evaluated with Stockfish at depth 12.

## Methodology

![Five-phase research pipeline](figures/Fig1_architecture_optional.png)

1. **Data preparation:** extract move-level positions, clock information and ratings from PGN records; evaluate moves with Stockfish.
2. **Feature and label construction:** adjust centipawn loss for positional complexity, then label the first of at least three consecutive high-risk decisions by the **same player**, using rating-specific thresholds.
3. **Model comparison:** evaluate Logistic Regression, Logistic Regression with an interaction term, Random Forest and XGBoost using five-fold, game-grouped cross-validation.
4. **Ablation:** compare a risk-excess-only reference, a pre-move context-only XGBoost model and a full post-move XGBoost model.
5. **Interpretation:** use SHAP to examine feature contributions on a random sample of the held-out test set.

Calibration is fitted on fitting games only; the decision threshold is selected on validation data and frozen before testing.

## Results

| Model | ROC-AUC | PR-AUC (AP) | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|
| M0 · Risk-excess only | 0.9893 | 0.0246 | 0.0303 | 0.8758 | 0.0585 |
| M1 · Context-only XGBoost | 0.8939 | 0.0063 | 0.0094 | 0.0248 | 0.0137 |
| M2 · Full XGBoost | **0.9920** | **0.0485** | **0.0700** | 0.1491 | **0.0952** |
| Random reference | — | 0.000578 | — | — | — |

![Precision-recall curves](figures/Fig2_precision_recall.png)

The full model achieves approximately **84× the random AP baseline** and nearly **2× the AP of the risk-excess-only reference**. The context-only model retains predictive signal (10.9× random AP), although its precision and recall remain low at the selected threshold. These are ranking improvements, not accuracy multipliers.

## Explainability and findings

![SHAP beeswarm for the context-only model](figures/Fig3_SHAP_beeswarm_without_risk.png)

- Game progression, pre-move positional disadvantage, positional complexity and player rating are the four leading context-only predictors by mean absolute SHAP value.
- Time pressure contributes less than these four predictors.
- The full model's errors mostly involve high-loss runs that do not meet the three-decision onset rule (318 of 319 false positives).

[View SHAP dependence plots](figures/Fig4_SHAP_dependence_without_risk.png) · [View all result tables](results/)

## Reproducibility

Install the Python dependencies in `requirements.txt`. Open [chess_onset_analysis.ipynb](chess_onset_analysis.ipynb) and set `EVAL_CSV` to the location of `positions_20k_eval.csv` (or place it in the working directory). `RAW_CSV` is optional when the evaluated file includes all required metadata. Run the notebook to regenerate the analysis; saved outputs are included from the original run.

The full evaluated dataset is not bundled here. Raw source games are available from Lichess; reproducing engine evaluations requires the original extraction and Stockfish evaluation procedure. See [run_manifest.json](results/run_manifest.json) for recorded settings and software versions. The notebook starts from engine-evaluated positions; it does not rerun Stockfish.

## Scope and limitations

The outcome is an operational proxy for unusually costly move sequences, not a direct measure of strategic risk preference or psychological tilt. Onset labels use subsequent decisions for retrospective confirmation. The results demonstrate predictive associations, not causal effects, and the low precision and recall limit practical alerting.

**Research paper:** *Detecting the Onset of Risky Behavioral Sequences in Online Blitz Chess Using XGBoost and SHAP* — Quoc Hung Nguyen and Do Nhat Minh Nguyen, University of Economics Ho Chi Minh City (UEH).
