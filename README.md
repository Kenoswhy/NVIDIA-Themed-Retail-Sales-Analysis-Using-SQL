# NVIDIA-Themed Retail Sales Analysis Using SQL

## Project Overview
This project analyzes a synthetic NVIDIA-themed retail sales dataset using SQL. The goal was to practice working with multiple related tables, joins, aggregations, grouping, and business-focused analysis.

The project explores:
- total revenue and units sold
- top products by revenue and units sold
- revenue by category
- revenue by region
- top customers by spending and order count
- customer segment performance
- repeat customers
- average order value
- monthly sales trends

This was my second SQL portfolio project and my first project using a multi-table relational database structure.

---

## Dataset
This project uses **synthetic practice data** across four related tables:

- `customers`
- `products`
- `orders`
- `order_items`

### Table Structure

#### `customers`
- `customer_id`
- `customer_name`
- `segment`
- other customer-related fields

#### `products`
- `product_id`
- `product_name`
- `category`

#### `orders`
- `order_id`
- `customer_id`
- `order_date`
- `region`

#### `order_items`
- `order_item_id`
- `order_id`
- `product_id`
- `quantity`
- `unit_price`
- `gross_sales`

---

## Relationship Between Tables
This project uses a relational structure:

- `customers.customer_id` → `orders.customer_id`
- `orders.order_id` → `order_items.order_id`
- `products.product_id` → `order_items.product_id`

This allowed me to practice joining multiple tables to answer business questions.

---

## Questions Answered
This project used SQL to answer the following questions:

1. What is the total revenue?
2. How many total units were sold?
3. Which products generated the most revenue?
4. Which products sold the most units?
5. Which product categories generated the most revenue?
6. What is the average unit price by category?
7. Which regions generated the most revenue?
8. Which regions had the most orders?
9. Which customers spent the most?
10. Which customers placed the most orders?
11. What is the average order value?
12. What was monthly revenue?
13. What was monthly order count?
14. Which categories performed best in each region?
15. Which customers were repeat customers?
16. How many customers were in each segment?
17. Which customer segments generated the most revenue?

---

## SQL Skills Demonstrated
This project demonstrates the following SQL skills:

- `SELECT`
- `JOIN`
- `GROUP BY`
- `ORDER BY`
- `COUNT()`
- `SUM()`
- `AVG()`
- `ROUND()`
- `HAVING`
- subqueries
- common table expressions (`WITH`)
- multi-table relational analysis
- date parsing and formatting for monthly trends

---

## Key Findings

### 1. Total revenue reached $617,247
The dataset generated **$617,247** in total gross sales across all orders.

### 2. Total units sold were 737
A total of **737 units** were sold across all products.

### 3. Workstation GPUs generated the most category revenue
The top-performing category by revenue was **Workstation GPU** with **$172,366**, followed by:
- **Training** with **$139,463**
- **Gaming GPU** with **$138,841**

This suggests that high-value enterprise and performance hardware drove most revenue.

### 4. The highest-revenue products were premium and enterprise-oriented
The top revenue-generating products were:
- **RTX 6000 Ada** — **$88,387**
- **RTX 5000 Ada** — **$83,979**
- **NVIDIA AI Workshop Seat** — **$77,940**
- **GeForce RTX 4090** — **$68,757**
- **CUDA Training Bundle** — **$61,523**

This shows that premium GPUs and training/service offerings contributed heavily to sales.

### 5. Lower-cost products led in units sold
The top products by units sold were:
- **GPU Backplate Kit** — **94 units**
- **NVIDIA Branded T-Shirt** — **93 units**
- **NVIDIA Branded Hoodie** — **81 units**
- **CUDA Training Bundle** — **77 units**

This suggests that lower-priced accessories and merchandise moved more volume, while premium hardware generated more revenue.

### 6. The South region led both revenue and order count
By region:
- **South** generated the highest revenue at **$191,521**
- **Northeast** followed with **$173,140**
- **West** followed with **$165,571**
- **Midwest** generated **$87,015**

The South also had the most orders:
- **South** — **59 orders**
- **West** — **36**
- **Midwest** — **25**
- **Northeast** — **20**

This indicates the South was the strongest-performing sales region in both sales volume and revenue.

### 7. Enterprise customers produced the most revenue
Revenue by customer segment:
- **Enterprise** — **$323,867**
- **Consumer** — **$154,061**
- **SMB** — **$85,776**
- **Education** — **$53,543**

Even though Enterprise had fewer customers than Consumer, it generated far more revenue.

### 8. Consumer was the largest segment by customer count
Customer count by segment:
- **Consumer** — **20 customers**
- **Enterprise** — **10**
- **SMB** — **7**
- **Education** — **3**

This shows that the largest segment by customer count was not the strongest by revenue.

### 9. Average order value was $4,408.91
The average order value was **$4,408.91**, which suggests the dataset included many high-value items and enterprise-oriented purchases.

### 10. Several customers were strong repeat buyers
Top repeat customers by order count included:
- **Reese White** — **8 orders**
- **Quinn Garcia** — **8 orders**
- **Parker White** — **7 orders**
- **Morgan Nguyen** — **6 orders**
- **Drew Martin** — **6 orders**
- **Avery Davis** — **6 orders**

This suggests that recurring customers contributed meaningfully to total sales activity.

### 11. Top spenders were not always the same as the most frequent buyers
Top customers by total spending included:
- **Reese White** — **$101,964**
- **Avery Brown** — **$54,176**
- **Morgan Thomas** — **$33,593**
- **Avery Davis** — **$31,602**

This shows that purchase frequency and purchase value are not always the same. Some customers placed fewer but higher-value orders.

### 12. Regional category performance varied
Examples of the top categories by region included:
- **Midwest** — Gaming GPU led
- **Northeast** — Workstation GPU led
- **South** — Gaming GPU led
- **West** — Workstation GPU led

This suggests that product preferences differed across regions, with some regions leaning more toward gaming products and others toward workstation or training products.

---

## Conclusion
This project used a multi-table SQL database to analyze synthetic NVIDIA-themed retail sales data. The analysis showed that premium hardware and enterprise-focused offerings drove the most revenue, while lower-cost accessories and merchandise led in unit sales. The South region performed best overall, and Enterprise customers generated the highest revenue despite Consumer being the largest segment by customer count. Overall, this project helped demonstrate how SQL can be used to analyze products, customers, sales performance, regional trends, and customer behavior in a realistic retail setting.

---

## Files
- `customers.csv` — customer data
- `products.csv` — product catalog
- `orders.csv` — order-level data
- `order_items.csv` — individual order line items
- `retail_sales_analysis.sqbpro` — SQL queries used in the analysis
- `README.md` — project summary and findings

---

## How to Run
1. Import the four CSV files into SQLite or DB Browser for SQLite.
2. Name the tables:
   - `customers`
   - `products`
   - `orders`
   - `order_items`
3. Run the queries in `analysis.sql`.
4. Review the outputs for product performance, regional sales, customer behavior, and segment analysis.
