# Retail Sales & Supply Chain Performance Analysis — 2025

**Dataset disclosure.** This report analyzes a deterministic **synthetic** dataset of simulated retail orders generated inside a Databricks portfolio lab: 20,125 raw records covering January through December 2025, four U.S. regions (Northeast, Midwest, South, West) and five product categories (Home, Apparel, Beauty, Grocery, Electronics). Each valid deduplicated row represents one order, and each order contains one product category. All figures below were computed from executed notebook results and validated Delta tables; they demonstrate the behavior of the pipeline, not real market conditions or company performance.  [Source 1](#source-1)

## 1. Executive Summary

The objective of this project was to build and validate a production-style retail analytics lakehouse on Databricks: ingest raw order records, enforce data quality through deduplication, domain-rule validation and quarantine, publish governed Gold-layer reporting tables, and quantify sales, customer and supply-chain performance for calendar year 2025.

The pipeline met every data-quality target: all 12 validation checks passed, and delivered sales reconciled exactly — to the cent — across all three Gold tables.  [Source 2](#source-2)

| Key performance indicator | Result |
| --- | --- |
| Raw records ingested (Bronze) | 20,125 |
| Clean orders (Silver) | 20,000 |
| Data quality checks passed | 12 of 12 |
| Delivered sales (2025) | $5,619,771.80 |
| Delivered orders | 18,000 (90% of clean orders) |
| On-time delivery rate | 61.11% |
| Late deliveries | 7,000 (38.89% of delivered orders) |
| Peak sales month | March 2025 — $489,223.92 |
| Leading region | Northeast — $1,613,504.16 (28.71% of sales) |
| Leading category | Home — $1,201,771.10 (21.38% of sales) |
| Top-10 customer concentration | 1.44% of delivered sales |

Principal findings:

* Sales were stable month to month, averaging roughly $468.3K, with March the peak at $489,223.92 and February the trough at $431,545.18 — a 13.4% peak-to-trough spread. A single year of synthetic data does not support a conclusion about seasonality.  [Source 3](#source-3)
* The Northeast and Midwest together contributed 57.14% of delivered sales; the South and West accounted for the remaining 42.86%.  [Source 4](#source-4)
* Category sales were balanced: every category contributed between 18.70% and 21.38% of delivered sales, with Home the narrow leader.  [Source 5](#source-5)
* Supply-chain performance was the weakest measured area: 38.89% of delivered orders arrived late, and the West region's on-time rate (57.40%) trailed the overall rate by 3.71 percentage points.  [Source 6](#source-6)
* Customer revenue was broadly distributed across 1,500 customers; the ten largest customers represented only 1.44% of delivered sales, indicating minimal concentration risk.  [Source 7](#source-7)

## 2. Data Architecture

The solution runs on Databricks notebooks using PySpark for data engineering, Spark SQL for business analysis, and Delta Lake managed tables governed by Unity Catalog in the `retail_lakehouse_portfolio` schema.  [Source 8](#source-8)

The Bronze–Silver–Gold medallion architecture separates raw ingestion, quality enforcement and curated reporting:  [Source 9](#source-9)

| Layer | Table | Role | Rows |
| --- | --- | --- | --- |
| Bronze | bronze_orders | Raw, source-like ingestion of all records, including duplicates and invalid rows | 20,125 |
| Silver | silver_orders | Deduplicated, rule-validated clean orders with delivered-sales and on-time flags | 20,000 |
| Silver | silver_quarantine | Invalid records retained separately with a failure reason for inspection | 25 |
| Gold | gold_monthly_region | Monthly sales and fulfillment by region (12 months × 4 regions) | 48 |
| Gold | gold_category_sales | Category-level orders, delivery counts and sales | 5 |
| Gold | gold_customer_value | Per-customer order counts and delivered sales | 1,500 |

Bronze captured every incoming record unchanged; Silver removed exact duplicates, applied required-field and domain-rule validation, and computed delivered-sales and delivery-performance flags; Gold aggregated the clean data into three reporting tables, with percentages calculated from counts rather than unweighted subgroup averages.  [Source 10](#source-10)

Delta Lake provides the storage backbone: `DESCRIBE DETAIL` confirms the Delta format for silver_orders, and `DESCRIBE HISTORY` returns the table's transaction-log version history (version 0, CREATE OR REPLACE TABLE AS SELECT), enabling ACID guarantees and time-travel auditability.  [Source 11](#source-11)

## 3. Data Quality

Ingestion seeded 20,125 raw records: 20,000 valid orders, 100 exact duplicates and 25 orders with invalid quantities. Unit prices are stored as integer cents so that revenue can be reconciled exactly, without floating-point error.  [Source 12](#source-12)

Cleaning and quarantine results: 100 exact duplicates were removed, 25 invalid rows were quarantined with an explicit failure reason (for example, "Failed required field or domain rule"), and raw-to-clean accounting holds exactly — 20,125 raw = 100 duplicates + 25 quarantined + 20,000 clean.  [Source 13](#source-13)

Revenue reconciliation confirmed delivered sales of $5,619,771.80 across 18,000 delivered orders (61.11% on-time) matching exactly across all three Gold tables.  [Source 14](#source-14)

All 12 validation checks passed on the live run:  [Source 2](#source-2)

| # | Validation check | Result |
| --- | --- | --- |
| 1 | Raw row count | PASS |
| 2 | Exact duplicates removed | PASS |
| 3 | Invalid rows quarantined | PASS |
| 4 | Clean order count | PASS |
| 5 | Raw-to-clean reconciliation | PASS |
| 6 | Unique order IDs | PASS |
| 7 | Positive quantities and prices | PASS |
| 8 | Customer coverage | PASS |
| 9 | Monthly grain | PASS |
| 10 | Gold order counts reconcile | PASS |
| 11 | Gold sales reconcile exactly | PASS |
| 12 | On-time counts valid | PASS |

## 4. Sales Performance

### Monthly sales trend

Total delivered sales of $5,619,771.80 were generated by the 18,000 delivered orders within the 20,000 clean orders; the remaining 2,000 clean orders were cancelled or returned and contribute no delivered sales. Monthly sales averaged roughly $468.3K and moved within a narrow band: March was the peak month at $489,223.92, February the trough at $431,545.18, and December closed the year at $488,215.31. Monthly on-time rates stayed between 60.71% and 61.44% throughout the year.  [Source 15](#source-15)

![9.1 Monthly Sales Trends](screenshots/monthly_sales.png)

| order_month | sales_usd | orders | on_time_pct |
| --- | --- | --- | --- |
| 2025-01-01 | 464227.04 | 1700 | 60.71 |
| 2025-02-01 | 431545.18 | 1535 | 61.44 |
| 2025-03-01 | 489223.92 | 1700 | 61.16 |
| 2025-04-01 | 465383.43 | 1644 | 61.17 |
| 2025-05-01 | 467478.11 | 1700 | 60.80 |
| 2025-06-01 | 462876.58 | 1644 | 61.11 |
| 2025-07-01 | 471264.50 | 1698 | 61.08 |
| 2025-08-01 | 472073.81 | 1698 | 61.36 |
| 2025-09-01 | 462129.53 | 1642 | 61.11 |
| 2025-10-01 | 485050.46 | 1699 | 61.02 |
| 2025-11-01 | 460303.93 | 1642 | 61.18 |
| 2025-12-01 | 488215.31 | 1698 | 61.23 |

### Regional sales contribution

The Northeast led with $1,613,504.16 (28.71% of delivered sales), followed closely by the Midwest at $1,597,544.28 (28.43%). The South contributed $1,215,948.32 (21.64%) and the West $1,192,775.04 (21.22%). The top two regions together accounted for 57.14% of delivered sales.  [Source 16](#source-16)

![9.2 Regional Sales Contribution](screenshots/regional_sales.png)

| region | orders | sales_usd | on_time_pct |
| --- | --- | --- | --- |
| Northeast | 5714 | 1613504.16 | 61.11 |
| Midwest | 5715 | 1597544.28 | 61.09 |
| South | 4285 | 1215948.32 | 64.84 |
| West | 4286 | 1192775.04 | 57.40 |

### Product category performance

Home was the leading category at $1,201,771.10 (21.38% of delivered sales), followed by Apparel ($1,166,647.27; 20.76%), Beauty ($1,103,422.10; 19.63%), Grocery ($1,097,200.10; 19.52%) and Electronics ($1,050,731.23; 18.70%). Category sales were evenly distributed — the spread between the strongest and weakest category was only 2.68 percentage points.  [Source 16](#source-16)

![9.3 Product Category Performance](screenshots/category_sales.png)

| category | orders | delivered_orders | sales_cents | sales_usd |
| --- | --- | --- | --- | --- |
| Home | 4001 | 3637 | 120177110 | 1201771.10 |
| Apparel | 3999 | 3635 | 116664727 | 1166647.27 |
| Beauty | 4000 | 3546 | 110342210 | 1103422.10 |
| Grocery | 4000 | 3636 | 109720010 | 1097200.10 |
| Electronics | 4000 | 3546 | 105073123 | 1050731.23 |

## 5. Customer Analytics

Delivered sales were spread across 1,500 customers, averaging $3,746.51 per customer. The ten highest-value customers combined for $80,999.05 — only 1.44% of total delivered sales — so revenue does not depend on a small set of accounts. The leading customer (#792) generated $8,414.35 across 14 delivered orders, and every top-10 customer placed 13–14 orders with all orders delivered.  [Source 7](#source-7)

![9.4 Top 10 Customers](screenshots/top_customers.png)

| customer_id | orders | delivered_orders | sales_cents | sales_usd |
| --- | --- | --- | --- | --- |
| 792 | 14 | 14 | 841435 | 8414.35 |
| 857 | 14 | 14 | 826945 | 8269.45 |
| 12 | 14 | 14 | 816305 | 8163.05 |
| 922 | 14 | 14 | 812455 | 8124.55 |
| 1272 | 13 | 13 | 806145 | 8061.45 |
| 1032 | 13 | 13 | 804260 | 8042.60 |
| 77 | 14 | 14 | 801815 | 8018.15 |
| 532 | 14 | 14 | 799890 | 7998.90 |
| 987 | 14 | 14 | 797965 | 7979.65 |
| 1337 | 13 | 13 | 792690 | 7926.90 |

## 6. Supply Chain Performance

Of 18,000 delivered orders, 11,000 arrived on time — an overall on-time rate of 61.11% — while 7,000 deliveries (38.89%) were late. Cancelled and returned orders are excluded from delivery metrics.  [Source 6](#source-6)

Regional fulfillment varied materially around the 61.11% benchmark:  [Source 16](#source-16)

| Region | Delivered orders | On-time orders | On-time rate | vs. overall (61.11%) |
| --- | --- | --- | --- | --- |
| South | 3,857 | 2,501 | 64.84% | +3.73 pp |
| Northeast | 5,143 | 3,143 | 61.11% | +0.00 pp |
| Midwest | 5,143 | 3,142 | 61.09% | −0.02 pp |
| West | 3,857 | 2,214 | 57.40% | −3.71 pp |

![9.5 Regional Delivery Performance](screenshots/delivery_performance.png)

The South outperformed every other region by more than 3.7 percentage points, while the West was the only region materially below the overall rate. On-time performance was also stable over time, holding between 60.71% and 61.44% every month of the year.  [Source 15](#source-15)

## 7. Business Recommendations

The following areas warrant investigation, identified strictly from the observed results in this dataset:

* **Investigate West-region fulfillment.** At 57.40% on-time — 3.71 percentage points below the overall rate — the West is the largest regional gap and the natural first target for a delivery-process review.
* **Study the South region's delivery operations.** Its 64.84% on-time rate exceeds every other region by more than 3.7 percentage points; a real-world follow-up could compare delivery processes with the West, if routing and carrier data were available. This dataset does not establish the reason for the gap.
* **Assess the late-delivery rate.** With 7,000 of 18,000 delivered orders arriving late (38.89%), shipping windows and carrier performance are a priority area to investigate; the data establishes the rate itself, not its causes.
* **Examine demand stability.** Monthly sales varied only 13.4% from peak to trough, but a single year of synthetic data cannot establish seasonality; multi-year data would be needed before setting planning baselines on monthly patterns.
* **Consider the balanced portfolio.** No region exceeds 28.71% and no category exceeds 21.38% of sales, and the top-10 customers hold just 1.44% — on this evidence, broad-based growth and retention approaches merit consideration over programs concentrated on a few regions, categories or accounts.

## 8. Conclusion

The project delivered a complete, validated retail lakehouse: 20,125 raw records were ingested, deduplicated and validated into 20,000 clean orders with 25 invalid rows preserved for review; 12 of 12 data-quality checks passed; and $5,619,771.80 in delivered sales reconciled exactly across all Gold tables. Six managed Delta tables in Unity Catalog provide governed, auditable storage with transaction-log history, and the Gold layer supports monthly, regional, category and customer reporting.

The analysis surfaced stable monthly sales averaging roughly $468.3K with a March peak, a balanced regional and category mix led by the Northeast and Home, minimal customer concentration at 1.44% for the top ten, and an on-time delivery rate of 61.11% with a clear West-region gap of −3.71 percentage points.

The recommendations above identify investigation areas suggested by the measured results; their value here is as a demonstration of how a medallion lakehouse turns raw records into decision-ready metrics. Because the dataset is synthetic and deterministic, the findings illustrate pipeline capability — not real market behavior. The architecture is designed to support larger datasets, although scalability was not benchmarked here, and adapting it for production would additionally call for appropriate source connectors, orchestration and monitoring for live data.

## 9. Natural-Language Analytics with Databricks Genie

As a final verification step, Databricks Genie was connected to this workspace and used to execute a live SQL query against workspace.retail_lakehouse_portfolio.gold_monthly_region. Genie independently returned figures matching the pipeline's own validation: 20,000 total orders, 18,000 delivered orders, $5,619,771.80 in delivered sales and a weighted on-time delivery rate of 61.11% — the same values confirmed by the 12 validation checks.  [Source 2](#source-2)

This demonstration illustrates the value of natural-language analytics: business stakeholders can ask questions of the governed Gold-layer tables in plain English and receive SQL-backed answers without writing SQL themselves, while Unity Catalog continues to govern access to the underlying data. A dedicated Genie Agent — "Retail Intelligence — Sales & Supply Chain Analytics" — has since been created and configured over these three Gold tables, with the business rules, five validated example SQL queries and eight sample questions documented in the notebook. In a specific executive-summary test, it returned all nine requested business metrics matching the validated Gold-table values — a successful single test, not a guarantee of universal accuracy across all possible questions.

### Genie validation evidence

![Genie executive summary](screenshots/genie_executive_summary.png)

![Genie delivery results](screenshots/genie_delivery_performance.png)

## Sources

All numbered sources refer to saved results in [Retail_Sales_Lakehouse.ipynb](Retail_Sales_Lakehouse.ipynb). The figures and tables are preserved from the final Databricks export. Charts are static renders of saved HTML output; Genie images are screenshots from the dedicated agent test.

<a id="source-1"></a>

**Source 1.** Notebook section 1. Project Overview, cell 1.

<a id="source-2"></a>

**Source 2.** Notebook section 6. Data Quality and Revenue Reconciliation, cell 11.

<a id="source-3"></a>

**Source 3.** Notebook section 9.1 Monthly Sales Trends, cell 20.

<a id="source-4"></a>

**Source 4.** Notebook section 9.2 Regional Sales Contribution, cell 22.

<a id="source-5"></a>

**Source 5.** Notebook section 9.3 Product Category Performance, cell 24.

<a id="source-6"></a>

**Source 6.** Notebook section 9.5 Regional Delivery Performance, cell 28.

<a id="source-7"></a>

**Source 7.** Notebook section 9.4 Top 10 Customers, cell 26.

<a id="source-8"></a>

**Source 8.** Notebook section 8. Delta Lake and Unity Catalog Verification, cell 17.

<a id="source-9"></a>

**Source 9.** Notebook section 5. Gold Layer, cell 9.

<a id="source-10"></a>

**Source 10.** Notebook section See notebook, cell 8.

<a id="source-11"></a>

**Source 11.** Notebook section 8. Delta Lake and Unity Catalog Verification, cell 16.

<a id="source-12"></a>

**Source 12.** Notebook section See notebook, cell 4.

<a id="source-13"></a>

**Source 13.** Notebook section 4. Silver Layer, cell 7.

<a id="source-14"></a>

**Source 14.** Notebook section See notebook, cell 10.

<a id="source-15"></a>

**Source 15.** Notebook section 7. Exploratory Business Analysis — monthly query, cell 13.

<a id="source-16"></a>

**Source 16.** Notebook section 7. Exploratory Business Analysis — regional, category and customer queries, cell 14.

