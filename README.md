# Self-Healing Data Pipeline

A daily data pipeline that fixes small problems by itself, sends untrustworthy rows to quarantine, and stops loading when a batch is too broken. It was tested on 7 days of simulated order data with problems added on purpose.

![Rows per day](rows_per_day.png)

## Problem

Daily data feeds break in small ways: a column gets renamed, prices arrive as text, rows get repeated, the source times out. A normal pipeline either crashes or, worse, loads bad data without telling anyone.

## What the pipeline does

For every daily batch: ingest (with retry) -> heal schema -> heal types -> check rows -> circuit breaker -> load into SQLite.

| Stage | What it handles |
|---|---|
| Retry with backoff | Source timeouts (waits 0.2 s, then 0.4 s, up to 4 attempts) |
| Schema healing | Renamed columns matched back with an alias list and fuzzy matching, new unexpected columns ignored |
| Type healing | `$12.50` becomes 12.5, messy product names (spaces, lower case) cleaned, quantity text converted |
| Row checks | Duplicates removed (inside the batch and against the warehouse), missing prices filled from a reference price, missing country set to "Unknown" |
| Quarantine | Unknown product, quantity not a number, quantity zero or negative, future date, price more than 10x normal |
| Circuit breaker | If more than 30% of a batch is bad, or the batch is empty, nothing is loaded |

## The 7 simulated days

| Day | What went wrong | Result |
|---|---|---|
| 1 | Clean data | 400 of 400 loaded |
| 2 | 2 columns renamed, 1 new column | 400 of 400 loaded after 3 schema fixes |
| 3 | Prices as text, messy names, quantity as text, missing country | 390 of 400 loaded, 10 quarantined |
| 4 | Duplicates, rows re-sent from day 1, negative quantity, future dates, price outliers | 373 of 430 loaded, 30 duplicates removed, 27 quarantined |
| 5 | Source timed out twice, missing countries | 400 of 400 loaded on the 3rd attempt |
| 6 | Corrupted feed (45% garbage product names) | Halted by the circuit breaker, nothing loaded |
| 7 | Empty file | Halted, nothing loaded |

## Results (from the executed run)

| Metric | Value |
|---|---|
| Days processed | 7 (5 loaded, 2 halted by the breaker) |
| Rows received / loaded | 2,430 / 1,963 |
| Schema fixes | 3 |
| Type fixes (cells) | 110 |
| Duplicates removed | 30 |
| Prices filled from reference | 25 |
| Countries filled | 25 |
| Rows quarantined | 217 |
| Source retries needed (day 5) | 2 |
| Warehouse SQL check | 1,963 rows, 1,963 unique order ids, 0 null prices, 0 bad quantities |

**Compared with a normal loader** that expects the exact schema (a simple baseline I wrote for this test): it crashed on 3 of 7 days (days 2, 3 and 7) and silently loaded 222 bad rows on the days it did not crash (42 on day 4, 180 on day 6).

## Project update checklist

- **Evaluation and accuracy:** the final warehouse is checked with SQL (no duplicate ids, no null prices, no bad quantities). The row counts add up: 2,430 received = 1,963 loaded + 217 quarantined + 30 duplicates + 220 rows held back with the halted day 6 batch.
- **Source citations for RAG responses:** not applicable, this project has no LLM or RAG part.
- **Cost and latency tracking:** no paid API is used, so the cost is zero. The only waiting time is the retry backoff on day 5 (0.2 s and 0.4 s).
- **Fallbacks when it does not know the answer:** retry with backoff, fuzzy column matching, reference price for missing prices, quarantine for rows it cannot trust, and the circuit breaker when the whole batch cannot be trusted.

## STAR summary

- **Situation:** Daily order feeds arrived with renamed columns, text prices, duplicates and timeouts, and a normal loader crashed on 3 of 7 test days or loaded bad rows silently.
- **Task:** Build a pipeline that keeps the warehouse clean without someone fixing each batch by hand.
- **Action:** Wrote retry with backoff, schema and type healing, row checks with a quarantine table, and a circuit breaker at 30% bad rows, with every action written to a healing log.
- **Result:** Loaded 1,963 of 2,430 rows across 5 of 7 days, made 3 schema fixes and 110 type fixes, removed 30 duplicates, quarantined 217 rows, halted 2 broken batches, and the final SQL check showed 0 duplicates, 0 null prices and 0 bad quantities.

## How to run

1. Open `self_healing_data_pipeline.ipynb` in Google Colab.
2. Click Runtime > Run all.
3. No API key and no file upload are needed, the data is created inside the notebook.

## Files

| File | What it is |
|---|---|
| `self_healing_data_pipeline.ipynb` | The Colab notebook with the full run |
| `rows_per_day.png` | Chart of what happened to the rows each day |
| `requirements.txt` | Python packages |

The notebook also writes `warehouse.db`, `healing_log.csv`, `quarantine_rows.csv` and `batch_summary.csv` when it runs.

## Limitations

- **The data is simulated.** The 7 days of orders and every problem in them were created by the notebook on purpose, so the numbers show that the healing rules work, not how a real company feed behaves.
- **A halted batch is not fully stored.** On day 6, only the 180 flagged rows are in the quarantine table. The other 220 rows of that batch were not loaded and not saved anywhere, so a real version should keep the whole halted batch for review.
- **Filled prices are estimates.** The 25 missing prices on day 3 were filled with the product's reference price, so revenue for those rows is an assumption.
- **The comparison baseline is simple.** The "normal loader" is a short script that expects the exact schema, not a real production system.

## Skills

Python, pandas, SQLite, data quality checks, schema drift handling, retry with backoff, circuit breaker pattern, data validation, matplotlib
