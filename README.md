# Customer Churn Analysis

This is my first data analysis project. I wanted to find out which telecom customers are most likely to leave, and what the company could do about it.

## The question
Why do customers leave (churn), and who is most at risk?

## The data
Telco Customer Churn dataset from Kaggle. It has 7,043 customers and 21 columns (contract type, tenure, internet service, payment method, charges, and whether they left). 26.5% of the customers left.

## What I did
1. **Cleaned the data.** The `TotalCharges` column was stored as text because 11 rows were blank. All 11 customers had tenure 0, meaning they were new and hadn't been billed yet, so I filled those with 0.
2. **Compared churn rates** between groups (contract type, internet service, payment method, senior citizens).
3. **Ran a chi-square test** to check that the contract result wasn't just chance (p < 0.001, so it isn't).
4. **Built a logistic regression model** to see which factors matter most when everything is considered together.

## What I found
| Group | Churn rate |
|---|---|
| Month-to-month contract | 42.7% |
| One-year contract | 11.3% |
| Two-year contract | 2.8% |
| Fiber optic internet | 41.9% |
| DSL internet | 19.0% |
| Electronic check payment | 45.3% |
| Senior citizens | 41.7% |
| Non-senior customers | 23.6% |

- Customers on month-to-month contracts leave far more than those on two-year contracts.
- Fiber optic customers leave at more than double the rate of DSL customers.
- Electronic check users have the highest churn of any payment method.
- In my model, longer tenure and two-year contracts lowered the odds of leaving the most. Fiber optic raised them the most.

## How good is the model?
- ROC-AUC: 0.84
- It catches 78% of customers who actually leave (recall).
- When it says a customer will leave, it is right about half the time (precision 0.50).

I cared more about recall, because missing a customer who is about to leave is worse than giving an offer to someone who would have stayed anyway.

## What the company could do
- Offer discounts to move month-to-month customers onto yearly contracts.
- Give new customers extra support in their first months, since people with short tenure leave the most.
- Look at fiber optic pricing and service quality.
- Encourage automatic payments instead of electronic checks.

## Mistakes I made and what I learned
- My first model had thousands of columns because `TotalCharges` was still text. I fixed it by cleaning the column first and rebuilding the model. I learned that the order you run notebook cells in really matters.
- The model gave a warning that it hadn't converged. I fixed it by scaling the number columns (tenure, monthly charges, total charges).
- Accuracy alone is misleading here, because always guessing "stays" would already be right about 73% of the time. That's why I looked at recall and precision.

## Limitations
- The data is a single snapshot in time.
- There is no cost data, so I can't say which retention offer is worth the money.
- Tenure, monthly charges and total charges are related to each other, so their individual effects are hard to read.
- These are patterns, not proof of what causes customers to leave.

## Tools
Python, pandas, seaborn, matplotlib, scipy, scikit-learn, Kaggle Notebooks.
