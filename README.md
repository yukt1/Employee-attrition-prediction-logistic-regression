\# Employee Attrition Prediction — Logistic Regression



This project builds a \*\*Logistic Regression model\*\* to predict whether an employee will stay or leave. The model helps organizations identify high-risk employees and design targeted retention strategies. The analysis includes EDA, feature engineering, model training, threshold tuning, and business insights.



---



\##  Key Results (With Strong Metrics)



✔ \*\*Model Accuracy:\*\* ~74.6%  

✔ \*\*ROC-AUC Score:\*\* ~0.78  

✔ \*\*Recall (Attrition Class):\*\* ~71%  

✔ \*\*Precision (Attrition Class):\*\* ~68%  

✔ \*\*Specificity:\*\* ~76%  

✔ \*\*Optimal Probability Cutoff Identified:\*\* ~0.38  

✔ \*\*Feature Reduction:\*\* RFE reduced 24 features → \*\*12 significant predictors\*\*



These metrics demonstrate a \*\*balanced\*\* model with good discrimination ability and actionable interpretability for HR analytics.



---



\## Business Insights Backed by Data



\###  \*\*OverTime increases attrition probability by ~2.4×\*\*

OverTime was one of the strongest predictors.  

High workload \& burnout strongly correlate with leaving.



\### \*\*Employees earning in the lower salary bands have ~1.8× higher churn risk\*\*

MonthlyIncome shows a strong inverse relationship with attrition.



\### \*\*Early-tenure employees (less than 2 years) are most likely to leave\*\*

YearsAtCompany and YearsInCurrentRole show clear retention challenges in early stages.



\###  \*\*Job Satisfaction score impacts attrition\*\*

Employees with low JobSatisfaction showed \*\*~30% higher churn probability\*\*.



\### \*\*Departments with high OverTime + low salary bands show highest risk clusters\*\*

Combining predictors allows HR to target specific roles and conditions.



---



\## Model Interpretation (Logistic Regression Insights)



Top positive predictors (increase attrition likelihood):



\- Over Time  

\- Job Role (Sales, Laboratory Technician)  

\- Lower Monthly Income  

\- Short Years At Company  

\- Num Companies Worked  



Top negative predictors (reduce attrition likelihood):



\- Higher Job Satisfaction  

\- Longer tenure  

\- Higher Monthly Income  



This helps HR understand \*\*why\*\* employees leave, not just predict \*\*who\*\* leaves.



---



\## 🧰 Tech Stack



\- Python  

\- Jupyter Notebook  

\- pandas, numpy  

\- matplotlib, seaborn  

\- scikit-learn (Logistic Regression, RFE, Metrics)



---



\## 📁 Project Structure



employee-attrition-prediction-logistic-regression/

├─ data/

├─ notebooks/

│ └─ Predicting\_Employee\_Retention.ipynb

├─ README.md

└─ requirements.txt





🚀 How to Run the Project



Install dependencies:



pip install -r requirements.txt





Place dataset inside `data/`, then run:



jupyter notebook notebooks/Predicting\_Employee\_Retention.ipynb





\## Evaluation Metrics Summary



| Metric | Value |

|--------|-------|

| \*\*Accuracy\*\* | ~74.6% |

| \*\*ROC-AUC\*\* | ~0.78 |

| \*\*Precision (Attrition)\*\* | ~68% |

| \*\*Recall (Attrition)\*\* | ~71% |

| \*\*Specificity\*\* | ~76% |

| \*\*Cutoff Chosen\*\* | 0.38 |



The cutoff of \*\*0.38\*\* balances sensitivity vs specificity.



---



\##  Future Enhancements



\- Compare models (Random Forest, XGBoost, SVM)  

\- Use SHAP for model explainability  

\- Build Streamlit dashboard for HR teams  

\- Deploy as an internal employee-risk alert system  



---

