# Pregnancy Success Prediction for Infertility Treatment Patients

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/chloedaunjeong/pregnancy-success-prediction/blob/main/pregnancy_success_prediction.ipynb)

A team project from a healthcare AI hackathon (May to June 2026). The team built a model that estimates the chance of pregnancy success from infertility treatment records, then served it in a Streamlit prediction assistant.

**This notebook covers the data understanding, EDA, preprocessing and feature engineering stages** that prepared the data for modeling.

## Data

- Training set: 256,351 treatment records, 68 features plus the target
- Test set: 90,067 records
- Target: pregnancy success, imbalanced at about 74% unsuccessful and 26% successful

## What this notebook does

1. **Data understanding.** Read the data specification with a medical lens to work out what each column means.
2. **Missing value structure.** Analyzed missing ratios and why values were missing. For example, embryo and egg counts are structurally missing for DI (donor insemination) cycles because those steps don't happen, so they were treated as "not applicable" rather than unknown.
3. **Train and test consistency.** Checked that the two sets follow the same distribution.
4. **Clinical EDA.** Seven questions:
   - Is the target imbalanced?
   - Does success vary with age?
   - Does success differ by treatment type (IVF and others)?
   - What patterns appear in past treatment, pregnancy and birth history?
   - Does success differ by infertility cause?
   - Are embryo, egg and sperm counts related to success?
   - Do fresh vs frozen embryos and egg or sperm source change success rates?
5. **Preprocessing.** Missing value handling, ordinal encoding (such as age band and treatment counts), and missing value indicators.
6. **Medical feature engineering.** Combined features such as the number of infertility causes, a multiple-cause flag, grouped male and female factors, embryo creation and transfer rates, and a stored-embryo flag.
7. **Pre-training check.** Confirmed matching train and test columns, no remaining object columns, and no unexpected missing values.

## Team results

After preprocessing, the team iterated through five model versions with LightGBM, XGBoost and CatBoost, tuned them with Optuna, and combined the strongest with rank blending.

| Measure | Value |
|---|---|
| Final hackathon ROC-AUC | 0.742 |
| Prototype model | CatBoost V2 + XGBoost V2, 50:50 blend |
| Product | Streamlit prediction assistant |

Because the target is imbalanced, the team judged models on ROC-AUC, F1, precision and recall rather than accuracy.

## Limitations

This is a hackathon prototype for learning purposes. It is not a clinical tool, has not been clinically validated, and should not be used for medical decisions.

## Tools

Python, Pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Google Colab. Team modeling stage: LightGBM, XGBoost, CatBoost, Optuna, Streamlit.
