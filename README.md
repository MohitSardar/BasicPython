### 🔍 Attrition Prediction (Logistic Regression)

A simple logistic regression model was trained to predict employee attrition using features such as Age, Monthly Income, Years at Company, and Job Level.

Due to the dataset being highly imbalanced (only 16% attrition), the model predicts the majority class ("No Attrition") most of the time. This results in low recall for the "Yes" class, which is expected.

- ROC AUC Score: **0.665**
- Model Coefficients:
  - Age → lower attrition with age
  - BasicSalary → slightly lower attrition with higher salary
  - YearsAtCompany → employees stay longer tend to leave less
  - JobLevel → higher job level strongly reduces attrition
![Dashboard Overview](./outputs/figures/headcount_by_department.png)
![Attrition Rate](./outputs/figures/attrition_rate_by_dept.png)

