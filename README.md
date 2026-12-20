# Sales Analytics on Microsoft Fabric

An end-to-end analytics solution built on Microsoft Fabric. It takes 20 inconsistent CSV files (about 50,000 rows) from two quote systems, CRM, ERP, finance and Excel targets, cleans them with PySpark notebooks, models them as a star (galaxy) schema, and reports on them in a three-page Power BI report. A Fabric pipeline runs the whole load.

The data is a practice dataset. No real company data is used.

## Contents

1. [Business problem](#business-problem)
2. [Architecture](#architecture)
3. [Source data](#source-data)
4. [Notebooks](#notebooks)
5. [Data model](#data-model)
6. [Pipeline](#pipeline)
7. [Semantic model and DAX](#semantic-model-and-dax)
8. [Report pages](#report-pages)
9. [Key results](#key-results)
10. [Data quality findings](#data-quality-findings)
11. [Assumptions](#assumptions)
12. [Limitations and next steps](#limitations-and-next-steps)
13. [How to reproduce](#how-to-reproduce)
14. [Tools](#tools)

## Business problem

Sales data sat in several systems, each with its own date formats, number formats, customer IDs, product codes and spellings. Totals from one system could not be compared with another, so nobody trusted the numbers.

The goal: one clean model that answers these questions.

- How many quotes do we issue, and what are they worth?
- How many do we win, and how many become orders?
- How much is ordered and invoiced, and how much invoice value is still open?
- How are sales reps performing against their targets?

## Architecture

```text
CSV files -> Bronze (raw) -> Silver (cleaned) -> Gold (star schema) -> Semantic model -> Report
                             \________ pipeline: pl_sales_daily_load ________/
```

| Item | Name |
|---|---|
| Workspace | `ws_sales_analytics_dev` |
| Lakehouse | `lh_sales_dev` (schema-enabled, `dbo`) |
| Notebooks | `01_bronze_to_silver`, `02_silver_standardise`, `03_gold_star_schema` |
| Pipeline | `pl_sales_daily_load` |
| Semantic model | `sm_sales_analytics` (Direct Lake) |
| Report | `rpt_sales_analytics` |

![Pipeline run](pipeline_run.png)

### What each layer does

| Layer | Location | Work done |
|---|---|---|
| Bronze | `Files/Bronze/...` | 20 CSV files stored exactly as received |
| Silver (basic) | `dbo.silver_*` | Trimmed text, null-like text turned into real nulls, empty columns and exact duplicates removed. All columns stay text |
| Silver (standard) | `dbo.clean_*` | Dates, numbers, IDs, currencies, statuses and spellings standardised, with proper data types |
| Gold | `dbo.dim_*`, `dbo.fact_*` | One row per business key, amounts converted to USD, ready for reporting |

## Source data

| Folder | Content |
|---|---|
| CRM | customers, contacts, opportunities |
| ERP | customer master, sales orders, order lines |
| Finance | invoices, FX rates |
| Master_Data | product master, product category, price list, region and country lookup, sales territory, sales reps (HR) |
| Quotations | two quote systems: ALUM (header and lines) and Vista (header and detail), plus quote status history |
| Metadata | table inventory |
| Excel | sales targets |

## Notebooks

### 01_bronze_to_silver

- Walks `Files/Bronze` and finds every CSV.
- Reads each file as text so nothing is lost or guessed.
- Converts column names to snake_case.
- Trims text and turns `""`, `null`, `n/a`, `none` and `-` into real nulls. `na` is deliberately not treated as null, because NA means North America in the region lookup.
- Drops columns that are completely empty and removes exact duplicate rows.
- Adds `_source_file` and `_loaded_at` for lineage.
- Result: 20 `silver_*` tables, 50,000 rows in, 47,988 rows out (2,012 duplicates removed).

### 02_silver_standardise

- Dates: slash dates are read as month/day, dash dates as day/month unless a value above 12 shows otherwise.
- Numbers: money text, fractions and weights (kg) converted to numeric types.
- Booleans, units of measure, payment terms, quote status and stage, customer segment, country and region mapped through lookup tables.
- Keys cleaned so tables can join:
  - product code: remove the `-X` suffix and fix letter O typed instead of zero
  - quote ID: remove the `VQ` prefix and `QA-nnnn` pattern
  - customer ID: normalised to `CUST-nnnnn`
  - ERP customer number: leading zeros removed
- Missing ALUM currency recovered from the amount text where possible.
- Writes `clean_*` tables and prints how many values were nulled because they could not be parsed.

### 03_gold_star_schema

| Table | Rows | Notes |
|---|---|---|
| `dim_date` | 1,461 | Four years of dates |
| `dim_customer` | 1,086 | Includes an `UNKNOWN` member and a CRM to ERP cross-reference |
| `dim_product` | 623 | Includes an `UNKNOWN` member |
| `dim_sales_rep` | 96 | Includes an `UNKNOWN` member |
| `fact_quote` | 5,734 | ALUM and Vista combined, with `is_converted` flag |
| `fact_quote_line` | 14,427 | Line amounts in USD |
| `fact_sales_order` | 2,412 | |
| `fact_invoice` | 2,316 | |
| `fact_target` | 1,277 | Latest target version only (FINAL_v2, then final, v2, v1) |

Other rules applied in Gold:

- Amounts converted to USD with an as-of-date FX join. Rates stored inverted are flipped first.
- Placeholder dates outside 2000 to 2100 are emptied.
- Missing currency is treated as USD and flagged.
- Vista quotes are matched to a sales rep only when the owner name is unique.
- The eight keyed tables were checked for duplicate keys: none found.

## Data model

A galaxy schema (also called fact constellation): five fact tables share conformed dimensions. A single star would force quotes, orders, invoices and targets into one table with different grains.

| Fact | One row is | Linked to |
|---|---|---|
| `fact_quote` | A quote | date, customer, sales rep |
| `fact_quote_line` | A quote line | product, quote header |
| `fact_sales_order` | An order | date, customer |
| `fact_invoice` | An invoice | date, customer |
| `fact_target` | A target for a rep, month and product line | date, sales rep |

There are 11 relationships. All are many-to-one with single-direction filtering. Where a fact has more than one date, the extra relationships are inactive and activated inside measures when needed.

## Pipeline

`pl_sales_daily_load` runs the three notebooks in order. Each activity runs only if the previous one succeeds.

```text
01_bronze_to_silver -> 02_silver_standardise -> 03_gold_star_schema
```

Lesson learned: a run failed with `TooManyRequestsForCapacity` (HTTP 430) because several Spark sessions were open on a small trial capacity. Fixed by closing idle sessions, sharing one session across the notebook activities with a session tag, and adding retries.

## Semantic model and DAX

Direct Lake model `sm_sales_analytics` over the Gold tables.

| Measure | Meaning |
|---|---|
| Quote Count | Number of quotes |
| Quote Value | Total quote value in USD |
| Avg Quote Value | Quote value divided by quote count |
| Won Quotes / Lost Quotes | Count by status |
| Won Value | Value of won quotes |
| Win Rate | Won quotes divided by decided quotes |
| Converted Quotes | Quotes linked to an order |
| Order Conversion | Converted quotes divided by quotes |
| Quote Value PY | Same period last year |
| Order Value | Total order value |
| Invoiced Value | Total invoice value |
| Open Invoice Value | Invoice value not yet paid |
| Target Value | Total target |
| Target Attainment | Won Value divided by Target Value |
| Line Value | Sum of quote line amounts in USD |

## Report pages

### 1. Sales Overview
Headline measures, monthly trend, top customers, status and region.

![Page 1: Sales Overview] https://github.com/SHANATTRIB/Fabric-sales-analytics/blob/main/Page%201%20Sales%20Overview.png

### 2. Sales Reps and Targets
Won value against target by year, month, branch and rep.

![Page 2: Sales Reps and Targets] https://github.com/SHANATTRIB/Fabric-sales-analytics/blob/main/Page-2%20Sales%20Reps%20and%20Targets.png

### 3. Products and Customers
Product categories, customer segments and payment status.

![Page 3: Products and Customers] https://github.com/SHANATTRIB/Fabric-sales-analytics/blob/main/Page-3%20Product%20and%20Customers.png

## Key results

| Measure | Value |
|---|---|
| Quotes | 5,734 |
| Quote value | 1,263.9M USD |
| Won value | 306.9M USD |
| Win rate | 58.7% |
| Order conversion | 37.6% |
| Order value | 327.3M USD |
| Invoiced value | 290.6M USD |
| Open invoice value | 128.9M USD |
| Target value | 602.7M USD |
| Target attainment | 50.9% |

## Data quality findings

| Finding | How it is handled |
|---|---|
| Mixed date, number and ID formats | Parsed and standardised in Silver |
| Some FX rates stored inverted | Corrected in Gold |
| 1,001 of 3,343 ALUM quotes have no currency | Treated as USD and flagged |
| 1,015 of 2,391 Vista quotes cannot be matched to one rep | Assigned to `UNKNOWN` |
| 361 of 8,394 quote lines have no matching product | Linked to `UNKNOWN` product |
| Quote status and orders disagree (many won quotes have no order, some lost quotes do) | Win rate and order conversion kept as separate measures |
| 21 quotes above 1M USD make up about 1,044M of the 1,264M quote value (median quote about 24k) | Kept as is; needs business confirmation |
| One rep shows extreme attainment because of a single very large quote | Flagged, not removed |
| Quote line totals (803.8M USD) do not agree with quote header totals (1,263.9M USD) | Reported; reconcile with the source |

## Assumptions

- Slash dates are month/day and dash dates are day/month, unless a number above 12 shows otherwise.
- ERP order status B means In Process and C means Complete.
- A `-X` suffix on product codes and a `VQ` prefix on quote IDs can be removed.
- Weights without a unit are kilograms.
- A missing currency means USD.

## Limitations and next steps

- Every run reloads all data. Add incremental loading.
- Reconcile quote line totals with quote header totals at source.
- Open invoice value counts the full amount of partly paid invoices.
- Target attainment compares won quote value with target, because orders have no sales rep.
- Add failure alerts, data quality tests and separate test and production workspaces.
- Add row-level security if reps should only see their own numbers.

## How to reproduce

1. Create a Fabric workspace and a lakehouse named `lh_sales_dev` with schemas enabled.
2. Upload the 20 CSV files to `Files/Bronze`, keeping the sub-folders (CRM, ERP, Finance, Master_Data, Metadata, Quotations).
3. Import the three notebooks, attach `lh_sales_dev` as the default lakehouse, and run them in order.
4. Create the pipeline `pl_sales_daily_load` with three Notebook activities in sequence.
5. Create a semantic model over the Gold tables, add the 11 relationships and the DAX measures above.
6. Build the three report pages.

## Tools

Microsoft Fabric (Lakehouse, Notebooks, Data Pipeline, Direct Lake), PySpark, Delta tables, DAX, Power BI.
