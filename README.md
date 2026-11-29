# SQL - CRUD Operations

A beginner project about working with SQL (Structured Query Language) and the relational model, which together form the foundation of most modern data systems.

## Description

This repository contains SQL practice for operations on a single table, allowing you to focus on how SQL works before dealing with relationships between tables. The project covers core SQL concepts that are portable across most relational databases.

## Requirements

- Understand the relational model: tables, rows, and columns
- Write SQL queries using standard syntax
- Perform CRUD operations: `INSERT`, `SELECT`, `UPDATE`, and `DELETE`
- Filter data using `WHERE`
- Select specific columns
- Sort results using `ORDER BY`
- Limit results using `LIMIT`
- Use aggregate functions: `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX`
- Group data using `GROUP BY`
- Interpret query results correctly

## Files

| File | Purpose |
|---|---|
| `sql_crud/0-create_table.sql` | Creates a simple table that stores information about books. |
| `sql_crud/1-insert_data.sql | Inserts the five required book records. |

## How to Use

1. Open a terminal in the repository.
2. Go to the `sql_crud` directory.
3. Run the SQL file with SQLite:

```bash
sqlite3 my_database.db< 0-create_table.sql
sqlite3 my_database.db < 1-insert_data.sql
``` 


## Author

- Jose A. Diaz Rivera