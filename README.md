# Olist Lakehouse on Databricks

An end-to-end lakehouse on Databricks Free Edition. It takes about 100,000 e-commerce orders from raw CSV files to a star schema, checks them with 61 data quality tests, and refreshes everything with a daily job.

**Stack:** Databricks · Unity Catalog · Delta Lake · PySpark · Spark SQL · Databricks Jobs · AI/BI Dashboards · GitHub

| | |
|---|---|
| **Data** | 8 CSV files, 99,441 orders and 112,650 order items (2016–2018) |
| **Model** | 2 fact tables and 4 dimensions, including one SCD type 2 |
| **Quality** | 61 tests: 0 failures, 5 known alerts |
| **Orchestration** | Daily 7-task job, about 4 minutes per run |
| **Decisions** | 47 design decisions, each with its alternative and reason ([docs/decisions.md](docs/decisions.md)) |

## Results

The project answers three business questions. All amounts are in Brazilian reais (BRL).

### 1. How do sales evolve by category?

`health_beauty` leads with 1.26 million BRL. `bed_bath_table` has more orders (9,399) but a lower average ticket (110 BRL). The busiest month was November 2017, with 7,421 orders. That is 63% more than October and coincides with Black Friday.

![Monthly sales of the top 5 categories](docs/images/dashboard_monthly_sales.png)

### 2. How many orders arrive late, and where?

6.8% of delivered orders arrived after the estimated date (6,535 of 96,476). Rio de Janeiro (RJ) has the largest impact: 12.1% of 12,353 orders. Alagoas (AL) has the highest rate, 21.4%, but far fewer orders.

![Late deliveries by state](docs/images/dashboard_late_by_state.png)

*Some states have few orders, so their rates are less reliable. Roraima (RR), for example, has only 41.*

### 3. Do late orders get worse reviews?

Late orders average 2.27 stars, against 4.29 for orders delivered on time. Reviews with 1 or 2 stars are 62.4% of late orders and 9.3% of on-time orders. This is an association: the data does not prove that the delay alone causes the low score.

![Average review score, late vs on time](docs/images/dashboard_reviews.png)

## Architecture

```mermaid
flowchart LR
    CSV["8 Olist CSV files"] --> Volume["Unity Catalog volume"]
    Volume --> Bronze["Bronze<br/>raw data, all strings,<br/>audit columns"]
    Bronze --> Silver["Silver<br/>typed, cleaned,<br/>deduplicated"]
    Silver --> Gold["Gold<br/>star schema"]
    Gold --> Tests["61 quality tests"]
    Gold --> Dashboard["AI/BI dashboard"]

    classDef source stroke:#fb923c,fill:#fff7ed,color:#111
    classDef bronze stroke:#f87171,fill:#fef2f2,color:#111
    classDef silver stroke:#38bdf8,fill:#f0f9ff,color:#111
    classDef gold stroke:#facc15,fill:#fefce8,color:#111
    classDef output stroke:#4ade80,fill:#f0fdf4,color:#111

    class CSV,Volume source
    class Bronze bronze
    class Silver silver
    class Gold gold
    class Tests,Dashboard output
```

- **Bronze** keeps the data as it arrives. Every column is a string, plus `_ingested_at` and `_source_file`.
- **Silver** applies types, translates categories and keeps one review per order. Odd values are kept and reported, not deleted.
- **Gold** is a star schema. The full diagram and the grain of each table are in [docs/star_schema.md](docs/star_schema.md).

| Gold table | Grain |
|---|---|
| `fact_order_items` | One item of one order |
| `fact_orders` | One order, with its payments, delivery times and review |
| `dim_customer` | One address version of one customer (SCD type 2) |
| `dim_product` · `dim_seller` · `dim_date` | One product · one seller · one day |

**Why SCD type 2?** Profiling showed 122 customers with more than one address, and 39 of them changed state. Keeping the history means each order stays in the state where it was delivered.

## Data Quality

Each test is a SQL query that counts failing rows, so a healthy test returns 0. All tests run, a report is printed, and the notebook fails at the end if there is any error. That also makes the job fail.

| Type | Tests | Example |
|---|---|---|
| Uniqueness | 9 | `order_id` is unique in `fact_orders` |
| Not null | 21 | Every order has a `customer_key` |
| Referential integrity | 8 | Every `product_key` exists in `dim_product` |
| Valid ranges | 7 | Each customer has exactly one current version |
| Reconciliation | 10 | Total payments in gold equal total payments in silver |
| Alerts | 6 | Orders without items |

