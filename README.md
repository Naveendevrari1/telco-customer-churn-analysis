# Telco Customer Churn Analysis

**Question:** Who is leaving, why, and whom should we try to keep first?

**Data:** 7,043 customers in California, one quarter, 50 columns.

## Key findings
- Churn is 26.5% (1,869 customers).
- Month-to-month customers churn at 45.8%, against 10.7% (one year) and 2.5% (two year). They account for about 87% of the monthly charges lost.
- Customers in their first 12 months churn at 47.4%.
- Fiber Optic churn is 40.7%.
- Competitors are the largest churn category (841 of 1,869).

## Recommendations (test these, they are associations and not proven causes)
1. Offer month-to-month customers an incentive to move to a one-year plan.
2. Improve onboarding in the first year.
3. Compare Fiber Optic devices, speed and price with competitors.
4. Train support staff, since attitude is a common reason.
5. Trial bundled tech support with an A/B test.

## Model
Logistic regression: test ROC-AUC 0.90. At a 0.35 threshold it finds 78% of churners with 62% precision. The threshold was compared on the test set, so treat these two figures as optimistic.

## Planned Dashboard
KPI cards (customers, churn %, monthly charges lost), churn by contract, tenure and internet type, and churn reasons.

## Skills Used
Python, Pandas, NumPy, SQL (SQLite), Matplotlib, chi-square test and Cramer's V, logistic regression with scikit-learn, cross-validation, avoiding data leakage.

## Dataset
Telco customer churn data (telco.csv, not included). Source: ADD DOWNLOAD LINK

## Run
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter, then run all cells in telco_churn_analysis.ipynb with telco.csv in the same folder.

## Limitations
One quarter and one state only. Offer and support effects may be mixed with tenure and contract type. The model treats everyone not churned as staying, including 454 who had just joined.


![Churn overview](churn_overview.png)
