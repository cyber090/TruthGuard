# TruthGuard

**A Machine Learning Approach to Fake News Detection**

Final Year Project — Department of Computer Science

## Overview

TruthGuard is a fake news detection system that fine-tunes BERT on the ISOT and LIAR
datasets, evaluates it against classical ML baselines, and explains its predictions
using SHAP. The trained model is deployed as a web application via FastAPI and React.

## Research Question

Can a fine-tuned BERT transformer model outperform traditional machine learning
baselines in detecting fake news, and can explainability techniques render its
predictions actionable for end users?

## Project Structure

```
truthguard/
├── data/
│   ├── raw/            # Original ISOT and LIAR files (not committed — see .gitignore)
│   └── processed/       # Cleaned, tokenised, split datasets
├── notebooks/            # Phase-by-phase Jupyter/Colab notebooks
├── src/
│   ├── preprocessing/    # Text cleaning and tokenisation modules
│   ├── models/           # Baseline and BERT model code
│   ├── explainability/   # SHAP integration
│   └── api/              # FastAPI backend
├── reports/
│   └── figures/          # Saved plots from EDA and evaluation
├── tests/                # Unit tests
├── requirements.txt
└── README.md
```

## Setup

```bash
python -m venv truthguard-env
source truthguard-env/bin/activate      # Windows: truthguard-env\Scripts\activate
pip install -r requirements.txt
```

For BERT fine-tuning, use Google Colab with a T4 GPU runtime instead of local setup —
see `notebooks/Phase1_Setup.ipynb`.

## Datasets

| Dataset | Role | Source |
|---|---|---|
| ISOT | Primary training corpus | Kaggle — "ISOT Fake News Dataset" |
| LIAR | Secondary / cross-domain evaluation | https://www.cs.ucsb.edu/~william/data/liar_dataset.zip |

Place downloaded files in `data/raw/` before running preprocessing notebooks.

## Project Phases

1. Research & Planning
2. Data Collection & Exploratory Data Analysis
3. Preprocessing
4. Modelling (baselines + BERT fine-tuning)
5. Explainability (SHAP)
6. Deployment (FastAPI + React)
7. Writing & Submission

## Author

[Your Name] — [Student ID]
Supervisor: [Supervisor Name]
