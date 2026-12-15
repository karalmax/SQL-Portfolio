# SQL-Portfolio

# Database Creation & Table Relationships

## 📌 Project Overview
Today, I worked on creating a relational database using **MySQL**. I created a database named `sql_practice` and designed multiple related tables to simulate a real-world sales management system.

This project focuses on database creation, table relationships, primary keys, foreign keys, and inserting sample records for SQL practice.

## 🛠️ Technologies Used
- MySQL
- MySQL Workbench
- SQL

## 🗄️ Database Structure

**Database Name:** `sql_practice`

I created the following 6 tables:

| Table Name | Description |
|---|---|
| `customers` | Stores customer details and locations |
| `employees` | Stores employee and manager information |
| `products` | Stores product names, categories, and prices |
| `orders` | Stores order details, dates, and status |
| `order_items` | Stores product quantities and order prices |

## 🔗 Table Relationships

- Customers → Orders (One-to-Many)
- Employees → Orders (One-to-Many)
- Orders → Order Items (One-to-Many)
- Products → Order Items (One-to-Many)
- Employees → Employees (Self-referencing manager relationship)

## 📊 Sample Data

| Table | Records |
|---|---:|
| Customers | 6 |
| Employees | 5 |
| Products | 5 |
| Orders | 8 |
| Order Items | 12 |
| **Total** | **36** |

## 🎯 Concepts Practiced

- `CREATE DATABASE`
- `USE`
- `CREATE TABLE`
- `INSERT INTO`
- `PRIMARY KEY`
- `FOREIGN KEY`
- Relational Database Design
- Table Relationships
- Self-Referencing Relationships

## 💡 Learning Outcome

Through this practice, I learned how to build a relational database from scratch, connect multiple tables using primary and foreign keys, and insert sample records for real-world SQL analysis.

## 🚀 What's Next?

- Practice INNER JOIN
- Practice LEFT JOIN and RIGHT JOIN
- Aggregate functions (`SUM`, `COUNT`, `AVG`)
- GROUP BY and HAVING
- Real-world business analysis queries

---

**Learning Journey:** Data Analyst Roadmap  
**Day:** 9 / 84  
**Status:** Completed ✅

#SQL #MySQL #DataAnalytics #SQLPractice #DataAnalyst #DatabaseManagement
