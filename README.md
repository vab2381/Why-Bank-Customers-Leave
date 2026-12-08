# Why Retail Banking Customers Leave

[Русская версия](README_RU.md) · [**Full analysis in Russian**](bank_customer_churn_analysis_RU.ipynb) · [English notebook overview](bank_customer_churn_analysis_EN.ipynb)

## Business objective

The study profiles customer churn and identifies segments with higher observed attrition. It combines two sources and checks that their fields can be aligned and compared. Each observation represents a customer, and the churn label records observed status in the source data.

## Findings

The sample covers **10,000 customers**, of whom about **20%** are labeled as churned. The notebook compares churn by age, region, balance, loyalty participation, and product count. Approximately **36%** of records lack a balance value. Results based on balance therefore depend on which customers are represented in that slice.

| Question | Analysis |
| --- | --- |
| Who is represented? | Age, gender, cities, activity, and product count |
| How do the groups differ? | Churn rates by category and numerical distributions |
| Which fields need particular care? | Balance missingness and a concentration of credit ratings at the upper bound |

The notebooks include original saved results. Selected outputs that expose individual records or private environment details are omitted.

![Customer churn and feature associations](results.png)

## Data and evaluation design

One table contains customer attributes and the other contains banking records. Before the join, the analysis checks customer keys, field names and types, and exact duplicates. Categories and binary indicators are prepared for analysis. Balance missingness is examined separately across groups. Filling missing balances with zero would combine unknown values with observed zero balances. For bounded features, the analysis considers distribution shape alongside averages.

## Analyses performed

1. **Overall customer profile.** The study compares distributions of product count, credit rating, balance, and demographic features. Discrete variables with few possible values are examined separately from continuous measures.
2. **Churned and retained customer profiles.** Churn rates are compared by city, age, and product segment. For continuous variables, the study examines overlap and shifts between the groups.
3. **Feature associations.** PhiK is used with mixed feature types. The resulting associations help prioritize hypotheses, including how product usage relates to the differences between customer profiles.

## Interpretation

Follow-up should consider segment size along with churn rate. A large rate in a small segment may represent fewer departures than a moderate rate in a large segment. Evaluating a retention intervention would require pre-churn attributes, a later observation period, and an independent effect measurement. Source data are excluded.

**Tools.** pandas, Matplotlib, seaborn, and PhiK.

## Project materials

- [English notebook overview](bank_customer_churn_analysis_EN.ipynb)
