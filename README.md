# FUTURE_DS_02
Customer retention and churn analysis using Python: who leaves, why, and what can improve retention. Data Science & Analytics internship task at Future Interns.
# Customer Retention and Churn Analysis

Task 2 of my Data Science & Analytics internship at Future Interns. I analyzed telecom customer data to find who leaves, what is linked to churn, and what could improve retention.

## Dataset
[Telco Customer Churn on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn): 7,043 customers and 21 columns. There were no duplicate customers. 11 blank `TotalCharges` values belonged to customers with zero tenure and were filled with 0.

## Tools
Python, pandas, Matplotlib, Jupyter Notebook

## Findings

**Overall churn rate: 26.5%** (1,869 of 7,043 customers)

### Contract type
Month-to-month customers churn at 42.7%, compared with 11.3% on one-year and 2.8% on two-year contracts.

![Churn by contract](churn_by_contract.png)

### Tenure
Customers in their first year churn at 47.4%. Those with 49 to 72 months churn at 9.5%.

![Churn by tenure](churn_by_tenure.png)

### Service, payment and price
Fiber optic customers churn at 41.9% and Electronic check users at 45.3%. Churned customers also had higher average monthly charges (74.4 vs 61.3).

![Churn by payment method](churn_by_payment.png)

These are associations and do not prove what causes churn.

## Recommendations
1. Test an offer that moves month-to-month customers to longer contracts.
2. Focus retention effort on the first 12 months.
3. Investigate service quality and pricing for Fiber optic plans.
4. Test a small incentive for switching to automatic payment.

## Files
- `churn_analysis.ipynb`: full analysis with code and insights

## Author
Ajay Lodha
CIN: FIT/DEC26/DS24996
