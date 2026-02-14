![logo_ironhack_blue 7](https://user-images.githubusercontent.com/23629340/40541063-a07a0a8a-601a-11e8-91b5-2f13e4e6b441.png)

# Assessment | Flight Operations Analytics

## Overview

You are a data engineer at an aviation analytics company. Your team has been given a large dataset of domestic flight records and needs to turn it into a reliable, queryable, and well-modeled data asset. This assessment tests your ability to work with real data at scale — choosing the right formats, modeling data for different use cases, writing efficient analytical queries, and building a validation and transformation pipeline.

The dataset contains approximately **3 million flight records** spanning multiple years, with 31 columns covering schedules, delays, cancellations, diversions, and delay cause breakdowns. The raw CSV is ~585 MB — large enough that format and engine choices matter.

## Dataset

Download the dataset from the shared Google Drive folder:

**[Flight Dataset — Google Drive](https://drive.google.com/drive/folders/1VrMV8SAg7L3L5bWp6Ed3jNNbB2n4sIg0?usp=drive_link)**

The folder contains two files:

| File | Description |
|---|---|
| `flights_sample_3m.csv` | ~3 million domestic flight records (~585 MB) |
| `dictionary.html` | Column definitions and data types |

Download both files and place them in your project directory. Do **not** commit any data files to Git — add them to `.gitignore`.

### Column Reference

| Column | Type | Description |
|---|---|---|
| `FL_DATE` | date | Flight date (YYYY-MM-DD) |
| `AIRLINE` | string | Full airline name |
| `AIRLINE_DOT` | string | Airline name with code suffix |
| `AIRLINE_CODE` | string | IATA carrier code (e.g., UA, DL, AA) |
| `DOT_CODE` | int | DOT unique airline identifier |
| `FL_NUMBER` | int | Flight number |
| `ORIGIN` | string | Origin airport code |
| `ORIGIN_CITY` | string | Origin city and state |
| `DEST` | string | Destination airport code |
| `DEST_CITY` | string | Destination city and state |
| `CRS_DEP_TIME` | int | Scheduled departure time (hhmm, local) |
| `DEP_TIME` | float | Actual departure time (hhmm, local) |
| `DEP_DELAY` | float | Departure delay in minutes (negative = early) |
| `TAXI_OUT` | float | Taxi out time in minutes |
| `WHEELS_OFF` | float | Wheels off time (hhmm, local) |
| `WHEELS_ON` | float | Wheels on time (hhmm, local) |
| `TAXI_IN` | float | Taxi in time in minutes |
| `CRS_ARR_TIME` | int | Scheduled arrival time (hhmm, local) |
| `ARR_TIME` | float | Actual arrival time (hhmm, local) |
| `ARR_DELAY` | float | Arrival delay in minutes (negative = early) |
| `CANCELLED` | float | Cancelled indicator (1 = yes) |
| `CANCELLATION_CODE` | string | Reason for cancellation (A/B/C/D) |
| `DIVERTED` | float | Diverted indicator (1 = yes) |
| `CRS_ELAPSED_TIME` | float | Scheduled flight time in minutes |
| `ELAPSED_TIME` | float | Actual flight time in minutes |
| `AIR_TIME` | float | Time in the air in minutes |
| `DISTANCE` | float | Distance between airports in miles |
| `DELAY_DUE_CARRIER` | float | Carrier delay in minutes |
| `DELAY_DUE_WEATHER` | float | Weather delay in minutes |
| `DELAY_DUE_NAS` | float | National Air System delay in minutes |
| `DELAY_DUE_SECURITY` | float | Security delay in minutes |
| `DELAY_DUE_LATE_AIRCRAFT` | float | Late aircraft delay in minutes |

**Key data characteristics to be aware of:**
- Cancelled flights (`CANCELLED = 1`) have NaN for all actual time and delay columns
- Delay cause columns (`DELAY_DUE_*`) are only populated for flights with delays > 15 minutes
- The dataset has **redundant airline identification**: `AIRLINE`, `AIRLINE_DOT`, `AIRLINE_CODE`, and `DOT_CODE` all identify the same carrier
- Similarly, airports appear both as codes (`ORIGIN`, `DEST`) and as city names (`ORIGIN_CITY`, `DEST_CITY`)

## Learning Goals

By completing this assessment, you should demonstrate that you can:

- Compare data formats (CSV, JSON, Parquet) on a real large-scale file and explain the trade-offs
- Normalize a flat dataset into a relational model and model it as documents and a graph
- Write efficient analytical queries using DuckDB directly on Parquet files
- Build a validation and transformation pipeline that handles real-world data quality issues
- Reason about format, model, and engine choices for different use cases

## Prerequisites

- Python 3.9+
- Libraries: `pandas`, `numpy`, `pyarrow`, `duckdb`

Install dependencies if needed:

```bash
pip install pandas numpy pyarrow duckdb
```

## Requirements

- Fork this repository to your own GitHub account.
- Clone your fork to your machine.
- Create a notebook named `m2-05-assessment.ipynb`.
- Place `flights_sample_3m.csv` in the project root (do **not** commit it — add it to `.gitignore`).

---

## Part A: Data Formats and Representation (~25 minutes)

### A.1 — Load and inspect

Load the CSV with pandas. Report:
- Number of rows and columns
- Memory usage (using `df.info(memory_usage="deep")`)
- Data types for each column
- Missing value counts and percentages for every column

Based on the missing value pattern, explain which columns have *structurally expected* missing values (i.e., missing by design, not by error) and why.

### A.2 — Convert to Parquet

Save the full DataFrame as a Parquet file. Then compare:

| Metric | CSV | Parquet |
|---|---|---|
| File size on disk | | |
| Load time (use `%%timeit` or `time.time()`) | | |

Write 3-4 sentences explaining *why* Parquet is smaller and faster for this dataset. Reference specific features of the Parquet format (columnar storage, compression, encoding) in your explanation.

### A.3 — Column selection efficiency

A colleague only needs three columns for a quick analysis: `FL_DATE`, `ORIGIN`, and `ARR_DELAY`.

Read just those three columns from both the CSV and the Parquet file. Measure and compare load times. Explain why the performance difference exists and what Parquet feature makes selective column reading efficient.

### A.4 — JSON experiment

Take a sample of 1,000 rows and save them as:
1. A JSON file (orient="records")
2. A CSV file
3. A Parquet file

Compare the three file sizes. Why is JSON the largest? When might JSON still be the right choice despite its size?

### Deliverable for Part A

Format comparison tables, timing measurements, and written explanations for each comparison.

---

## Part B: Data Modeling (~30 minutes)

### B.1 — Normalize into a relational model

The flat CSV has significant redundancy. Design and implement a normalized relational schema by extracting:

**Airlines table** — one row per unique airline:
- `airline_code` (PK), `airline_name`, `dot_code`

**Airports table** — one row per unique airport (combine ORIGIN and DEST):
- `airport_code` (PK), `city`

**Flights table** — the core fact table, referencing airlines and airports by code:
- Keep: `FL_DATE`, `AIRLINE_CODE`, `FL_NUMBER`, `ORIGIN`, `DEST`, and all time/delay columns
- Drop: `AIRLINE`, `AIRLINE_DOT`, `DOT_CODE`, `ORIGIN_CITY`, `DEST_CITY` (now in reference tables)

Implement the normalization in pandas. Print the shape of each resulting table and verify that you can reconstruct the original data by joining them back together (join and compare a sample of 100 rows).

### B.2 — Measure the space savings

Save all three normalized tables as Parquet files. Compare the total size of the normalized Parquet files vs. the single denormalized Parquet file. Compute the reduction in bytes and percentage.

### B.3 — Model as documents

Take a sample of 5 flights and represent them as JSON documents where airline and airport information is **embedded** (not referenced). For example:

```json
{
  "fl_date": "2022-07-22",
  "flight_number": 459,
  "airline": {
    "code": "UA",
    "name": "United Air Lines Inc.",
    "dot_code": 19977
  },
  "origin": {
    "code": "DEN",
    "city": "Denver, CO"
  },
  "destination": {
    "code": "MSP",
    "city": "Minneapolis, MN"
  },
  "departure": { "scheduled": 954, "actual": 1000.0, "delay_min": 6.0 },
  "arrival": { "scheduled": 1252, "actual": 1252.0, "delay_min": 0.0 },
  "distance_miles": 680.0
}
```

Write 3-4 sentences: when would the document model be better than the relational model for this data? When would it be worse?

### B.4 — Model as a graph

The flight data naturally forms a **graph**: airports are nodes, and routes (unique origin-destination pairs) are edges.

- How many unique airports (nodes) are in the dataset?
- How many unique routes (edges) are there?
- Which airport has the most connections (highest degree)?
- Find the top 5 busiest routes by number of flights.

Write 3-4 sentences explaining what questions are easier to answer with a graph model than with a relational model. Give one concrete example using this flight data.

### Deliverable for Part B

Three normalized DataFrames with shape verification, a space savings comparison, 5 document examples, graph statistics, and written analysis for each modeling approach.

---

## Part C: Analytical Queries with DuckDB (~30 minutes)

For this section, use DuckDB to query the Parquet file(s) you created. Do **not** load the data into pandas first — let DuckDB read directly from Parquet.

### C.1 — Basic aggregations

Write DuckDB SQL queries for:

1. **Total flights per airline**, sorted descending. Which airline has the most flights?
2. **Average arrival delay by airline**, excluding cancelled and diverted flights. Which airline has the worst on-time performance?
3. **Monthly flight counts** across all airlines. Is there a seasonal pattern?

### C.2 — Route analysis

Write DuckDB SQL queries for:

4. **Top 10 busiest routes** (origin-destination pairs) by total flights.
5. **Average delay by route** for routes with at least 1,000 flights. Which route has the worst average arrival delay?
6. **Distance vs. delay**: group flights into distance buckets (0-500, 500-1000, 1000-1500, 1500-2000, 2000+ miles) and compute the average arrival delay for each bucket. Does distance correlate with delay?

### C.3 — Delay cause analysis

Write DuckDB SQL queries for:

7. For flights with arrival delay > 15 minutes, compute the **average contribution of each delay cause** (carrier, weather, NAS, security, late aircraft). Which cause contributes the most delay minutes on average?
8. **Weather delay hotspots**: which 5 origin airports have the highest average weather delay (for delayed flights only)?

### C.4 — DuckDB on Parquet vs. pandas

Pick one of your queries from above (choose one that involves filtering and aggregation). Implement the same query in pandas and measure the execution time of both approaches.

| Approach | Execution time |
|---|---|
| DuckDB on Parquet | |
| pandas (DataFrame in memory) | |

Explain why DuckDB is faster. Mention at least two specific optimizations (e.g., predicate pushdown, lazy execution, vectorized processing).

### Deliverable for Part C

All 8 SQL queries with results, the pandas comparison with timing, and written explanations.

---

## Part D: ETL Pipeline (~25 minutes)

Build a mini ETL pipeline that takes the raw CSV and produces a clean, validated, analysis-ready Parquet file.

### D.1 — Extract with validation

Read the raw CSV and validate every row. Define and implement checks for:

**Structural checks:**
- Required fields are present and non-null: `FL_DATE`, `AIRLINE_CODE`, `FL_NUMBER`, `ORIGIN`, `DEST`

**Consistency checks:**
- If `CANCELLED = 1`, then `DEP_TIME`, `ARR_TIME`, `ARR_DELAY` should all be NaN (or empty)
- If `CANCELLED = 0` and `DIVERTED = 0`, then `ARR_TIME` should not be NaN
- The five `DELAY_DUE_*` columns should only be populated when `ARR_DELAY > 15`

**Value range checks:**
- `DISTANCE > 0`
- `CRS_ELAPSED_TIME > 0`

Count and report how many rows pass all checks, how many fail, and what the top failure reasons are. Do **not** drop failing rows yet — flag them with a boolean column `is_valid`.

### D.2 — Transform

On the valid rows, apply these transformations:

1. **Parse dates**: convert `FL_DATE` to a proper date type
2. **Derive columns**:
   - `dep_hour` — hour of day from `CRS_DEP_TIME` (integer divide by 100)
   - `is_delayed` — True if `ARR_DELAY > 15`
   - `delay_category` — "on_time" (delay <= 0), "minor" (0 < delay <= 15), "moderate" (15 < delay <= 60), "severe" (delay > 60), "cancelled" (CANCELLED = 1)
   - `is_weekend` — True if the flight date falls on Saturday or Sunday
3. **Drop redundant columns**: remove `AIRLINE`, `AIRLINE_DOT`, `DOT_CODE`, `ORIGIN_CITY`, `DEST_CITY` (information preserved in reference tables from Part B)

### D.3 — Load

Save the transformed data as a Parquet file (`flights_clean.parquet`).

Write a lineage metadata file (`flights_clean.lineage.json`) containing:
- `source_file`: name of the original CSV
- `created_at`: timestamp
- `total_rows_raw`: count from the original CSV
- `rows_valid`: count of rows that passed validation
- `rows_invalid`: count of rows that failed validation
- `columns_added`: list of new derived columns
- `columns_dropped`: list of removed redundant columns

### D.4 — Verify idempotency

Run your full pipeline twice. Confirm that the output Parquet file is identical both times (same row count, same schema, same checksum or sample comparison). Print a confirmation.

### Deliverable for Part D

Validation summary, transformation code, clean Parquet file, lineage metadata, and idempotency verification.

---

## Part E: Reflection (~10 minutes)

Answer these questions in your notebook (text cells, no code required):

1. **Format choice**: If this dataset were updated daily with ~10,000 new flight records, would you store each day's data as a separate Parquet file or append to a single file? Why?

2. **Model trade-offs**: You normalized the data in Part B. Under what circumstances would you choose to keep the flat denormalized CSV instead? Give a concrete scenario.

3. **DuckDB vs. pandas**: Based on your Part C results, when would you still prefer pandas over DuckDB for analytical work? When is DuckDB clearly better?

4. **Validation philosophy**: In Part D, you flagged invalid rows rather than dropping them. In a production system, would you ever automatically drop invalid records? Under what conditions?

5. **What surprised you?** Name one thing about this dataset or your analysis that was unexpected.

### Deliverable for Part E

Written answers to all five questions.

---

## Submission

### What to submit

Submit the following file:

- `m2-05-assessment.ipynb` — your complete notebook with code, outputs, and written analysis

Do **not** include any data files in your submission — no CSV, Parquet, JSON, or HTML dictionary files. Add them all to `.gitignore`.

### Definition of done (checklist)

Before you submit, make sure:

- [ ] The notebook runs top to bottom without errors after a kernel restart (assuming the CSV is present)
- [ ] Part A includes format comparison tables with file sizes and timing measurements
- [ ] Part B produces three normalized tables with shape verification and a space savings comparison
- [ ] Part C contains all 8 DuckDB SQL queries with results and a pandas comparison
- [ ] Part D implements validation, transformation, and produces a clean Parquet file with lineage
- [ ] Part E answers all five reflection questions
- [ ] No data files are committed (CSV, Parquet, JSON data, HTML dictionary — all in `.gitignore`)

### How to submit (Git workflow)

When you are done, save your notebook, then run:

```bash
git add .
git commit -m "Solve m2-05 assessment"
git push -u origin HEAD
```

- Create a pull request from your fork.
- Paste the link to your pull request in the Student Portal.

## Evaluation Criteria

Your work will be evaluated on **correctness**, **analysis quality**, and **reasoning**.

- **Correctness** (40%): Do format conversions work? Are normalized tables valid? Do SQL queries return correct results? Does the ETL pipeline produce consistent output?
- **Analysis quality** (30%): Are timing measurements meaningful? Are comparisons fair? Are validation rules comprehensive? Are results clearly presented?
- **Reasoning** (30%): Do written explanations show understanding of *why* formats, models, and engines behave differently? Are trade-offs discussed with nuance, not just surface-level statements?