Five alerts are active. They are known oddities in the source data, and they become errors if they affect more than 2% of the orders:

- 775 orders without items
- 768 orders without a review
- 1 delivered order without a payment
- 2 card payments with 0 installments
- 4 items with a shipping limit date in 2020

**A bug that counting rows did not catch:** the first load of `order_reviews` had 4,938 false rows, because some comments contain line breaks. The CSV count and the table count matched, since both used the same wrong reader options. I fixed the reader and added checks that do not depend on it (decisions 10 and 11).

## Orchestration

`setup → bronze → silver (2 tasks in parallel) → gold dimensions → gold facts → quality tests`

The job runs every day at 05:00 and reads the notebooks from the `main` branch of this repository, so each run uses the published version. Its definition is in [jobs/olist_pipeline.yml](jobs/olist_pipeline.yml).

![Job run history](docs/images/job_runs.png)

*The 8-minute run includes about 4 minutes waiting in the Free Edition queue.*

## How to Run It

You need a [Databricks Free Edition](https://www.databricks.com/learn/free-edition) account and the [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle.

1. In Databricks, create a Git folder from this repository.
2. Run `00_setup`. It creates the `olist` catalog, the `bronze`, `silver` and `gold` schemas, and the volume.
3. Upload the CSV files to `/Volumes/olist/bronze/raw_data`. The geolocation file is not used.
4. Run these notebooks in order: `02`, `04`, `05`, `06`, `07`, `09`.
5. Open `10_business_questions` to see the results.

Every step can be run again without duplicating data.

## Trade-offs

| I chose | Instead of | What I gain and what it costs | When I would change |
|---|---|---|---|
| Spark on Databricks | PostgreSQL or DuckDB | I practice a platform built for large data. For 100,000 orders it is more than needed | In a real project of this size, I would start with PostgreSQL or DuckDB |
| Delta Lake | Plain Parquet | ACID transactions, `MERGE` and time travel, in exchange for a transaction log to maintain | Apache Iceberg, if several engines had to share the tables |
| Full reload | Incremental load | Simple and safe to repeat, but it recomputes everything every day | When reloading becomes slow or expensive. `08_merge_example` shows the first step |
| My own SQL tests | A data quality framework | I understand how each check works, but there is no history of results | When a team needs to follow quality over time |
| Databricks Jobs | Airflow | No extra infrastructure, but it is tied to one platform | When the pipeline has to coordinate several systems |
| Notebooks | Python modules with unit tests | Fast to build and easy to read, but harder to test and reuse | When more people maintain the code |

## What I Would Change in Production

- **Cost:** use the standard performance mode for the job. It starts a few minutes later, but it costs less, and nobody is waiting for a run at 05:00.
- **Scale:** load only new and changed orders with `MERGE` instead of reloading everything.
- **Security:** keep raw files in a separate landing zone with stricter permissions, and run the job with a service account instead of a personal user.
- **Maintenance:** define the job as code with Databricks bundles, and move the repeated check functions to a shared module.
- **Dashboard:** read from shared gold views, so the SQL is not repeated in the notebook and the dashboard.

## Project Structure

```text
├── notebooks/
│   ├── 00_setup                                     Catalog, schemas and volume
│   ├── 01_explore_raw_files                         First look at the CSV files
│   ├── 02_bronze_ingestion                          CSV files to bronze tables
│   ├── 03_data_profiling                            Nulls, duplicates, ranges and odd values
│   ├── 04_silver_orders_items_customers
│   ├── 05_silver_products_sellers_payments_reviews
│   ├── 06_gold_dimensions                           4 dimensions, including SCD type 2
│   ├── 07_gold_facts                                2 fact tables
│   ├── 08_merge_example                             MERGE and time travel on a copy
│   ├── 09_quality_tests                             61 tests
│   └── 10_business_questions                        Queries behind the dashboard
├── dashboards/                                      Dashboard definition
├── jobs/                                            Job definition
└── docs/                                            Design decisions, star schema and images
```

The documentation is in English. The notes inside the notebooks are mostly in Spanish.

## Next Steps

- Sample data and a starter notebook, to run the project without downloading the full dataset
- Incremental loads
- Seller-to-customer distance, to test whether it explains the late deliveries
- Continuous integration with GitHub Actions

## Dataset and License

The data is the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), published under the [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) license. It is not included in this repository. The code is available under the [MIT License](LICENSE).
