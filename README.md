# Credit-Card-Customer-Transaction-Analytics
# Project Background
This project focuses on analysing customer demographics, credit card usage, transaction performance, and credit risk for a business operating in the financial services industry.

From a Data Analyst's perspective, the objective is to evaluate customer behaviour, monitor credit card performance, identify transaction trends, and assess potential credit risks. The analysis uses customer and credit card transaction data to generate insights that can support business decisions, improve customer engagement, and strengthen portfolio management.

Insights and recommendations are provided on the following key areas:

• Category 1: Revenue & Financial Performance – Analysing total revenue, interest earned, annual fees, card category performance, and weekly revenue trends.

• Category 2: Customer Demographics & Segmentation – Evaluating customer profiles based on age, gender, income, occupation, education, marital status, and geographic distribution.

• Category 3: Transaction & Spending Behaviour – Examining transaction amounts, transaction volume, quarterly performance, expenditure types, and payment methods.

• Category 4: Customer Activation & Credit Risk Analysis – Monitoring 30 day customer activation, delinquent accounts, and weekly revenue performance to identify potential business risks and improvement opportunities.

The SQL queries used for data preparation, table creation, data inspection, data refresh for Power BI reporting, and analysis of key business questions can be found here: 

[Credit Card Customer & Transaction Analytics
.sql](https://github.com/user-attachments/files/35563151/Credit.Card.Customer.Transaction.Analytics.1.sql)

An interactive Power BI dashboard developed to monitor key performance indicators, analyse customer demographics, explore credit card transaction trends, and track weekly business performance can be found here: Credit Card Customer & Transaction Analytics.

[Credit Card Customer & Transaction Analytics Dashboard](https://github.com/YOUR_USERNAME/YOUR_REPOSITORY/blob/main/Credit%20Card%20Customer%20%26%20Transaction%20Analytics.pbix)

# Data Structure & Initial Checks

The database consists of two main tables, cc_detail and customer_detail, containing a total of 20,586 records across both tables.

A description of each table is as follows:

cc_detail (10,293 records): Contains credit card information, including card category, annual fees, customer acquisition cost, credit limits, transaction amounts, transaction volume, revolving balances, interest earned, and delinquency status.

customer_detail (10,293 records): Contains customer demographic and profile information, including age, gender, income, education level, marital status, occupation, location, and customer satisfaction score.

Both tables share the Client_Num column, which is used to associate customer information with credit card transaction records.

Initial data inspection was performed using SQL queries to examine table structures and retrieve records for further analysis.

# Executive Summary
Overview of Findings

The analysis shows that the credit card business generated approximately 57M in revenue and 8M in interest earnings, with Blue cards contributing the highest revenue. Customer analysis highlights differences in revenue contribution across demographic, income, and occupational segments, while overall customer satisfaction stands at 3.19. Weekly performance analysis shows a 28.8% revenue increase in Week 53, with 57.46% of customers activated within 30 days and 6.06% of accounts identified as delinquent.

Dashboard Visualization

The following three Power BI dashboard pages provide a visual overview of the analysis:

1. Credit Card Customer & Transaction Analytics
<img width="1430" height="798" alt="Screenshot 2026-11-29 204738" src="https://github.com/user-attachments/assets/9af5ea2c-5df0-457f-9a3b-2d69bc3c40b3" />

2. Credit Card Customer Report
<img width="1427" height="792" alt="Screenshot 2026-11-29 203526" src="https://github.com/user-attachments/assets/c46dd748-322d-465c-8faf-de6050702a75" />

3. Weekly Report Analysis
<img width="1057" height="785" alt="Screenshot 2026-11-29 203858" src="https://github.com/user-attachments/assets/37ce49b2-37d6-4fbe-b345-bd870d584cd7" />

# Insights Deep Dive

Category 1: Revenue & Financial Performance

• Blue Card Revenue Contribution: Blue credit cards generated approximately 47.19M in revenue, making them the largest revenue contributor among the four card categories. Silver, Gold, and Platinum contributed approximately 5.66M, 2.53M, and 1.14M, respectively.

• Interest Earnings: Total interest earned reached approximately 7.98M. Blue cards contributed approximately 6.61M, representing the largest share of interest income.

• Annual Fee Contribution: Total annual fees amounted to approximately 3.00M, with Blue cards contributing approximately 2.73M. This indicates that the Blue card category accounts for most of the annual fee revenue.

• Quarterly Revenue Trends: Revenue remained relatively stable throughout 2023, with approximately 14M generated in each quarter. Q4 recorded the highest revenue contribution among the four quarters.

Category 2: Customer Demographics & Segmentation

• Gender Based Revenue: Male customers contributed approximately 31M in revenue, compared with 26M from female customers, indicating a higher revenue contribution from male customers.

• Age Group Analysis: Customers aged 40-50 generated the highest revenue, contributing approximately 25M, followed by customers aged 50–60 with approximately 19M.

• Income Based Segmentation: High income customers contributed approximately 30M in revenue, followed by medium income customers at 16M and lowincome customers at 11M. This highlights the importance of high-income customers to overall revenue.

• Occupation & Education Analysis: Businessmen contributed the highest revenue among occupational groups, at approximately 18M. Graduate customers generated the highest revenue among education groups, at approximately 23M.

Category 3: Transaction & Spending Behaviour

• Expenditure Type Analysis: Bills generated the highest revenue at approximately 14M, followed by Entertainment and Fuel at approximately 10M each. Grocery contributed approximately 9M, Food 8M, and Travel 6M.

• Quarterly Transaction Volume: Transaction volume increased from approximately 163K in Q1 to 173K in Q4. This indicates an increase in transaction activity towards the end of the year.

• Payment Method Analysis: Swipe transactions generated the highest revenue, followed by Chip and Online transactions. This highlights the importance of traditional card payments in overall customer spending.

Transaction Performance: The dashboard reports approximately 46M in transaction volume and 667K in transaction count, providing an overview of overall credit card usage and transaction activity.

 Category 4: Customer Activation & Credit Risk Analysis

• Customer Activation Rate: Approximately 57.46% of customers activated their credit cards within 30 days, while 42.54% were not activated within this period. This highlights an opportunity to improve customer onboarding and activation strategies.

• Delinquent Accounts: Approximately 6.06% of accounts were classified as delinquent, compared with 93.94% non-delinquent accounts. Monitoring delinquency can help identify potential credit risks.

• Weekly Revenue Performance: Week 53 generated revenue of 12,01,600 compared with 9,33,137 in Week 52, representing a 28.8% increase. Week 52 had previously recorded a 12.8% decline, showing fluctuations in weekly revenue.

• Customer Satisfaction: The overall Customer Satisfaction Score was 3.19. This provides a baseline for evaluating customer experience and identifying opportunities to improve satisfaction and retention.

# Recommendations
Based on the insights and findings above, we recommend that the Management, Finance, Marketing, and Risk Management teams consider the following actions:

• Blue credit cards contributed the largest share of revenue, interest earnings, and annual fees. **Focus on retaining existing Blue card customers while exploring opportunities to increase revenue contribution from Silver, Gold, and Platinum card categories.

• High income customers and customers aged 40–50 generated the highest revenue contributions. **Develop targeted marketing campaigns and personalised credit card offerings to strengthen customer engagement and attract valuable customer segments.

• Bills, Entertainment, and Fuel were the leading expenditure categories by revenue. **Use customer spending patterns to identify opportunities for relevant offers, cashback programmes, and merchant partnerships.

• Approximately 42.54% of customers did not activate their credit cards within 30 days, while 6.06% of accounts were delinquent. **Improve customer onboarding through activation reminders and monitor delinquent accounts through regular credit risk assessments.

• Weekly revenue increased by 28.8% in Week 53, while customer satisfaction averaged 3.19.

• Monitor weekly revenue fluctuations and customer satisfaction trends to identify performance improvement opportunities and strengthen customer retention

# Tools & Technologies

• SQL & PostgreSQL: Data querying and analysis.

• Power BI: Dashboard development and visualization.

• Power Query: Data cleaning and transformation.

• DAX: Measures and KPI calculations.

• CSV: Source datasets.
