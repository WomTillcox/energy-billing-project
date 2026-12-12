# Decision log

The design decisions behind this project, with the reason for each. Newest
stage last. "PR" points to the pull request where the decision landed.

## Scope

| Decision | Why | PR |
|---|---|---|
| Model one UK supplier: a single client, GBP only. | Works on the assumption that the CRM runs on a separate instance per client. Keeps the first version focused. Multi-client and multi-currency are described as extensions, not built. | — |
| Synthetic data from a Python script, not a public dataset. | No real customer data, and the data can include the exact quality problems the models need to handle. | #3 |
| dbt Core on DuckDB, written to stay portable to Postgres and Databricks. | Runs on a laptop with no warehouse, while the SQL stays valid for the target stack. | #4 |
| Work in small steps: one focused change per branch and PR. | Each PR stays reviewable and the history reads as a sequence of decisions. | — |

## Synthetic data

| Decision | Why | PR |
|---|---|---|
| Simulate everything to a fixed horizon, then cut at `--as-of`. | Data as of one day never changes when the script runs for a later day, so it can be loaded day by day like a real feed. | #3 |
| Snapshot tables for current state (customers, accounts, tariffs, rates, agreements); append-only tables for events (bills, bill lines, payments). | Matches how these would land from a billing platform. | #3 |
| Payments are a status-change log (`pending`, then `succeeded` or `failed`). | Choosing a payment's current status becomes a modelling problem, as it is in practice. | #3 |
| Keep the payment lifecycle simple for now; add direct debit chargebacks later. | Get a working first version before adding reversals. | — |
| Inject deliberate data-quality issues: late re-delivered payment duplicates, messy status casing, overlapping agreements. `--clean` turns them off. | Gives staging and tests real problems to solve, and a clean baseline to compare against. | #3 |
| Don't commit generated data; the same `--seed` and `--as-of` rebuild it. | Keeps the repo small. Curated example rows will go in the README instead. | #3 |

## Conventions

| Decision | Why | PR |
|---|---|---|
| dbt Labs-style layers and naming: `stg_billing__`, `int_`, `fct_`, `dim_`. | Familiar to any dbt reader. | #5 |
| Money is integer pence (`_pence`), never DOUBLE. Rates stay `DECIMAL(8, 2)` and are rounded once per bill line. | Exact arithmetic; no floating-point drift in sums. Standard in financial reporting. | #5, #6 |
| Natural source keys; surrogate keys only where no single ID identifies a row. Compound keys are tested with `unique_combination_of_columns`, not hashed. | Readable keys, and no hashing cost just to satisfy a test. | #5, #6 |
| Every model states its grain first and tests its primary key. | The grain is the first thing a user of a table needs to know. | #5 |
| Half-open date ranges: `valid_from <= x < valid_to`. | No double-counting on boundary days. | #5 |
| Design for production scale (billions of payment rows) and flag anything that only works because the data is small. | The project models a large supplier, not a laptop dataset. | #6 |
| Every change is re-read, rebuilt from scratch, rebuilt on clean and early datasets, and each new test is shown to fail where it should. | A first passing build is not proof. | #8 |

## Staging

| Decision | Why | PR |
|---|---|---|
| Read sources as text and cast every column explicitly in staging. | DuckDB never guesses types, and bad values fail loudly. Stands in for a typed production schema. | #6 |
| Convert payment amounts text → decimal → integer pence. | Exact conversion with no floating-point step. | #6 |
| `stg_billing__payments` removes re-delivered duplicates (keeping the first copy to land) and is incremental, append-only, with a 7-day lookback. | Deduplication is the heavy step, so do it once; the lookback covers late duplicates. Verified against a full rebuild. Built for the scale of a large supplier: billions of payment rows. | #6 |
| Staging may remove duplicates but not change grain; choosing a payment's latest status belongs downstream. | Staging stays one row per source event. | #6 |
| Fail the build if a payment is not in GBP. | Any other currency means the single-client assumption has broken, and it must not be summed as pence. | #6 |
| Personal data (names, email) stays in `stg_billing__customers` only. | Marts don't need it, so it doesn't spread. | #6 |

## Dimensions

| Decision | Why | PR |
|---|---|---|
| `dim_date` runs from a fixed 2020-01-01 to 31 December ten years ahead, recalculated every build. | Covers all history and scheduled future dates, and never needs manual upkeep. | #7 |
| `dim_date`'s end date uses the ANSI interval form `INTERVAL '11' YEAR`. | The only spelling that DuckDB, Postgres and Databricks all document. | — |
| `dim_customer` added alongside account, date and tariff. | Accounts roll up to customers for customer-level analysis. | #7 |
| `dim_tariff` is one row per tariff (product × fuel); prices stay on bill lines. | Prices change by quarter and region, so they are facts of the bill, not attributes of the tariff. | #7 |
| Marts have enforced contracts and a description on every column. | For dbt docs, a semantic layer and AI agents that choose columns from descriptions. | #7 |

## Data-quality handling

| Decision | Why | PR |
|---|---|---|
| Overlapping agreements are resolved in `int_agreements__resolved`: the later agreement wins, and the earlier one ends the day the next starts. Original end date, `is_trimmed` and `days_trimmed` are kept. | Prevents bill-line joins fanning out, and every fix stays traceable. | #8 |
| Store failing rows for every test. | Problems can be investigated, not just counted. | #8 |
| Quality checks warn on every problem row and fail only when the share of problem rows passes a threshold (5% trimmed agreements, 0.5% orphaned accounts, 0.5% customers without accounts). | A rate holds as data grows; a fixed row count doesn't. | #9 |
| Staging relationship tests on `customer_id` warn instead of error. | As errors they skipped the dimensions, so the orphan checks downstream never ran. | #9 |

## Facts (in progress)

| Decision | Why | PR |
|---|---|---|
| Facts carry `account_id`, never `customer_id`. | Orphan-safe, and avoids a late-arriving dimension problem. | — |
| Every fact date column has a relationships test to `dim_date`. | Catches dates outside the calendar. | — |
| Split the work: bill facts first, then `fct_payments` as a table, then make it incremental. | Small steps; the incremental version is verified against the table version. | — |

Still to decide: bill-level facts only with debt as a separate account-level
model, a custom fan-out test that lists duplicated keys, a tariff-match test
between bill lines and agreements, and the sign convention for refunds.
