# Sales Database SQL Project

## Overview

This project demonstrates the creation and analysis of a **Sales Management Database** using **MySQL**. It includes database creation, table design, sample sales data insertion, and various SQL queries used for business reporting and data analysis.

The project is designed for students, beginners, and SQL enthusiasts who want to practice **database management**, **data aggregation**, **conditional logic**, and **query optimization techniques**.

---

## Features

* Database Creation (`SalesDB`)
* Table Creation (`Sales`)
* Sample Sales Data Insertion
* Aggregate Functions

  * SUM()
  * AVG()
  * COUNT()
  * MIN()
  * MAX()
* GROUP BY Operations
* HAVING Clause Filtering
* CASE Statements for Data Classification
* Pattern Matching using LIKE
* Business-Oriented Reporting Queries

---

## Database Schema

### Sales Table

| Column Name  | Data Type     | Description                   |
| ------------ | ------------- | ----------------------------- |
| OrderID      | INT           | Unique Order ID (Primary Key) |
| CustomerName | VARCHAR(50)   | Customer Name                 |
| ProductName  | VARCHAR(50)   | Product Purchased             |
| Category     | VARCHAR(30)   | Product Category              |
| Quantity     | INT           | Quantity Sold                 |
| UnitPrice    | DECIMAL(10,2) | Price per Unit                |
| SalesAmount  | DECIMAL(10,2) | Total Sale Value              |
| SalesDate    | DATE          | Date of Sale                  |
| City         | VARCHAR(50)   | Customer City                 |
| SalesPerson  | VARCHAR(50)   | Sales Representative          |

---

## Topics Covered

### 1. Aggregate Functions

Used to perform calculations on groups of records.

Examples:

* Total Revenue by Category
* Total Sales by City
* Total Quantity Sold by Product
* Average Sales by Salesperson

### 2. GROUP BY Clause

Groups records based on specific columns for summary reports.

Example:

```sql
SELECT Category,
       SUM(SalesAmount) AS Total_Revenue
FROM Sales
GROUP BY Category;
```

---

### 3. HAVING Clause

Filters grouped results based on aggregate values.

Example:

```sql
SELECT Category,
       SUM(SalesAmount) AS Total_Revenue
FROM Sales
GROUP BY Category
HAVING SUM(SalesAmount) > 200000;
```

---

### 4. CASE Statements

Used for conditional classification and reporting.

Example:

```sql
SELECT OrderID,
       CustomerName,
       SalesAmount,
       CASE
           WHEN SalesAmount >= 50000 THEN 'High Sales'
           WHEN SalesAmount BETWEEN 20000 AND 49999 THEN 'Medium Sales'
           ELSE 'Low Sales'
       END AS Sales_Category
FROM Sales;
```

---

### 5. Pattern Matching with LIKE

Used to search for specific text patterns.

Examples:

```sql
SELECT *
FROM Sales
WHERE CustomerName LIKE 'A%';
```

```sql
SELECT *
FROM Sales
WHERE ProductName LIKE '%top%';
```

```sql
SELECT *
FROM Sales
WHERE SalesPerson LIKE '%a';
```

---

## SQL Queries Included

### Aggregate Analysis

* Total revenue by category
* Total sales by city
* Total quantity sold by product
* Average sales by salesperson

### HAVING Clause Queries

* Categories with revenue greater than ₹200,000
* Cities with sales exceeding ₹150,000
* Salespersons generating revenue above ₹250,000
* Products with quantity sold greater than 5 units
* Categories with average sales above ₹40,000

### CASE Statement Queries

* Sales classification
* Product classification
* Customer classification

### LIKE Operator Queries

* Customers starting with 'A'
* Products containing 'top'
* Salespersons ending with 'a'

---

## Learning Outcomes

After completing this project, you will understand:

* Database Creation and Management
* Table Design and Data Types
* Data Insertion Techniques
* Aggregate Functions
* GROUP BY and HAVING Clauses
* CASE Statements
* Pattern Matching with LIKE
* Business Data Analysis using SQL
* Writing Real-World Reporting Queries

---

## Technologies Used

* MySQL
* SQL

---

## How to Run

1. Open MySQL Workbench or any MySQL-compatible client.
2. Create a new SQL script.
3. Copy and paste the provided SQL code.
4. Execute the script.
5. Run the individual queries to view the results.

---

## Project Purpose

This project serves as a practical SQL learning resource that demonstrates how businesses can use SQL queries to analyze sales data, generate reports, identify trends, and make data-driven decisions.
