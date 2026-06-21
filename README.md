Financial Fraud Detection Analysis.

Tools: Python | Pandas | Scikit-learn | Matplotlib | Seaborn | Tableau  
Domain: Finance / Credit Card Fraud Detection  
Dataset: 284,807 real anonymized credit card transactions.

Project Overview
Analyzed a portfolio of 284,807 real credit card transactions to identify the behavioral and statistical patterns that distinguish fraudulent activity from legitimate spending.
Built a machine learning model that detects fraud with 81% recall, and an interactive Tableau dashboard presenting findings to a financial risk audience.

Business Questions Answered
1. What proportion of transactions are fraudulent?
2. Do fraudsters steal larger or smaller amounts than legitimate spenders?
3. What time of day does fraud peak?
4. Which anonymized transaction features most strongly predict fraud?
5. Can a machine learning model reliably detect fraud in unseen transactions?

Key Findings
- Only 0.17% of transactions are fraudulent (492 of 284,807) an extremely imbalanced dataset.
- Fraudulent transactions average $122.21 vs $88.29 for legitimate ones (38% higher)
- Peak fraud hour is 2:00 AM, with 57 confirmed cases.
- 73% of fraud occurs in transactions under $100 — consistent with "card testing," where fraudsters verify a stolen card works before attempting larger purchases.
- V14 and V17 are the strongest fraud-predicting variables.
- Random Forest model achieves 81% fraud recall and 92% precision on unseen transactions.

Machine Learning Model
A Random Forest Classifier was trained on 227,845 transactions and tested on 56,962 unseen transactions:

| Metric | Legitimate | Fraud |
|--------|-----------|-------|
| Precision | 100% | 92% |
| Recall | 100% | 81% |
| F1-Score | 100% | 86% |

Confusion Matrix Results: 79 frauds correctly caught, 19 missed, 7 false alarms out of 56,962 test transactions.

Dashboard Preview
![Fraud Detection Dashboard](fraud_dashboard.png)

Data Quality Note
During dashboard development, a data integrity discrepancy was discovered, investigated, and resolved: an initial chart suggested 57% of fraud occurred at exactly $0, but cross -verification in Python confirmed only 27 transactions were genuinely $0. 
The root cause was traced to a CSV type-detection issue in Tableau's import process and resolved using Tableau's native binning feature instead of a pre-categorized export column. 
This process is fully documented in the project files below.

Project Files
- `fraud_detection_analysis.ipynb` - Full Python analysis, Blocks 1–14.
- `fraud_dashboard.png` - Tableau dashboard screenshot.
- `Financial_Fraud_Detection_Analysis_HT_Olugbade.docx` - Executive project report.
- `Fraud_Detection_Python_Analysis_Block1_to_Block14.docx` - Full Python code documentation.
- `Fraud_Detection_Tableau_Dashboard_Documentation.docx` - Full Tableau build documentation.

Tools Used
- Python - Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn.
- Jupyter Notebook - Interactive development.
- Tableau - Interactive dashboard visualization.
- Random Forest Classifier -Machine learning fraud detection model.

Author
HT Olugbade - Data Analyst  
GitHub: [github.com/HT699](https://github.com/HT699)  
LinkedIn: [linkedin.com/in/ht-olugbade-0488313a2](https://linkedin.com/in/ht-olugbade-0488313a2)  
Email: olugbadeht@gmail.com
