🛒 Blinkit Sales Exploratory Data Analysis (EDA)
Author: Avisek Mallick

Tech Stack: PostgreSQL, pgAdmin 4

Domain: Quick-Commerce, Business Intelligence, Sales Strategy

📌 Project Overview
This project presents a comprehensive Exploratory Data Analysis (EDA) of Blinkit's sales operations, executed entirely within a PostgreSQL environment. The primary objective is to evaluate operational efficiency, product category performance, and customer purchasing behaviors within the quick-commerce sector. By leveraging advanced SQL querying, data validation, and hypothesis testing, raw transactional data was transformed into strategic, actionable business insights.

📊 Dataset Schema
The analysis is based on a transactional dataset containing 20 records with the following structure:
order_id, product_name, category, price, quantity, total_sales, delivery_time_mins, customer_rating, city, payment_method.

🚀 Key Business Insights Discovered
Based on the 10 core business questions analyzed via SQL, here are the major findings:

1. The "Volume vs. Value" Divide
Revenue Driver: The Health category dominates total revenue (₹2,274), driven by high-ticket items like MuscleBlaze Whey Protein.

Volume Driver: The Snacks category sees the most frequent orders (7 out of 20), with Happy Happy Biscuits being the absolute top-selling product by quantity (19 units sold).

2. Payment Gateway Dynamics
Most Popular: UPI is the most widely adopted payment method, accounting for over 50% of total transactions (11 orders).

Purchasing Power: Despite lower transaction volume, Card payments drive 64.42% of total revenue. The Average Order Value (AOV) for Card users is ₹469.00, which is more than 3x higher than Cash (₹141.67) and 4x higher than UPI (₹102.64).

3. Geographical Performance
Highest Revenue: Mumbai is the most lucrative market in this dataset, contributing ₹2,609 to the total revenue.

Fastest Delivery: Delhi boasts the highest delivery efficiency with an impressive average delivery time of just 8.8 minutes, compared to Mumbai's 14.0 minutes.

4. An Interesting Rating Anomaly
Counter-intuitively, orders that took the longest to deliver (> 15 minutes) received the highest average customer rating (4.75). This suggests that longer delivery times might correlate with larger, high-value bulk orders (like Staples and Health products), where customers are inherently more tolerant of slightly longer wait times compared to quick snack cravings.

💻 SQL Techniques Utilized
Aggregate Functions: SUM(), AVG(), COUNT(), MIN(), MAX()

Data Type Casting: ::numeric for precise financial rounding.

Conditional Logic: CASE WHEN statements for categorizing delivery speeds.

Subqueries: Used for dynamic filtering (e.g., identifying "Whale" orders that are 50% above the average order value).

Grouping & Sorting: GROUP BY and ORDER BY to rank category and geographical performance.

📂 Repository Structure
Blinkit_sales.csv: The raw dataset used for the analysis.

Blinkit_EDA.sql: The complete SQL script containing table creation and all 10 analytical queries.

Blinkit_Sales_Data_Analysis.pdf/docx: The final presentation and documentation of the SQL queries and their respective outputs.
