# Retail Sales & Supply Chain Lakehouse

**Databricks · PySpark · Spark SQL · Delta Lake · Unity Catalog · Databricks Genie**

An end-to-end retail analytics portfolio project that turns synthetic order records into validated, governed reporting tables, executive visualizations and SQL-backed conversational analytics. The project covers the 2025 calendar year across four U.S. regions and five product categories.

> **Dataset disclosure:** All records and business results are deterministic and synthetic. This project demonstrates analytical and engineering methods, not actual retailer performance.

[Open the notebook](Retail_Sales_Lakehouse.ipynb) · [Read the executive report](Retail_Executive_Report.md) · [View validation results](validation_results.txt)

## Video demonstration

[**Watch the Genie Agent demonstration (MP4 · 1:21)**](demo/retail_genie_demo.mp4)

The recording shows three natural-language questions covering delivered sales by region, regional on-time delivery and late deliveries, and the top five customers. Query wait times were trimmed for clarity; the displayed results come from the actual agent.

## Executive dashboard

![Executive dashboard: sales, orders, customers and delivery performance](screenshots/executive_dashboard.png)

*Static rendering of the executed notebook's custom HTML/SVG dashboard. The original Python code recreates the dashboard in Databricks.*

## Project results

| Data engineering | Result | Business analytics | Result |
| --- | ---: | --- | ---: |
| Raw records | 20,125 | Delivered gross sales | $5,619,771.80 |
| Valid unique orders | 20,000 | Delivered orders | 18,000 |
| Exact duplicates removed | 100 | On-time delivery | 61.11% |
| Invalid records quarantined | 25 | Late deliveries | 7,000 |
| Managed Delta tables | 6 | Customers | 1,500 |
| Data quality checks | 12/12 passed | Genie executive-summary test | 9/9 requested metrics matched |

## Architecture

```mermaid
flowchart TD
    A[Deterministic synthetic data: 20,125 raw records] --> B[Bronze: bronze_orders]
    B --> C[Exact deduplication and domain validation]
    C --> D[Silver: silver_orders - 20,000 clean orders]
    C --> E[Quarantine: silver_quarantine - 25 invalid records]
    D --> F[Gold: gold_monthly_region]
    D --> G[Gold: gold_category_sales]
    D --> H[Gold: gold_customer_value]
    D --> V[12 validation checks and revenue reconciliation]
    F --> I[Executive dashboard and report]
    G --> I
    H --> I
    F --> J[Dedicated Genie Agent]
    G --> J
    H --> J
```

The pipeline uses managed Delta tables in Unity Catalog. Exact duplicate rows are removed, invalid rows are retained with failure reasons, and integer-cent arithmetic supports exact revenue reconciliation. Delivery percentages are calculated from aggregated counts rather than averaging subgroup percentages.

| Layer | Table | Rows | Purpose |
| --- | --- | ---: | --- |
| Bronze | `bronze_orders` | 20,125 | Raw ingestion |
| Silver | `silver_orders` | 20,000 | Validated unique orders |
| Quarantine | `silver_quarantine` | 25 | Invalid records and failure reasons |
| Gold | `gold_monthly_region` | 48 | Month-by-region sales and fulfillment |
| Gold | `gold_category_sales` | 5 | Product category performance |
| Gold | `gold_customer_value` | 1,500 | Customer-level order and sales metrics |

## Analytical findings

- **Sales:** March led the year with $489,223.92 in delivered sales. Average monthly sales were approximately $468.3K; one synthetic year cannot establish seasonality.
- **Regions:** Northeast led with $1.61M (28.71%); Northeast and Midwest together generated 57.14% of delivered sales.
- **Products:** Home led with $1.20M (21.38%), with relatively balanced sales across the five categories.
- **Customers:** Customer #792 led with $8,414.35; the top ten represented 1.44% of delivered sales.
- **Delivery:** South recorded the highest on-time rate (64.84%); West recorded the lowest (57.40%), 3.71 percentage points below the overall rate. The dataset does not establish the causes of late deliveries.

### Visualization gallery

| Sales trend | Regional contribution |
| --- | --- |
| [![Monthly regional sales trends](screenshots/monthly_sales.png)](screenshots/monthly_sales.png) | [![Regional sales contribution](screenshots/regional_sales.png)](screenshots/regional_sales.png) |
| **Product category performance** | **Top ten customers** |
| [![Product category sales](screenshots/category_sales.png)](screenshots/category_sales.png) | [![Customer leaderboard](screenshots/top_customers.png)](screenshots/top_customers.png) |

![Weighted regional delivery performance](screenshots/delivery_performance.png)

## Conversational BI with Databricks Genie

A dedicated agent, **Retail Intelligence — Sales & Supply Chain Analytics**, was configured over the three Gold tables, with business definitions, five validated SQL examples and eight sample questions. The agent uses delivered sales as the revenue measure and weighted on-time rates; it is instructed to avoid joining unrelated aggregate tables or double-counting metrics.

![Dedicated Genie Agent landing page](screenshots/genie_agent_home.png)

In a single executive-summary test, all nine requested business metrics matched the known notebook results. This is observed test performance, not a guarantee of accuracy for all questions.

![Natural-language executive summary test](screenshots/genie_executive_summary.png)

![Genie regional delivery performance](screenshots/genie_delivery_performance.png)

Additional test evidence: [prompt](screenshots/genie_validation_prompt.png) · [monthly trend](screenshots/genie_monthly_sales.png) · [regional sales](screenshots/genie_regional_sales.png) · [category sales](screenshots/genie_category_sales.png) · [customer ranking](screenshots/genie_top_customers.png) · [delivery rankings](screenshots/genie_delivery_rankings.png).

## Reproduce the pipeline

1. Import `Retail_Sales_Lakehouse.ipynb` into a Databricks Python notebook. Attach compatible serverless compute with PySpark, Delta Lake, pandas, and access to a writable Unity Catalog catalog.
2. Confirm the setup cell's current catalog and project schema (`retail_lakehouse_portfolio`). Use an isolated sandbox, not a production schema.
3. Run executable cells in order. The notebook generates the data locally in Spark, writes six managed tables, validates the pipeline, and creates the original HTML visualizations with `displayHTML`.
4. Check that the validation cell prints `12/12 checks passed` and that the reconciled gross sales equal `$5,619,771.80`.
5. Optionally configure a Genie Agent on the three Gold tables following section 11 of the notebook; it requires compatible Databricks permissions and a SQL warehouse. The public notebook does not recreate the private agent, notebook dashboard or report as workspace objects.

**Write behavior:** Running the pipeline uses overwrite mode for the six named project tables. No external dataset or credentials are included or required in the notebook. The original executed outputs are preserved as tables/text and static chart images in the public copy.

## Repository contents

```text
Retail-Analytics-Databricks-Lakehouse/
├── README.md
├── Retail_Sales_Lakehouse.ipynb
├── Retail_Executive_Report.md
├── validation_results.txt
├── demo/
│   └── retail_genie_demo.mp4
└── screenshots/
    ├── executive_dashboard.png
    ├── monthly_sales.png
    ├── regional_sales.png
    ├── category_sales.png
    ├── top_customers.png
    ├── delivery_performance.png
    └── genie_*.png (9 test screenshots)
```

## Scope and limitations

This is a batch, synthetic-data portfolio implementation. It does not establish real-world seasonality, causal drivers of delivery performance, or production-scale performance. Production adaptation would require source integration, scheduling, monitoring, access controls and testing. Native Databricks UI objects remain in the original workspace; the public export replaces workspace-specific chart outputs with PNGs, removes internal metadata and converts report citations and embeds to portable Markdown.
