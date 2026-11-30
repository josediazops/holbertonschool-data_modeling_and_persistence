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
| `sql_crud/1-insert_data.sql` | Inserts the five required book records. |
| `sql_crud/2-select_all.sql` | Retrive all the data from a table exactly as it is stored. |
| `sql_crud/3-select_columns.sql` | Retrives partial information from the table. |
| `4-filter_by_genre.sql 4-filter_by_price.sql 4-filter_with_and.sql 4-filter_with_or.sql` | Contains a larger version of the table, rows and more diverse data. |
| `5-update_by_id.sql 5-update_by_condition.sql 5-update_with_and.sql` | Modifying existing data using the update statement. |
| `6-delete_by_id.sql 6-delete_by_condition.sql 6-delete_with_and.sql` | Removes rows from a table using the delete statement. |
| `7-order_by_price_asc.sql 7-order_by_year_desc.sql 7-limit_results.sql 7-order_and_limit.sql` | Ordering and limiting results |
| `8-count_books.sql 8-average_price.sql 8-max_stock.sql 8-total_stock.sql 8-min_price.sql` | Aggregate functions in one single sql query. |


## How to Use

1. Open a terminal in the repository.
2. Go to the `sql_crud` directory.
3. Run the SQL file with SQLite:

```bash
sqlite3 my_database.db < 0-create_table.sql
sqlite3 my_database.db < 1-insert_data.sql
sqlite3 my_database.db < 2-select_all.sql
sqlite3 my_database.db < 3-select_columns.sql
sqlite3 my_database.db < 4-filter_by_genre.sql
sqlite3 my_database.db < 4-filter_by_price.sql
sqlite3 my_database.db < 4-filter_with_and.sql
sqlite3 my_database.db < 4-filter_with_or.sql
sqlite3 my_database.db < 5-update_by_id.sql
sqlite3 my_database.db < 5-update_by_condition.sql
sqlite3 my_database.db < 5-update_with_and.sql
sqlite3 my_database.db < 6-delete_by_id.sql
sqlite3 my_database.db < 6-dekete_by_condition.sql
sqlite3 my_database.db < 6-delete_with_and.sql
sqlite3 my_database.db < 7-order_by_price_asc.sql
sqlite3 my_database.db < 7-order_by_year_desc.sql
sqlite3 my_database.db < 7-limit_result.sql
sqlite3 my_database.db < 7-order_and_limit.sql
sqlite3 my_database.db < 8-count_books.sql
sqlite3 my_database.db < 8-average_price.sql
sqlite3 my_database.db < 8-max_stock.sql
sqlite3 my_database.db < 8-total_stock.sql
sqlite3 my_database.db < 8-min_price.sql
``` 


## Author

- Jose A. Diaz Rivera