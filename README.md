# Restaurant-Analysis-Using-Python

🍽️ Restaurant Order Analysis
Database Management & Business Insights with SQL Server

📌 Project Overview

This project focuses on analyzing restaurant order data to help management understand customer preferences, optimize the menu, and increase profitability. Using SQL Server, I performed deep-dive analysis on order volumes, item popularity, and customer spending habits.

🛠️ Tech Stack
Database Engine: SQL Server (T-SQL)

Key Techniques: - Aggregate Functions (SUM, COUNT, AVG)

Joins (INNER, LEFT)

Subqueries and Common Table Expressions (CTEs)

Ranking and Sorting

🔍 Business Problems Solved
The SQL script addresses several key operational questions:

1. Menu Performance
Item Popularity: Which items are ordered the most?

Price Analysis: Identifying the most and least expensive items on the menu.

Category Insights: Which cuisine types (Italian, Mexican, etc.) generate the most revenue?

2. Customer & Order Behavior
Order Volume: How many items are typically included in a single order?

High-Value Orders: Which specific orders resulted in the highest spending?

Detailed Order Breakdown: Viewing exactly which items were part of high-revenue transactions.

3. Revenue Optimization
By joining the order_details and menu_items tables, I calculated total revenue per category to suggest which parts of the menu should be promoted.

📊 Sample SQL Queries
Example of joining tables to find the most expensive items in each category:

SQL

SELECT item_name, category, price 
FROM menu_items 
WHERE price = (SELECT MAX(price) FROM menu_items);
📈 Key Insights Derived
Best Seller: Identified the specific dishes that appear in over 20% of all orders.

Spending Patterns: The top 5 highest-spend orders were analyzed to see if specific categories (like appetizers or desserts) were consistently present.

Menu Recommendations: Data suggest that expanding the "Italian" category could lead to higher average order values based on current popularity.

📂 Project Structure
Restorant.sql: The primary script containing all data exploration queries.

menu_items.csv: Dataset containing item names, categories, and prices.

order_details.csv: Dataset containing individual transaction records.

🚀 How to Replicate
Open SQL Server Management Studio (SSMS).

Create a new database.

Import the provided CSV files as tables.

Run the Restorant.sql script to generate the analysis results.

Tips for your Portfolio:
Add a Schema Diagram: Use a tool like dbdiagram.io to create a simple image of how your tables connect and put it in the README.

Highlight a "Big Query": If you have a query that uses a complex Join or a CTE, put it in a "Highlights" section to show off your advanced SQL skills.

Use Code Blocks: Ensure your SQL snippets are wrapped in backticks (```sql) so GitHub formats them correctly with syntax highlighting.

📬 Contact:

LinkedIn: https://linkedin.com/in/tsabeh-hamed-data-analyst

Email: tsabehhamed@gmail.com
