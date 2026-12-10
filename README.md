# SQL Fundamentals: Querying the Northwind Database

Five SQL queries against the classic **Northwind** trading-company database (SQLite), run from Python with `sqlite3` and `pandas.read_sql`.

| # | Business question | SQL concepts |
|---|---|---|
| 1 | Show the full product catalogue | `SELECT *` |
| 2 | Which products are discontinued? | `WHERE` |
| 3 | Which active products are out of stock? → *Gorgonzola Telino* | `WHERE … AND …` |
| 4 | What are the 5 most expensive products? → led by *Côte de Blaye* (\$263.50) | `ORDER BY … DESC`, `LIMIT` |
| 5 | Which shipper has charged over \$1,000 freight on an order? → *Federal Shipping* | `JOIN`, table aliases, quoting the reserved word `"Order"`, `DISTINCT` |

## Files
- `sql_checkpoint.ipynb`: the queries and their outputs
- `Northwind.sqlite`: the database ([ERD](https://curriculum-content.s3.amazonaws.com/data-science/images/Northwind_ERD.png))

## Run it

```bash
pip install pandas
jupyter notebook sql_checkpoint.ipynb
```

*Moringa School / Flatiron School SQL checkpoint (auto-graded with CodeGrade).*
