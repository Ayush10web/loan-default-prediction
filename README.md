# 🏦 Loan Default Prediction System
### ML Internship Final Project

## 🎯 Objective
Predict whether a loan applicant will default or repay using historical applicant data.

## 📊 Dataset
- 614 records, 12 features
- Target: `Loan_Status` (Y = Approved, N = Defaulted)

## 🔧 Pipeline
| Phase | Task |
|-------|------|
| Phase 1 | Data Loading & Preprocessing |
| Phase 2 | Exploratory Data Analysis (EDA) |
| Phase 3 | Model Building (LR, DT, RF) |
| Phase 4 | Model Comparison & Hyperparameter Tuning |
| Phase 5 | Final Model, Insights & Submission |

## 🏆 Best Model: Tuned Random Forest
- **Accuracy:** ~85%
- **ROC-AUC:** ~0.86
- **F1-Score:** ~0.85

## 💡 Key Insights
- Credit History is the #1 predictor of loan approval
- Semiurban applicants have the lowest default rate
- Log-transforming income/loan amount improves model performance

## 🛠️ Tech Stack
`Python` `Pandas` `NumPy` `Scikit-learn` `Matplotlib` `Seaborn` `Joblib`

## 📁 Files
- `loan_default_prediction.ipynb` — Full project notebook
- `loan_default_model.pkl` — Saved model (after running notebook)

## 🚀 How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
jupyter notebook loan_default_prediction.ipynb
```
