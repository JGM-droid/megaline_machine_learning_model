# Megaline Plan Recommendation — Machine Learning Model

## Project Overview

Megaline is a telecom operator offering two prepaid mobile plans: **Smart** and **Ultra**. Many subscribers are still on legacy plans. This project builds a supervised classification model that analyzes subscriber behavior and recommends the most suitable plan.

The target accuracy threshold for this project was **0.75**. The final model achieved **0.7978** on the held-out test set.

## Business Objective

Use monthly usage data (calls, minutes, messages, data) to classify whether a subscriber should be on the **Smart (0)** or **Ultra (1)** plan — enabling targeted, data-driven plan recommendations.

## Dataset

3,214 Megaline subscriber records with the following features:

| Feature | Description |
|---|---|
| `calls` | Number of calls made per month |
| `minutes` | Total call duration (minutes) per month |
| `messages` | Number of text messages sent per month |
| `mb_used` | Internet data used (MB) per month |
| `is_ultra` | Target: 1 = Ultra plan, 0 = Smart plan |

> **Note:** The dataset (`users_behavior.csv`) is sourced from the TripleTen learning platform and is not included in this repo. Place the CSV in the same folder as the notebook before running.

## Methodology

1. **Data Inspection** — Verified no missing values; all features are numeric
2. **Stratified Train/Validation/Test Split** — 60% / 20% / 20% to preserve class proportions
3. **Model Training & Hyperparameter Tuning** — Manual grid search on validation set:
   - Decision Tree (tuned `max_depth` from 1–20)
   - Random Forest (tuned `n_estimators` from 10–100)
   - Logistic Regression (baseline linear model)
4. **Final Evaluation** — Best model evaluated once on the held-out test set
5. **Sanity Check** — Compared against majority-class baseline

## Results

| Model | Validation Accuracy |
|---|---|
| Logistic Regression | 0.7387 |
| Decision Tree (depth=8) | 0.8025 |
| **Random Forest (60 trees)** | **0.8103** ✅ |

**Test accuracy: 0.7978** — exceeds the 0.75 threshold  
**Majority-class baseline: 0.6935** — model provides clear lift over naive prediction

## Tech Stack

- Python 3.x
- Jupyter Notebook
- pandas, scikit-learn

## How to Run

1. Install dependencies:
   ```bash
   pip install pandas scikit-learn jupyter
   ```
2. Place `users_behavior.csv` in the same folder as the notebook
3. Run all cells top to bottom

## Related Project

[Megaline Prepaid Plan Revenue Analysis](https://github.com/JGM-droid/Megaline_data_analysis) — EDA and statistical analysis of the same dataset, exploring which plan generates more revenue.
