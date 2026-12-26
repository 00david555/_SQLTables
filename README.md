# SQL Joins and Subqueries Lab

## Project Overview

This project explores relational database querying using SQLite and Python. It focuses on extracting, filtering, joining, and aggregating data from a relational database using SQL.

The analysis uses the Classic Models database to investigate employee performance, customer relationships, office distribution, payments, and product sales.

## Project Objectives

- Retrieve and filter records using SQL queries.
- Combine related tables using different types of JOINs.
- Identify records with missing relationships.
- Perform aggregations using COUNT(), SUM(), and AVG().
- Apply GROUP BY and HAVING to summarize data.
- Use DISTINCT to identify unique customers.
- Implement subqueries to solve complex business questions.

## Database Structure

The database contains eight main tables:

- Employees
- Offices
- Customers
- Orders
- OrderDetails
- Products
- ProductLines
- Payments

## Key Concepts Covered

| SQL Concept | Application |
|---|---|
| SELECT and WHERE | Retrieving specific records |
| INNER JOIN | Combining matching records |
| LEFT JOIN | Identifying missing relationships |
| ORDER BY | Sorting query results |
| GROUP BY | Grouping records |
| COUNT(), SUM(), AVG() | Aggregate calculations |
| HAVING | Filtering aggregated results |
| DISTINCT | Counting unique customers |
| Subqueries | Solving multi-table business questions |
| CAST() | Handling data types during sorting |

## Tools and Technologies

- Python
- SQLite
- SQL
- Pandas
- Jupyter Notebook
- PyCharm
- Git and GitHub

## Project Files

- `SQLJoinsSubQueriesLab.ipynb` – Notebook containing the SQL exercises and analysis.
- `data.sqlite` – SQLite database.
- `ERD.png` – Entity Relationship Diagram illustrating the database structure.
- `.gitignore` – Excludes unnecessary project and environment files.

## Getting Started

1. Clone this repository.
2. Open the project in PyCharm or Jupyter Notebook.
3. Ensure Python and Pandas are installed.
4. Open `SQLJoinsSubQueriesLab.ipynb`.
5. Run the notebook cells to explore the SQL exercises.

Install Pandas if necessary:

```bash
pip install pandas
```

SQLite support is included in Python through the built-in `sqlite3` module.

## Learning Outcomes

Through this project, I developed practical experience working with relational databases, writing multi-table SQL queries, performing data aggregation, and answering business-oriented questions using structured data.

---

**Author:** David Baraka

**Project:** SQL Joins and Subqueries Lab
