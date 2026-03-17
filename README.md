# EasyVisa – Visa Approval Prediction

**Type:** Ensemble Classification  
**Tools:** Python, scikit-learn, Pandas, NumPy

## Problem
Employers sponsoring US work visas had no reliable way to assess approval likelihood before committing to the application process, creating costly uncertainty in hiring decisions.

## Approach
Trained ensemble classification models (bagging and boosting) on 25,480 historical visa applications. Performed feature engineering on education level, job experience, continent, region of employment, and prevailing wage. Evaluated models on held-out test data and extracted feature importances to identify key approval drivers.

## Results
- Model accuracy: **75–78%** on held-out test data
- Top features: education level, job experience, continent of origin

## Key Findings
| Feature | Impact |
|---------|--------|
| Doctorate | 87.2% certification rate |
| Master's | 78.6% certification rate |
| Has job experience | 74.5% certification rate |
| No job experience | 56.1% certification rate |
| High school only | 34.0% certification rate |

- Europe had the highest continent-level certification rate at 79.2%
- Midwest region had the highest approval rate by employment region at 75.5%
- Asia accounted for 66.2% of all applications

## Recommendations
- Prioritize candidates with advanced degrees — strongest single predictor of approval
- Highlight job experience explicitly in all applications
- Midwest job placements have the best approval outcomes by region

## Files
| File | Description |
|------|-------------|
| `EasyVisa.ipynb` | Full modeling notebook |
| `EasyVisa.csv` | Raw dataset |
