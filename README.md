# hr-attrition-prediction
Week 4 internship task: Employee attrition prediction using HR metrics and machine learning in Python (simulated data).
Includes data preprocessing, Logistic Regression, Decision Tree and Random Forest models, evaluation charts, trained model, Word and HTML reports, and Power BI data files.

# Employee Attrition Prediction using HR Analytics

Week 4 Task: HR Metrics & Predictive Analytics

## Objective
Predict which employees are at risk of leaving and identify the HR factors associated with attrition.

## Dataset
Simulated data of 2,000 employees (random seed 42) with 35.4% attrition. It includes department, age, tenure, monthly income, overtime, job satisfaction, work-life balance, performance rating, commute distance, promotion history, training hours and recruitment source.

## Methodology
1. Median imputation for missing values
2. Feature scaling and one-hot encoding
3. Stratified 80/20 train-test split
4. Models: Logistic Regression, Decision Tree, Random Forest
5. Hyperparameter tuning with GridSearchCV (5-fold cross-validation)
6. Decision threshold tuning (0.32)

## Model Comparison

| Model | CV ROC-AUC | Test ROC-AUC |
|---|---|---|
| Logistic Regression | 0.808 | 0.825 |
| Random Forest | 0.788 | 0.794 |
| Decision Tree | 0.720 | 0.702 |

## Final Model: Logistic Regression (test set)

| Metric | Score |
|---|---|
| Accuracy | 74.0% |
| Precision | 59.3% |
| Recall | 85.2% |
| F1 Score | 0.699 |
| ROC-AUC | 0.825 |

## Visualizations
![ROC Curve](outputs/02_roc.png)
![Confusion Matrix](outputs/03_confusion.png)
![Feature Importance](outputs/05_importance.png)

## Key Factors
Job satisfaction, years at company and work-life balance were the most influential features.

## Project Structure
- `hr_attrition.py` - preprocessing, training and evaluation
- `build_reports.py` - generates the Word and HTML reports
- `data/` - dataset
- `outputs/` - charts and results
- `model/` - trained model
- `powerbi/` - Power BI data files and guide

## How to Run
```bash
pip install -r requirements.txt
python hr_attrition.py
python build_reports.py
```

Note: `build_reports.py` overwrites `README.md`.

## Tools Used
Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, python-docx

## Limitations
The data is simulated, so the results do not represent a real organization. The data was generated with a logistic function, which favours Logistic Regression. Validation and fairness checks on real data are needed before any practical use.
