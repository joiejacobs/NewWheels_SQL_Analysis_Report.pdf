# New Wheels: Sales Decline & Customer Churn Analysis (SQLite)

**Course:** Introduction to SQL, UT Austin Data Science & Generative AI certificate

## Business Problem
New-Wheels sales dropped steadily over the past year. Critical online reviews and ratings coupled with fewer new customers every quarter. The company's data was disorganized and stored in rarely used flat files.

## Objective
Use SQLite to answer leadership's business questions, then turn the results into visualizations, insights and recommendations for the Quarterly Business Report.

## What I Did
- Fetched and filtered data to answer targeted business questions
- Aggregated sales and customer data to track quarterly trends
- Used window functions and subqueries for trend and comparison analysis
- Combined data from several tables with SQL joins
- Applied built-in functions and DML to prepare data for analysis
- Turned query results into visualizations for a leadership report

## Key Insights
- Biggest drop: net revenue fell 32% from Q2 to Q3, the largest quarterly decline. It fell 27% from Q1 to Q2 and 3.5% from Q3 to Q4.
- Customer satisfaction collapsed: ratings shifted from mostly "good" and "very good" in Q1 and Q2 to mostly "bad" and "very bad" in Q3 and Q4. Only 21.5% of feedback was positive overall, with an average rating of 3.14.
- Shipping, not discounts: discounts didn't explain the revenue drop. Shipping times grew every quarter, to an average of about 98 days, which likely drove the bad ratings.

## Recommendations
- Logistics audit, should be able to root out any problems happening with shipping partners or internal company processes that may be causing delays
- Focus inventory on the top vehicle makers. This will ensure New Wheels has the most popular cars in stock and customers are satisfied with their purchases.
- Offer trade in deals to former customers to try to appease them and possibly get them to spend more money on a car that they may have preferred over their original purchase.

## Skills & Tools
MySQL · Data Aggregation · Window Functions · Subqueries · SQL Joins · Built-in Functions · Data Manipulation Language (DML) · Data Filtering

## How to Run
1. Import `data/new_wheels_dumpfile.sql` into MySQL 8 (for example, with MySQL Workbench: Server > Data Import).
2. Open `new_wheels_dumpfile.sql` and run the queries against the `vehdb` database.
