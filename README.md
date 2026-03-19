#  E-Commerce Customer Churn Analysis (SQL Project)
## Project Overview
Customer churn is a critical problem in e-commerce businesses. This project focuses on analyzing customer data using SQL to identify patterns, behaviors, and key factors contributing to customer churn.

The goal is to help businesses improve customer retention by generating data-driven insights.

##  Objectives
- Identify customers who are likely to churn
- Analyze customer behavior and transaction patterns
- Discover key factors influencing churn
- Provide actionable insights to reduce churn rate

## Tools & Technologies
- SQL (MySQL / PostgreSQL)
- Database Management Systems
- Data Cleaning & Transformation

## Dataset Description
The dataset includes:
- Customer Information (ID, demographics)
- Order History (purchase frequency, amount)
- Customer Activity (last purchase date, engagement)
- Churn Status (active / inactive customers)

## Key SQL Operations Performed
- Data Cleaning (handling NULL values, duplicates)
- Joins (INNER JOIN, LEFT JOIN)
- Aggregations (SUM, AVG, COUNT)
- Filtering using WHERE, HAVING
- Subqueries & CTEs

## Analysis & Insights
- Identified high-risk churn customers based on inactivity
- Found that customers with low purchase frequency are more likely to churn
- Customers with higher spending showed better retention
- Time gap between purchases is a major churn indicator


FROM orders
WHERE order_date < CURRENT_DATE - INTERVAL 6 MONTH;
