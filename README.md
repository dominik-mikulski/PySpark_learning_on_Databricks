# PySpark Learning Project

## Overview
Self-learning project to practice basic and advanced Spark on Databricks platform. Uses a retail transactions dataset to demonstrate DataFrame operations, transformations, window functions, and data quality patterns.

## Context
Personal learning project with a goal to practice Spark to strengthen hand-on technical skills. 

## Implementation Notes

The notebook progresses from basic to advanced operations:

**Basic Operations:**
- Reading CSV data, schema inference
- Data inspection (show, describe, count)
- Column selection, filtering, groupBy aggregations
- Date parsing and transformations

**Advanced Operations:**
- Slowly Changing Dimension (Type 2) - Tracks customer geography changes over time using window functions (lead/lag) with validFrom/validTo versioning
- Customer Lifetime Value - Multi-grain aggregation (line items → invoices → customers) with data quality handling
- Data Quality Profiling - Null rates, anomaly detection, ratio-based metrics across multiple grains

## Technical Patterns
- Window functions for state change detection
- Lead/lag for historical versioning
- Multi-level aggregations
- Date parsing and null handling
- Data quality profiling

## How to Replicate

### 1. Setup Databricks Community Edition

1. Sign up at [databricks.com/try-databricks](https://databricks.com/try-databricks)
2. Select "Community Edition" (free tier)

### 2. Download the Dataset

Download from [Kaggle - Online Retail Dataset](https://www.kaggle.com/datasets/tunguz/online-retail?resource=download)
- Requires free Kaggle account
- Download `online_retail.csv` (~43 MB)

### 3. Upload Data to Databricks

1. In Databricks, go to **Catalog** → click **Create** → select **Volume**
2. Set: Name = `vol1`, Catalog = `workspace`, Schema = `default`
3. Upload `online_retail.csv` to the volume
4. Copy the file path: `/Volumes/workspace/default/vol1/online_retail.csv`

### 4. Run the Notebook

1. Import `Spark_Exercises.ipynb` into your workspace
2. The first cell loads the CSV with inferred schema:
```python
df = spark.read.format("csv")\
    .option("header", "true")\
    .option("inferSchema", "true")\
    .load("/Volumes/workspace/default/vol1/online_retail.csv")
```
3. Update the path in the first cell if you used a different volume name
4. Start cluster (takes ~5 minutes)
5. Run cells sequentially

## Files
- `Spark_Exercises.ipynb` - Main implementation

## Dataset
**Source:** [Online Retail Dataset](https://www.kaggle.com/datasets/tunguz/online-retail?resource=download) (Kaggle)  
**Description:** UK-based online retail transactions, December 2010 - December 2011  
**Size:** 541,909 rows, 8 columns  
**License:** CC0 Public Domain

## Technical Environment
Databricks Community Edition (pre-configured cluster, 15GB RAM, 2 cores). Dataset size works well within free tier limitations.

---

**Dominik Mikulski**  
Transitioning from 12 years of data analytics leadership to hands-on data engineering  
[LinkedIn](https://www.linkedin.com/in/dominikmikulski/) | [dominik.mikulski@gmail.com](mailto:dominik.mikulski@gmail.com)
