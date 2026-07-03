# 🎵 Music Store Business Analysis (SQL)

## 📌 Project Overview
This project analyzes a digital music store's database (the Chinook dataset) using PostgreSQL to extract actionable business insights regarding sales performance, customer demographics, and track popularity.

## 🛠️ Tech Stack & Skills Used
* **Database:** PostgreSQL
* **SQL Concepts:** Joins, Grouping & Aggregations (`SUM`, `COUNT`), Filtering (`WHERE`), and Sorting.

---

## 📊 Business Questions & Solutions

### 1. Senior-most Employee Based on Job Title
**Objective:** Find the longest-serving or highest-ranking employee to understand the organizational structure.

```sql
SELECT * FROM employee 
ORDER BY levels DESC 
LIMIT 1;
```
### 2. Countries with the Most Invoices
**Objective:** Identify the top geographic markets to help allocate marketing budgets.

```SQL
SELECT COUNT(*) AS invoice_count, billing_country 
FROM invoice 
GROUP BY billing_country 
ORDER BY invoice_count DESC;

```
### 3. Cities with the Highest Invoice Totals
**Objective:** Determine which promotional events or local music launches should target which cities.

```SQL
SELECT SUM(total) AS invoice_total, billing_city 
FROM invoice 
GROUP BY billing_city 
ORDER BY invoice_total DESC;

```
### 4. Best Customer (Highest Total Spend)
**Objective:** Find the customer who has spent the most money to target them for a loyalty program.

```SQL
SELECT customer.customer_id, customer.first_name, customer.last_name, SUM(invoice.total) AS total_spent
FROM customer
JOIN invoice ON customer.customer_id = invoice.customer_id
GROUP BY customer.customer_id
ORDER BY total_spent DESC
LIMIT 1;

```
