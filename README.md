# IBM HR Analytics — Employee Attrition Analysis

## Project Overview

A full exploratory analysis and logistic regression model built on IBM HR Analytics Attrition dataset to understand why employees leave and to predict who is at risk.
________________

## Dataset

- Source: IBM HR Analytics Attrition Dataset — Kaggle
- Size: 1,470 employees × 35 features
- Target variable: Attrition (Yes / No)
- Class balance: 83.9% stayed, 16.1% left

________________

## Project Structure
`
ibm_hr_analysis.ipynb   ← main notebook (EDA + model)
README.md               ← this file
`
___________________
---

## Key KPIs

| Metric | Value |
|---|---|
| Attrition Rate | 16.12% |
| Average Monthly Income | $6,502 |
| Average Age | 36.9 years |
| Average Years at Company | 7.0 years |
| Average Job Satisfaction | 2.73 |
| Average Work-Life Balance | 2.76 / 4 |

--
__________________

## EDA — Key Findings

### Who is leaving?

   - Sales Representatives have the highest attrition rate (~40%), followed by Laboratory Technicians (~24%) and HR (~23%)
   - Sales is the most affected department (~20.6%), followed by Human Resources (~19%)
   - Younger employees (20–30) are significantly more likely to leave
   - Single employees leave at a higher rate than married or divorced ones

### Why are they leaving?

   - Employees working overtime leave at ~30.5% vs ~10% for non-overtime workers — the single strongest signal
   - Employees with no stock options leave at 24.4% vs 9.4% for those with level 1 — even basic equity matters
   - Poor work-life balance (score 1) shows ~31% attrition, sharply higher than all other scores
   - Low job involvement (level 1) is the strongest satisfaction-related driver at 33.7% attrition
   - Employees farther from home (21+ miles) leave at 22.1% vs 13.8% for those within 5 miles

### How long before they leave?
   - Leavers average 5.1 years at the company vs 7.5 years for stayers
   - Most leavers quit within the first 0–3 years
   - Employees with less than 3 years with their current manager are far more likely to leave

### Compensation

   - Leavers have a significantly lower median monthly income than stayers
   - ~25% of Laboratory Technicians who left were underpaid relative to the median
   - Percent salary hike alone is not a strong predictor of attrition

_______________

## Feature Engineering

    Three interaction features were created to capture non-linear behavioral signals:
```
df['Income_Per_Age']     = df['MonthlyIncome'] / (df['Age'] + 1)
df['Total_Satisfaction'] = df['EnvironmentSatisfaction'] + df['JobSatisfaction']
df['Commute_Strain']     = df['DistanceFromHome'] / (df['MonthlyIncome'] + 1)

```
_________________
---

## Model

| step | detail |
|---|---|
| Algortithm | Logistic Regression |
| Class | imbalanceclass_weight='balanced' |
| Hyperparameter tuning | GridSearchCV (5-fold CV, F1 scoring) |
| Threshold selection | Optimised via Precision-Recall curve (max F1) |
| Scaling | StandardScaler |


--
_____________

## Results

| Metric | Result |
|---|---|
| AUC | 0.71 |

____________

## Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
kagglehub

```
________________

## 👤 Author

Abdelhak Morhlia

## 📫 Contact Me
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdelhak-morhlia-41366a396/)
_____________________________

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
