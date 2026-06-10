# Task_04-Loan_Default_Risk_with_Business_Cost_Optimization

## Project Title
Loan Default Risk with Business Cost Optimization

## Objective
The objective of this project is to predict the likelihood of loan default and optimize the classification decision threshold using business cost-benefit analysis. Instead of relying only on the default 0.50 threshold, this project finds the threshold that minimizes estimated lending business cost.

## Dataset Description
The project uses a Credit Risk / Loan Default dataset containing borrower demographic information, loan characteristics, credit history indicators, and loan status.

### Main Columns
- person_age
- person_income
- person_home_ownership
- person_emp_length
- loan_intent
- loan_grade
- loan_amnt
- loan_int_rate
- loan_status
- loan_percent_income
- cb_person_default_on_file
- cb_person_cred_hist_length

### Target Variable
- loan_status
  - 1 = Loan default / high-risk borrower
  - 0 = Non-default / low-risk borrower

## Tools and Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- CatBoost
- Jupyter Notebook

## Project Workflow
1. Problem statement and business objective
2. Dataset loading and initial inspection
3. Data cleaning and preprocessing
4. Missing value handling
5. Outlier and unrealistic value treatment
6. Exploratory Data Analysis
7. Feature engineering
8. Train-test split with stratification
9. Logistic Regression modeling
10. CatBoost Classifier modeling
11. Model evaluation and comparison
12. Business cost definition
13. Threshold optimization
14. Risk scoring
15. Feature importance analysis
16. Final business insights and recommendations

## Models Trained
### Logistic Regression
A baseline interpretable classification model trained using a Scikit-learn pipeline with numerical scaling and categorical one-hot encoding.

### CatBoost Classifier
A gradient boosting model trained with native categorical feature handling. CatBoost is suitable for structured tabular datasets and credit risk modeling.

## Evaluation Metrics
The models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Average Precision
- Confusion Matrix
- Classification Report
- ROC Curve
- Precision-Recall Curve

## Business Cost Optimization Approach
The following business cost assumptions were used:
- False Negative cost = 10,000
- False Positive cost = 1,000

For each threshold from 0.01 to 0.99, predictions were recalculated and total cost was computed as:

```python
total_cost = (FP * false_positive_cost) + (FN * false_negative_cost)
```

The threshold with the lowest total cost was selected as the optimized threshold.

## Key Results
- Best model based on ROC-AUC: CatBoost Classifier
- ROC-AUC: 0.9341
- Optimized threshold: 0.23
- Business cost at threshold 0.50: 3,462,000
- Business cost at optimized threshold: 2,713,000
- Cost reduction: 749,000
- Cost reduction percentage: 21.63%

## Final Findings
The optimized threshold produced a better business decision rule than the default 0.50 threshold. Since false negatives are much more expensive in lending, threshold optimization helps reduce the number of risky borrowers incorrectly classified as safe.

Important risk factors identified by the CatBoost model include:
loan_percent_income, loan_grade, person_home_ownership, person_income, income_to_loan_ratio, loan_intent, person_emp_length

## Business Recommendations
- Use the optimized threshold instead of the default 0.50 threshold.
- Prioritize minimizing false negatives because defaulted loans are expensive.
- Use predicted probabilities as risk scores for approval, rejection, or manual review decisions.
- High-risk applications should receive stricter review.
- Medium-risk customers can be manually reviewed or offered adjusted loan terms.
- Low-risk customers can be approved faster.
- Use feature importance to understand major risk drivers and improve lending policy.

## How to Run the Notebook
1. Clone this repository.
2. Place the dataset file `credit_risk_dataset.csv` in the project folder.
3. Open the Jupyter Notebook.
4. Install required libraries if needed:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn catboost
```

5. Run all notebook cells from top to bottom.

## Repository Structure
```text
Task_04-Loan_Default_Risk_with_Business_Cost_Optimization/
│
├── Loan_Default_Risk_with_Business_Cost_Optimization.ipynb
├── credit_risk_dataset.csv
├── README.md
└── requirements.txt
```
