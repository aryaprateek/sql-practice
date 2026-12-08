# Stats from Zero

A series of short visual decks that teach statistics for analytics from the very beginning, one topic per deck. No prior statistics is assumed: every term gets its own definition slide before it is used.

Every example is worked on the same six salaries from the JoinsPractice `employees` table (55,000 to 120,000), so you can check every number yourself with a calculator, SQL or Python.

## The decks

| Part | Deck | What you'll learn |
| --- | --- | --- |
| 1 | Centre, Spread & Confidence Intervals *(PDF coming soon)* | Data, distributions and skew · mean vs median · outliers · population vs sample · range and standard deviation · why n − 1 · degrees of freedom · sampling distribution · standard error · the normal curve · confidence intervals · the t-distribution for small samples |
| 2 | p-values & A/B Testing *(coming soon)* | What a p-value is (and isn't) · hypothesis tests · designing and reading an A/B test |

Go in order: each part builds on the one before it.

## How each deck works

Each deck climbs three levels, and every slide is labelled with its level:

1. **Basic:** what the idea is, in plain words, on a small dataset.
2. **Intermediate:** going from a sample to the whole group.
3. **Advanced:** the details that trip people up in real analysis and interviews.

Inside each level, every idea starts with a "What is it?" definition slide, then a picture worked out on the data. Each deck ends with a one-page recap, practice questions, and an answers slide.

## Before you start

You only need the six salaries, listed on each deck's "The data" slide. To pull them from the database, set it up with [`../SQL/00_setup_joinspractice.sql`](../SQL/00_setup_joinspractice.sql) and run `SELECT emp_name, salary FROM dbo.employees;`.

For worked Python versions of the stats questions, see the [Python Practice Guide](../pandas/Python%20Practice%20Guide.md).
