Credit Card Customer & Transaction Dashboard – Power BI
Problem Statement

A leading financial institution wanted to analyze its credit card customer performance, transactions, and revenue trends to improve customer engagement and portfolio profitability.
The goal was to build a centralized Business Intelligence dashboard to monitor key KPIs such as revenue, transactions, customer demographics, and credit card performance across regions.

Task

My task was to design and develop an interactive Power BI dashboard to:

Track revenue, transaction amount, and interest earned over time.

Segment customers based on age group, income level, and card category.

Identify top-performing regions and credit card types.

Compare week-over-week (WoW) performance metrics and year-to-date (YTD) insights.

Provide a clear and actionable view for stakeholders to make data-driven decisions.

Action

To achieve this, I followed a structured analytics approach:

1. Requirement Gathering

Understood stakeholder expectations — focused on revenue analysis, customer segmentation, card performance, and regional contribution.

2. Data Understanding & Preparation

Datasets used:

cust_detail (Customer Demographics and Income)

cc_detail (Credit Card Transactions and Revenue Metrics)

Cleaned and validated data for accuracy and consistency.

Created relationships between datasets using Customer ID as the key field.

3. Data Modeling

Developed a star schema model in Power BI with clear dimension and fact tables.
Added calculated columns and measures using DAX for segmentation and performance tracking.

Key DAX Queries:
-- Age Group Segmentation
AgeGroup = SWITCH(
    TRUE(),
    'public cust_detail'[customer_age] < 30, "20-30",
    'public cust_detail'[customer_age] >= 30 && 'public cust_detail'[customer_age] < 40, "30-40",
    'public cust_detail'[customer_age] >= 40 && 'public cust_detail'[customer_age] < 50, "40-50",
    'public cust_detail'[customer_age] >= 50 && 'public cust_detail'[customer_age] < 60, "50-60",
    'public cust_detail'[customer_age] >= 60, "60+",
    "unknown"
)

-- Income Group Segmentation
IncomeGroup = SWITCH(
    TRUE(),
    'public cust_detail'[income] < 35000, "Low",
    'public cust_detail'[income] >= 35000 && 'public cust_detail'[income] < 70000, "Med",
    'public cust_detail'[income] >= 70000, "High",
    "unknown"
)

-- Week Number
week_num2 = WEEKNUM('public cc_detail'[week_start_date])

-- Revenue Calculation
Revenue = 'public cc_detail'[annual_fees] + 'public cc_detail'[total_trans_amt] + 'public cc_detail'[interest_earned]

-- Current & Previous Week Revenue
Current_week_Revenue =
CALCULATE(
    SUM('public cc_detail'[Revenue]),
    FILTER(
        ALL('public cc_detail'),
        'public cc_detail'[week_num2] = MAX('public cc_detail'[week_num2])
    )
)

Previous_week_Revenue =
CALCULATE(
    SUM('public cc_detail'[Revenue]),
    FILTER(
        ALL('public cc_detail'),
        'public cc_detail'[week_num2] = MAX('public cc_detail'[week_num2]) - 1
    )
)

4. Dashboard Development

Designed an interactive Power BI dashboard with the following visuals:

KPIs: Revenue, Transaction Volume, Interest Earned, Customer Count

Donut Charts: Age and Income Distribution

Bar/Column Charts: Revenue by Card Type and Region

Line Chart: Weekly Revenue Trends (WoW Comparison)

Geo Map: Regional Contribution (TX, NY, CA, etc.)

Slicers: Card Type, Gender, Income Group, Age Group

The dashboard ensures easy filtering, trend analysis, and comparison across different dimensions.

Project Insights
Week-over-Week (WoW) Change

Revenue increased by 28.8%

Total Transaction Amount & Count increased by xx% and xx% respectively

Customer count increased by xx%

Year-to-Date (YTD) Overview

Overall Revenue: 57M

Total Interest: 8M

Total Transaction Amount: 46M

Male Customers: 31M revenue contribution

Female Customers: 26M revenue contribution

Blue & Silver Cards: 93% of total transactions

Top States: TX, NY, and CA contributing 68%

Activation Rate: 57.5%

Delinquent Rate: 6.06%

Result
<img width="1178" height="669" alt="image" src="https://github.com/user-attachments/assets/4cca4476-9919-4bca-91d3-a801203a3819" />
<img width="1166" height="677" alt="image" src="https://github.com/user-attachments/assets/edac0f60-6f02-491d-97d7-09cae181eb48" />



The final dashboard provided business teams with:

A unified view of credit card portfolio performance

Clear identification of high-value customer segments

Data-backed insights for optimizing marketing and retention strategies

Improved reporting efficiency through automation and reusable DAX measures
