# Orange-Telecom-Churn-Analysis

![](https://github.com/0xtonyandrew1/2345y/blob/main/orange%2022.jfif)

## INTRODUCTION

This is an analysis on Churn at orange telecom,


## OBJECTIVES

1. Correlation Analysis: What is the relationship between the frequency of customer service calls and the probability of a customer churning?
2. Threshold Identification: Is there a specific number of service calls (e.g., 3 or more) that serves as a "tipping point" for customer dissatisfaction?
3. Customer Behavior: Do churned customers exhibit a higher average call frequency compared to loyal customers?
4. Geographic Variation: Are there specific states or area codes where customer service call rates are significantly higher, indicating regional service issues?


## DATA PREPARATION

### Data Transformation (Power Query):
Data Typing: Ensure Churn and plan columns are converted to 'Yes/No' or 'True/False' format.
Calculated Columns: Create a Total Charge column (Total Day Charge + Total Eve Charge + Total Night Charge + Total Intl Charge).
Grouping: Create a "Call Frequency Bin" (e.g., 0-1 calls, 2-3 calls, 4+ calls) to simplify the Customer Service analysis. Use

### Data Modeling:
Since it is a single table, ensure measures are organized. Create a Measures table for Churn Rate, ARPU (Average Revenue Per User), and CS Call Average.


## KEY PERFORMANCE INDICATOR (KPI)

1. Churn Rate (%): The percentage of total customers who left Orange Telecom.
2. CS Sensitivity Index: Average number of service calls per churned customer vs. retained customer.
3. ARPC (Average Revenue Per Churner): The average revenue lost per customer who churns.
4. Plan Churn Ratio: Comparison of churn rates between International Plan holders and Non-holders.


## INSIGHT VISUALIZATION

![](https://github.com/0xtonyandrew1/2345y/blob/main/Telecum%20churn%20dashboard.jpg)


## FINDINGS

1. High call frequency customers are more likely to churn
2. Customer loyalty decreases as call frequency rises
3. Churn increases sharply after certain thresholds
4. High call-rate customers dominate geographically


## RECOMMENDATIONS

1. Investigate customers with high service call frequency
2. Create an early warning churn alert system
3. Improve customer support quality
4. Introduce retention incentives for high-risk customers
5. Analyze service issues across high-density locations


## DATASET
[DATA](https://drive.google.com/file/d/1cbo-gnQaqVNg7CUX_Qfuw9cWpxSBWwbx/view?usp=sharing)


## CONNECT WITH ME

[LINKEDIN](https://www.linkedin.com/in/anthony-azubuike-38601332b?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=ios_app)

[X](https://x.com/0xtonyandrew?s=21&t=0Os6mARkXjh3moDVOk7t8g)
