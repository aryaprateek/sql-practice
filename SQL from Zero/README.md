# SQL from Zero

A series of short visual decks that teach SQL from the very basics, one topic per deck. Every example runs on the same small practice database, **JoinsPractice** (SQL Server), so you can check each answer row by row.

## The decks

| Part | Deck | What you'll learn |
| --- | --- | --- |
| 1 | [NULLs](01%20-%20NULLs.pdf) | What NULL is · TRUE, FALSE and UNKNOWN · NULL in WHERE, NOT IN, joins, COUNT, GROUP BY and ORDER BY · COALESCE, ISNULL, NULLIF |
| 2 | [CASE Expressions](02%20-%20CASE%20Expressions.pdf) | Searched and simple CASE · why WHEN order matters · CASE and NULL · CASE inside SUM and COUNT · CASE in ORDER BY · rules that cause errors |

New parts are added as the series grows. Go in order: each part builds on the one before it.

## How each deck works

1. **Definition first.** Every idea starts with a "What is it?" slide in plain words.
2. **Then a picture.** The next slide works the idea out on the JoinsPractice tables, row by row.
3. **Recap.** One slide that sums up the whole topic.
4. **Practice.** Questions to answer before you run anything: predict the row count and the rows.
5. **Answers.** The last slides give every answer with the reason for the tricky rows.

## Before you start

Set up the database with [`../SQL/00_setup_joinspractice.sql`](../SQL/00_setup_joinspractice.sql) (and the `logins` table from the [main README](../README.md#how-to-use-this-repo)). The tables are tiny on purpose, with traps built in: a NULL department, a department that doesn't exist, an employee with no manager.

For worked solutions to more practice questions, see the [SQL Practice Guide](../SQL/SQL%20Practice%20Guide.md).
