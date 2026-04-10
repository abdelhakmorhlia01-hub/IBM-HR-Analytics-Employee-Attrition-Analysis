# 📊 IBM HR Analytics — Employee Attrition Analysis

> Understanding why employees leave — and predicting who's next.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

---

## 📁 Project Structure
```
ibm_hr_analysis.ipynb   ← main notebook (EDA + model)
README.md               ← this file

```
---

## 🗂️ Dataset

| Property | Detail |
|---|---|
| Source | [IBM HR Analytics — Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) |
| Size | 1,470 employees × 35 features |
| Target | `Attrition` (Yes / No) |
| Class balance | 83.9% stayed · 16.1% left |

---

## 📈 Key KPIs

| Metric | Value |
|---|---|
| 🔴 Attrition Rate | 16.12% |
| 💰 Avg Monthly Income | $6,502 |
| 🎂 Avg Age | 36.9 years |
| 🏢 Avg Years at Company | 7.0 years |
| 😊 Avg Job Satisfaction | 2.73 / 4 |
| ⚖️ Avg Work-Life Balance | 2.76 / 4 |

---

## 🔍 EDA — Key Findings

### 👥 Who is leaving?
- Sales Representatives have the highest attrition rate (~40%), followed by Laboratory Technicians (~24%) and HR (~23%)
- Sales is the most affected department (~20.6%), followed by Human Resources (~19%)
- Younger employees (20–30) are significantly more likely to leave
- Single employees leave at a higher rate than married or divorced ones

### ❓ Why are they leaving?

| Driver | Signal |
|---|---|
| ⏰ Overtime | 30.5% attrition vs 10% — strongest single signal |
| 📈 No stock options | 24.4% vs 9.4% with level 1 — even basic equity matters |
| ⚖️ Poor work-life balance | Score 1 → ~31% attrition, sharply higher than all others |
| 💼 Low job involvement | Level 1 → 33.7% — strongest satisfaction-related driver |
| 🚗 Distance from home | 21+ miles → 22.1% vs 13.8% within 5 miles |

### ⏳ How long before they leave?
- Leavers average **5.1 years** at the company vs **7.5 years** for stayers
- Most leavers quit within the **first 0–3 years**
- Employees with less than 3 years with their current manager are far more likely to leave

### 💸 Compensation
- Leavers have a significantly **lower median monthly income** than stayers
- ~25% of Laboratory Technicians who left were underpaid relative to the median
- Percent salary hike alone is **not** a strong predictor of attrition

---

## ⚙️ Feature Engineering

Three interaction features were created to capture non-linear behavioral signals:

```python
df['Income_Per_Age']     = df['MonthlyIncome'] / (df['Age'] + 1)
df['Total_Satisfaction'] = df['EnvironmentSatisfaction'] + df['JobSatisfaction']
df['Commute_Strain']     = df['DistanceFromHome'] / (df['MonthlyIncome'] + 1)
```

---

## 🤖 Model Pipeline

| Step | Detail |
|---|---|
| Algorithm | Logistic Regression |
| Class imbalance | `class_weight='balanced'` |
| Scaling | `StandardScaler` — fit on train only |
| Hyperparameter tuning | `GridSearchCV` · 5-fold CV · F1 scoring |
| Threshold selection | Precision-Recall curve → max F1 |

---

## 🏆 Results

| Metric | Result |
|---|---|
| AUC | **0.71** |

![ROC Curve](auc.png)

> The model correctly ranks a leaver above a stayer **71% of the time** — a reasonable
> result given that resignation decisions are often influenced by personal factors
> outside the dataset.

---

## 📦 Requirements
```
pandas
numpy
matplotlib
seaborn
scikit-learn
kagglehub

```
---

## 👤 Author

**Abdelhak Morhlia**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdelhak-morhlia-41366a396/)
