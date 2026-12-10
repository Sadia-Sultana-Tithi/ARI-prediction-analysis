# 🏥 Machine-Learning Prediction of Acute Respiratory Infection (ARI) in Children Under Five, Bangladesh
**National analysis and rural vs. urban comparison, BDHS 2017-18**

[![Open national notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Sadia-Sultana-Tithi/ARI-prediction-analysis/blob/main/ARI_Prediction.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![SHAP](https://img.shields.io/badge/XAI-SHAP-blueviolet)

## 📌 Overview
Acute respiratory infections are a leading cause of death in children under five. This project uses the **Bangladesh
Demographic and Health Survey (BDHS) 2017-18** to:

1. estimate how common ARI symptoms are (survey-weighted),
2. test how well machine-learning models can **predict** which children have ARI,
3. **explain** the predictions with SHAP and survey-weighted regression, and
4. compare **rural and urban** children, including whether risk factors act differently in each setting.

| Notebook | Content | Colab |
|---|---|---|
| `ARI_Prediction.ipynb` | National analysis: data construction, weighted EDA, 10 classifiers, tuning, test evaluation, SHAP, adjusted odds ratios, sensitivity analysis | [open](https://colab.research.google.com/github/Sadia-Sultana-Tithi/ARI-prediction-analysis/blob/main/ARI_Prediction.ipynb) |
| `ARI_Prediction(Rural~Urban).ipynb` | Rural vs urban: prevalence, separate models, predictor comparison, transferability, interaction (effect-modification) model | [open](https://colab.research.google.com/github/Sadia-Sultana-Tithi/ARI-prediction-analysis/blob/main/ARI_Prediction(Rural~Urban).ipynb) |

---

## 📂 Data
- **Source:** BDHS 2017-18 *Kids Recode* (`BDKR7RFL.DTA`, Stata format): 8,759 births in the 5 years before the survey, with 1,232 variables
- **Analysis sample:** 8,397 living children under five
- **Outcome (`ARI`):** in the last two weeks, *short rapid breaths* **and** a *chest problem and/or blocked or running nose*.
  A stricter, chest-only DHS-7 definition is used as a sensitivity analysis.
- **31 predictors**, built directly from the raw DHS codes:

| Group | Variables |
|---|---|
| Child | age (months), sex, birth order, breastfeeding, vitamin A, deworming, recent diarrhoea, DPT3 and measles vaccination, height-for-age and weight-for-height z-scores, birth weight, place of delivery, C-section |
| Mother | age, education, employment, BMI, mass-media exposure, number of living children |
| Household and environment | residence, division, wealth quintile, household size, children under 5, female household head, electricity, cooking fuel, drinking water, toilet, floor material |

> **Data access.** DHS data are free but released only to registered users under the DHS Program's terms of use. To use
> or redistribute the data, register at [dhsprogram.com](https://dhsprogram.com/data/) and request access to the Bangladesh 2017-18 survey.

---

## 🏗️ Methodology
- **Leak-free pipeline.** Median imputation with missing-value indicators, scaling, one-hot encoding and random oversampling all run *inside*
  the training folds (`imblearn.Pipeline`). The 20 % test set is untouched and keeps the real ARI prevalence.
- **Models.** Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, XGBoost, SVM, k-NN, Naive Bayes, a neural network (MLP) and a
  soft-voting ensemble, compared with stratified 5-fold cross-validation. Random Forest and XGBoost are tuned with a randomised search.
- **Evaluation.** ROC-AUC, PR-AUC, balanced accuracy, sensitivity and specificity, plus PPV and NPV. The threshold comes from out-of-fold predictions.
  The notebooks also report bootstrap CIs and calibration.
- **Explainability.** SHAP (beeswarm, per-variable importance, dependence plots) and permutation importance.
- **Statistics.** Survey-weighted prevalence; χ² and Mann-Whitney tests with FDR correction; survey-weighted logistic regression with
  cluster-robust standard errors (PSU), including `rural × factor` interaction terms.

---

## 🏆 Results

![ARI prevalence by group](figures/prevalence_by_group.png)

| Model (held-out test set) | ROC-AUC (95 % CI) | PR-AUC | Sensitivity | Specificity |
|---|---|---|---|---|
| **Soft-voting ensemble** | **0.652** (0.612–0.692) | 0.217 | 0.62 | 0.60 |
| Random Forest (tuned) | 0.651 (0.615–0.691) | 0.215 | 0.72 | 0.48 |
| XGBoost (tuned) | 0.639 (0.600–0.677) | 0.214 | 0.51 | 0.64 |
| Logistic Regression | 0.635 (0.596–0.677) | 0.213 | 0.37 | 0.79 |

*No-skill PR-AUC = 0.124 (ARI prevalence in the test set).*

**ARI is only modestly predictable from routine survey variables.** The earlier version of this project reported much higher scores.
Those came from undersampling *before* the train/test split and testing on balanced data. Here the models are evaluated at the real prevalence.

### Key correlates

![Adjusted odds ratios](figures/adjusted_odds_ratios.png)

- **Recent diarrhoea:** OR 2.6. **Male sex:** OR 1.4. **Current breastfeeding** is protective (OR 0.75).
- Risk **peaks at 6–11 months** and falls with age.
- Higher odds in **Rajshahi, Rangpur and Chattogram** than in Dhaka. An **improved toilet** is associated with lower odds.

### Rural vs urban

![Rural vs urban effects](figures/rural_urban_effects.png)

- Weighted prevalence: **13.3 % rural** vs **10.9 % urban**.
- **Cooking with solid fuel is a risk factor for rural children** (OR 1.9) but not for urban children (OR 0.8).
  The interaction is significant (p = 0.009).
- Within-setting prediction is weak (AUC ≈ 0.55–0.60), and models transfer between settings with little loss.

---

## 🚀 How to run
**Google Colab:** click a badge above, then choose *Runtime → Run all*. The notebook installs missing packages and reads the
data file from this repository. The national notebook takes about 20–30 minutes on a standard runtime, and the rural/urban notebook about 10 minutes.

**Locally:**
```bash
git clone https://github.com/Sadia-Sultana-Tithi/ARI-prediction-analysis.git
cd ARI-prediction-analysis
pip install -r requirements.txt
jupyter notebook
```

## 📁 Repository structure
```
├── ARI_Prediction.ipynb              # national analysis (executed)
├── ARI_Prediction(Rural~Urban).ipynb # rural vs urban comparison (executed)
├── BDKR7RFL.DTA                      # BDHS 2017-18 Kids Recode
├── figures/                          # figures used in this README
└── requirements.txt
```

## 👩‍💻 Author
**Sadia Sultana**
