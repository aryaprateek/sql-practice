# sql-practice

My SQL, Pandas and statistics practice for analytics interviews, worked on one small, deliberately tricky dataset. It holds visual SQL and statistics courses that start from zero, daily practice scripts, two running practice guides with every solution and pitfall, and the same problems re-solved in Pandas.

## What's in the repo

| Folder / file | What it is |
| --- | --- |
| [`SQL from Zero/`](SQL%20from%20Zero/) | A visual course that teaches SQL from the basics, one PDF deck per topic. **Start here if you're new to SQL.** |
| [`Stats from Zero/`](Stats%20from%20Zero/) | A visual course that teaches statistics for analytics from the basics, one PDF deck per topic, levelled basic → intermediate → advanced |
| [`SQL/00_setup_joinspractice.sql`](SQL/00_setup_joinspractice.sql) | Creates the JoinsPractice practice database (SQL Server) |
| [`SQL/Day1…Day4_SQL_Practice.sql`](SQL/) | Daily practice scripts: joins (Day 1), window functions (Days 2–3), CTE decomposition and gaps-and-islands (Day 4) |
| [`SQL/SQL Practice Guide.md`](SQL/SQL%20Practice%20Guide.md) | Every SQL practice question, session by session, with a worked solution and the common pitfalls |
| [`pandas/`](pandas/) | The same data as CSV files, two Pandas notebooks (Day 5, Day 6) and the Python Practice Guide |

## The SQL from Zero course

Short decks that explain each idea in plain words first, then show it on the practice data, and end with practice questions and an answers slide. Two parts so far: **NULLs** and **CASE Expressions**, with more being added. The [folder's README](SQL%20from%20Zero/README.md) lists every deck and how to work through them.

## The Stats from Zero course

The same approach for statistics, worked on the six salaries in the practice data: mean and median, spread and standard deviation, standard error, confidence intervals and the t-distribution, then p-values and A/B testing. Each deck climbs from basic to intermediate to advanced, and nothing is assumed. The [folder's README](Stats%20from%20Zero/README.md) lists the decks.

## SQL practice

The [SQL Practice Guide](SQL/SQL%20Practice%20Guide.md) is the main reference: 59 questions across joins, window functions, CTEs, gaps and islands, timed mixed problems and basics such as NULL handling. Each has the expected row count, a clean solution, and the mistakes that are easy to make. A quick-reference traps list sits at the top, and analytics case questions ("a metric moved, why?") at the end.

The `Day…_SQL_Practice.sql` scripts are my own working files from each session.

## Pandas practice

The [`pandas/`](pandas/) folder repeats the work in Python:

- **`Day5_Pandas_I.ipynb`**: filtering, GROUP BY with `groupby`, and joins with `merge`, mapped from SQL.
- **`Day6_pandas_II.ipynb`**: `pivot_table`, group-wise ranking, `shift` (LAG/LEAD), `cumsum` and rolling windows, and `np.where`/`np.select` for CASE WHEN.
- **`Python Practice Guide.md`**: each Pandas question with its solution, a SQL-to-Pandas map and a traps cheat sheet.
- **CSV files**: `employees_raw.csv`, `departments.csv`, `sales.csv`, `quarters.csv`, `salary_bands.csv` and `logins.csv`, the same data as the database.

## Setup

**SQL:** run [`SQL/00_setup_joinspractice.sql`](SQL/00_setup_joinspractice.sql) in SQL Server (SSMS or Azure Data Studio). It's safe to re-run. For the gaps-and-islands questions, also add the `logins` table:

```sql
USE JoinsPractice;
DROP TABLE IF EXISTS dbo.logins;
CREATE TABLE dbo.logins (
    emp_id     INT  NOT NULL,
    login_date DATE NOT NULL
);
INSERT INTO dbo.logins VALUES
(1,'2026-10-01'),(1,'2026-10-02'),(1,'2026-10-03'),
(1,'2026-10-05'),(1,'2026-10-06'),(1,'2026-10-09'),
(2,'2026-10-01'),(2,'2026-10-02'),(2,'2026-10-04');
```

**Pandas:** open the notebooks in Jupyter with the CSV files in the same folder (`pip install pandas numpy` if needed).

## The practice data

The tables are tiny on purpose, with traps built in:

- **employees** (6 rows): Divya's department is NULL, Arjun's department 50 doesn't exist, and Asha has no manager.
- **departments** (4 rows): Marketing and HR have no employees.
- **sales** (4 rows): only Analytics and Finance have sales; Analytics has two sales in Q1.
- **salary_bands**, **quarters**, **src_txn** and **tgt_txn** (the target has a duplicate and a mismatched amount), **logins** (login streaks with gaps).

## How to practise

Predict before you run. For each question, write down what one output row means and how many rows you expect, then run the query and compare row by row. Most mistakes show up as a wrong row count.
