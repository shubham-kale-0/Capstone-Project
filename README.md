# Capstone-Project

# E-Commerce Sales Analysis using SQL

## Project Overview

This project focuses on analyzing an e-commerce database using SQL to understand sales performance, customer purchasing behavior, product performance, and order trends.

A relational database was designed using five interconnected tables: Customers, Products, Orders, Order Items, and Payments.

SQL queries were developed to extract business insights by analyzing revenue, customer spending, product sales, and order cancellations.

## Business Objectives

The project aims to answer the following business questions:

1. What is the total amount of recorded payments?
2. Which products generate the highest revenue?
3. Who are the top customers based on total spending?
4. Which products have the highest sales quantities?
5. How many orders have been cancelled?

## Database Schema

The database consists of five tables:

| Table | Description |
|---|---|
| customers | Stores customer details, city, email, and signup date. |
| products | Contains product names, categories, prices, and stock information. |
| orders | Stores order dates, customer references, and order statuses. |
| order_items | Contains products and quantities associated with each order. |
| payments | Stores payment amounts, payment modes, and payment dates. |

### Table Relationships

- One customer can place multiple orders.
- Each order belongs to a customer.
- One order can contain multiple order items.
- Each order item references a product.
- An order can have associated payment records.

Primary keys and foreign keys are used to establish relationships between tables.

## SQL Concepts and Techniques

The project demonstrates the following SQL concepts:

- Database and table creation
- Primary Keys and Foreign Keys
- INSERT statements
- INNER JOIN
- Aggregate Functions (SUM, COUNT)
- GROUP BY
- ORDER BY
- Filtering with WHERE
- Business-oriented data analysis

## Analysis Performed

### 1. Total Revenue

Calculated the total amount recorded in the payments table using the SUM() aggregate function.

### 2. Revenue by Product

Analyzed product-wise gross sales value by multiplying product prices by quantities sold, considering delivered orders.

### 3. Top Customers by Spending

Identified customers with the highest recorded payment amounts by joining the customers, orders, and payments tables.

### 4. Best-Selling Products

Analyzed product sales quantities to identify the products with the highest number of units sold.

### 5. Cancelled Orders

Calculated the total number of cancelled orders to examine order cancellation activity.

## Technologies Used

- **MySQL** – Relational database management and querying
- **SQL** – Database creation, data manipulation, and analysis

## Project Structure

```text
Capstone-Project/
│
├── queries.sql
└── README.md
```

## How to Run the Project

1. Install MySQL Server and MySQL Workbench.
2. Clone this repository:

```bash
git clone https://github.com/shubham-kale-0/Capstone-Project.git
```

3. Navigate to the project directory.
4. Open `queries.sql` in MySQL Workbench.
5. Execute the SQL script to create the database tables, insert sample records, and run the analytical queries.

## Conclusion

This project demonstrates the application of SQL in building and querying a relational database for e-commerce sales analysis.

By working with multiple interconnected tables, the project explores customer spending, product performance, recorded payments, and order cancellations.

It provides practical experience in relational database design, joining multiple tables, aggregating data, and translating business questions into SQL queries.

---

**Author:** Shubham Kale

**GitHub:** [shubham-kale-0](https://github.com/shubham-kale-0)
