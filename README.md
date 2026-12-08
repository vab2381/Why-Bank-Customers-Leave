# Bank customer churn analysis

[Русская версия](README_RU.md) · [Full Russian notebook](bank_customer_churn_analysis_RU.ipynb) · [English overview](bank_customer_churn_analysis_EN.ipynb)

## Business problem

Identify customer segments with elevated churn so the retention team can decide where to investigate and test offers.

## Analytical formulation

Exploratory analysis at the customer level. Compare segment-level churn rates and numeric distributions, then use PhiK to assess associations across mixed types. The project does not train a predictive model.

## Data and preparation

Two tables link banking products and customer characteristics for 10,000 clients in Yaroslavl, Rybinsk, and Rostov Veliky. The notebook validates keys, types, and duplicates. Around 36% of client balances are missing. Missingness is treated as a separate group, and balance amounts are compared among clients with recorded values.

## Analysis

1. Profiled the customer base by geography, age, activity, and product use.
2. Compared churn by city, gender, age, loyalty participation, and number of products.
3. Compared distributions of balance, estimated income, and credit score. Checked the ceiling concentration in credit scores and measured associations with PhiK.

## Results

About 20% of the sample churned.

| Comparison | Churn rate |
| --- | --- |
| Rostov Veliky and the other cities | approximately 32–33% vs 16% |
| One vs two products | 27% vs 8% |
| No loyalty participation vs participation | 27% vs 14% |
| Recorded vs missing balance | 24% vs 14% |

Observed balance and income amounts separated the groups weakly. Product count and loyalty participation show substantial differences in churn rates in this sample.

![Customer characteristics associated with churn](results.png)

## Practical conclusions and reproduction

Pair each segment rate with its headcount and number of lost customers. Check whether the differences persist in a later period and use a controlled test to estimate the effect of a retention offer. Reuse the notebook with two customer-keyed tables, a consistent churn definition, and comparable product fields. The analysis uses pandas, Matplotlib, seaborn, and PhiK.
