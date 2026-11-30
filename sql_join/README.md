# SQL - JOIN

Practice with combining data from multiple tables using SQL joins.

## Description

This directory contains queries that connect related tables through a foreign key:

- `books`: `id`, `title`, `author_id`, `price`
- `authors`: `id`, `name`, `country`

Each book has an `author_id` that refers to `authors.id` (one-to-many).

## Files

| File | Purpose |
|---|---|
| `1-books-with-authors.sql` | Returns each book title with its author name, using `INNER JOIN ... ON`, ordered by title ascending. |

## How to Use

```bash
sqlite3 your_database.db < 1-books-with-authors.sql
```