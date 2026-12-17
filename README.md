# Sales Analytics on Microsoft Fabric

An end-to-end pipeline that turns 20 inconsistent CSV files into a star schema and a three-page Power BI report. The data is a practice dataset of about 50,000 rows covering quotes, orders, invoices and targets.

## Business problem

Sales data sat in several systems (two quote systems, CRM, ERP, finance and Excel targets), each with its own formats and codes. Totals could not be compared or trusted.

## Architecture

```text
CSV files -> Bronze (raw) -> Silver (cleaned) -> Gold (star schema) -> Semantic model -> Report
                             \________ pipeline: pl_sales_daily_load ________/
```

| Item | Name |
|---|---|
| Workspace | `ws_sales_analytics_dev` |
| Lakehouse | `lh_sales_dev` |
| Notebooks | `01_bronze_to_silver`, `02_silver_standardise`, `03_gold_star_schema` |
| Pipeline | `pl_sales_daily_load` |
| Semantic model | `sm_sales_analytics` |
| Report | `rpt_sales_analytics` |

## What each layer does

| Layer | Tables | Work done |
|---|---|---|
| Bronze | 20 CSV files | Stored as received |
| Silver | `silver_*` | Trimmed text, converted null-like text, removed exact duplicates (50,000 rows in, 47,988 out) |
| Silver | `clean_*` | Fixed dates, numbers, IDs and spellings |
| Gold | 4 `dim_*`, 5 `fact_*` | One row per business key, amounts converted to USD |

## Data model

A galaxy schema: five fact tables share dimensions.

| Fact | One row is | Linked to |
|---|---|---|
| `fact_quote` | A quote | date, customer, sales rep |
| `fact_quote_line` | A quote line | product, quote header |
| `fact_sales_order` | An order | date, customer |
| `fact_invoice` | An invoice | date, customer |
| `fact_target` | A target for a rep, month and product line | date, sales rep |

All relationships are many-to-one with single-direction filtering.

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

## Report pages

1. **Sales Overview:** headline measures, monthly trend, customers, status and region.
2. **Sales Reps and Targets:** won value against target by year, month, branch and rep.
3. **Products and Customers:** product categories, customer segments and payment status.

## Data quality findings

| Finding | How it is handled |
|---|---|
| Mixed date, number and ID formats | Parsed in Silver |
| Some FX rates stored inverted | Corrected in Gold |
| 1,001 of 3,343 ALUM quotes have no currency | Treated as USD and flagged |
| 1,015 of 2,391 Vista quotes cannot be matched to one rep | Assigned to `UNKNOWN` |
| Quote status and orders disagree | Win rate and order conversion are separate measures |
| 21 quotes above 1M USD make up about 1,044M of quote value | Kept; needs business confirmation |

## Assumptions

- Slash dates are month/day and dash dates are day/month, unless a number above 12 shows otherwise.
- ERP order status B means In Process and C means Complete.
- A `-X` suffix on product codes and a `VQ` prefix on quote IDs can be removed.
- Weights without a unit are kilograms.

## Limitations and next steps

- Every run reloads all data. Add incremental loading.
- Quote line totals (803.8M USD) do not agree with quote header totals. Reconcile with the source.
- Open invoice value counts the full amount of partly paid invoices.
- Target attainment compares won quote value with target, because orders have no sales rep.
- Add failure alerts and separate test and production workspaces.
