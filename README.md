# E-commerce Medallion Pipeline (Databricks)

End-to-end Bronze → Silver → Gold pipeline on Databricks using PySpark, Delta Lake and Unity Catalog.
Built while following a Databricks course on YouTube ([course name / link]).

## Data
300K customers, 50K products, ~183K order lines (92 daily files, Aug–Oct 2025), plus brands, categories and a date table.

## Layers
- **Bronze:** raw CSVs from Volumes → Delta tables, with source-file and ingestion metadata.
- **Silver:** deduplication, null handling, type and date fixes, code/spelling standardisation.
- **Gold:** star schema (fact_order_items + product, customer, date dimensions), 7-currency conversion to INR, denormalised BI view.

## Notebooks
1_setup · 2_medallion_processing_dim · 3_medallion_processing_fact

## Tools
Databricks (Free Edition), PySpark, Spark SQL, Delta Lake, Unity Catalog
