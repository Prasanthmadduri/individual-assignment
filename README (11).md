# Diabetes risk classification with Random Forest and XGBoost: ChatGPT vs Claude

This repository contains two notebooks that train, tune and evaluate a Random Forest and an XGBoost classifier on `MLNN_assignment_data_2026A.xlsx`. The task is binary classification of a diabetes diagnosis for a health-screening programme.

| Notebook | Source of the code |
|---|---|
| [`chatgpt_notebook.ipynb`](chatgpt_notebook.ipynb) | Code returned by a ChatGPT session (four prompts) |
| [`claude_notebook.ipynb`](claude_notebook.ipynb) | Code returned by a Claude session (the same four prompts) |

Each notebook keeps the generated code as returned. Every change I made is marked **Fix (mine)**, with a note on what was wrong and why it was changed. The last section of each notebook, **My own analysis**, adds checks that neither tool produced: XGBoost convergence with early stopping, the overfitting gap, repeated train–test splits, decision-threshold tuning, and ROC and precision–recall curves. That section is identical in both notebooks, so the two tools' models are judged in the same way.

## How to run

**Google Colab (recommended).** In Colab choose *File → Open notebook → GitHub*, paste this repository's URL and open either notebook. Upload `data/MLNN_assignment_data_2026A.xlsx` with the *Files* panel (or run `!git clone <this repository's URL>` and `%cd` into it), then choose *Runtime → Run all*.

**Locally (Python 3.10 or newer):**

```bash
git clone <this repository's URL>
cd MLNN-diabetes-classification
pip install -r requirements.txt
jupyter notebook          # open either notebook and run all cells
```

The notebooks find the dataset in the project folder, in `data/` or in `/content/` (Colab). Each runs end to end in about 1–2 minutes on a CPU and reproduces every plot and table in the report. The first code cell prints the library versions. The report's results were produced with **scikit-learn 1.6.1**; other scikit-learn versions can change the Random Forest scores slightly, which is why `requirements.txt` pins that version.

## Experimental set-up (both notebooks)

| Setting | Value |
|---|---|
| Rows used | 768 of 776: 8 exact duplicate rows removed; no row lost for lack of a label |
| Format repair | 382 text cells recovered as numbers (unit tags, comma decimals, quoted numbers); all outcome spellings mapped to 0/1 |
| Missing data | Impossible zeros, -999, "zero", "missing", "?" and impossible ages set to missing, then filled with the training-fold median inside a `Pipeline` |
| Class imbalance | 500 negative / 268 positive. `class_weight="balanced"` (Random Forest), `scale_pos_weight` ≈ 1.87 (XGBoost) |
| Splits | Stratified 80/20 and 70/30, `random_state = 89`, plus 10 repeated splits per fraction |
| Headline metric | F1 of the positive (minority) class, with ROC-AUC, average precision and missed positives |
| Tuning | `GridSearchCV`, 5-fold stratified CV, `scoring="f1"`, on the 80/20 training set only |
| Learning curves | Random Forest out-of-bag score vs trees; XGBoost train/validation log loss vs boosting round, with an early-stopping check |

## Main results (80/20 test set, 154 patients, 54 positive)

| Code | Model | CV F1 | Test F1 | Recall | ROC-AUC |
|---|---|---|---|---|---|
| Claude | Random Forest | 0.683 | **0.619** | 0.648 | **0.789** |
| Claude | XGBoost | 0.691 | 0.561 | 0.593 | 0.773 |
| ChatGPT (leak fixed) | Random Forest | 0.682 | 0.603 | 0.648 | 0.783 |
| ChatGPT (leak fixed) | XGBoost | 0.698 | 0.618 | 0.704 | 0.761 |
| ChatGPT (as generated) | XGBoost | 0.860 | 0.839 | 0.870 | 0.956 |

- **ChatGPT's code leaks the label.** As generated, it fills missing values with the median of each patient's outcome class before the split, so the label leaks into the features and every score is inflated. The "leak fixed" rows show the same pipeline without the leak.
- **Leakage-free, Random Forest is best.** Over 10 random splits it scores F1 0.682 against 0.666 for XGBoost, with higher ROC-AUC and a smaller train–validation gap.
- **Threshold tuning helps recall.** Lowering the threshold to 0.38, chosen on training data only, raises recall to 0.778 and cuts missed positives from 19 to 12.

## Repository contents

```
├── chatgpt_notebook.ipynb     # ChatGPT code + marked fixes + own analysis (saved with outputs)
├── claude_notebook.ipynb      # Claude code + marked fixes + own analysis (saved with outputs)
├── data/
│   └── MLNN_assignment_data_2026A.xlsx
├── figures/                   # composite figures used in the report
├── requirements.txt
└── README.md
```

Running a notebook also writes its result tables as CSV files (for example `claude_tuned_results.csv`) next to the notebook; these are ignored by Git.

## Tools

Python, pandas, NumPy, scikit-learn, XGBoost, matplotlib and seaborn. The code was developed with ChatGPT and Claude, as documented above and in the submitted chat transcripts.
