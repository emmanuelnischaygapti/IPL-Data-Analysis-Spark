# 🏏 IPL Data Analysis with PySpark

End-to-end big data pipeline analyzing Indian Premier League (IPL) cricket data using Apache Spark on Databricks and AWS S3.

![PySpark](https://img.shields.io/badge/PySpark-3.x-blue)
![Databricks](https://img.shields.io/badge/Platform-Databricks-red)
![AWS S3](https://img.shields.io/badge/Storage-AWS%20S3-orange)
![Python](https://img.shields.io/badge/Python-3.8%2B-yellow)

---

## Overview

This project processes and analyzes IPL cricket data spanning multiple seasons using Apache Spark's distributed computing engine. It covers the full data engineering lifecycle:

```
Raw CSV Files (AWS S3)
        ↓
  Schema Enforcement
        ↓
  Data Cleaning & Transformation (PySpark)
        ↓
  Spark SQL Analytics
        ↓
  Visualizations (Matplotlib / Seaborn)
```

---

## Tech Stack

| Technology | Role |
|-----------|------|
| **PySpark** | Distributed data processing engine |
| **Databricks** | Managed Spark cloud platform |
| **AWS S3** | Raw data lake storage |
| **Spark SQL** | SQL-based analytical queries |
| **Matplotlib & Seaborn** | Data visualization |
| **Pandas** | Local DataFrame conversion for plotting |

---

## Dataset

Five relational CSV files stored on AWS S3:

| File | Rows (approx) | Description |
|------|---------------|-------------|
| `Ball_By_Ball.csv` | ~500k | Every delivery: runs, extras, wickets, fielders |
| `Match.csv` | ~900 | Match-level: venue, toss, winner, season |
| `Player.csv` | ~500 | Player profiles: name, country, batting hand |
| `Player_Match.csv` | ~20k | Player performance per match appearance |
| `Team.csv` | ~20 | IPL team names and IDs |

---

## Key Analyses

| Analysis | Technique |
|----------|-----------|
| Top scoring batsmen per IPL season | Multi-table JOIN + GROUP BY + ORDER BY |
| Most economical bowlers in powerplay (overs 1–6) | Filtered aggregation + HAVING |
| Impact of toss on match outcomes | CASE WHEN conditional logic |
| Average runs scored in winning matches | JOIN across 4 tables |
| Score distribution across venues | Subquery + AVG/MAX aggregation |
| Most frequent dismissal types | GROUP BY + COUNT |
| Team win rate after winning toss | Conditional SUM / COUNT |

---

## PySpark Concepts Demonstrated

- **Schema enforcement** with `StructType` / `StructField` for type safety
- **Window functions** — running totals partitioned by match and innings
- **Conditional columns** — `when().otherwise()` for derived flags
- **Data cleaning** — `na.fill()`, `regexp_replace()`, `lower()`
- **Temp views** — bridging DataFrames and Spark SQL
- **`.toPandas()`** — converting distributed results for local visualization

---

## Project Structure

```
IPL-Data-Analysis-Spark/
├── IPL_Analysis.ipynb   ← Main Databricks notebook (PySpark + SQL + Viz)
├── requirements.txt     ← Python dependencies
├── .gitignore           ← Excludes data files, credentials, checkpoints
└── README.md
```

---

## How to Run

### Prerequisites
- Databricks workspace (Community Edition works)
- AWS S3 bucket with IPL CSV files uploaded
- S3 bucket configured with public read access (or IAM role attached to cluster)

### Steps

1. **Upload data to S3**
   ```
   s3://your-bucket-name/Ball_By_Ball.csv
   s3://your-bucket-name/Match.csv
   s3://your-bucket-name/Player.csv
   s3://your-bucket-name/Player_match.csv
   s3://your-bucket-name/Team.csv
   ```

2. **Import notebook into Databricks**
   - Workspace → Import → Upload `IPL_Analysis.ipynb`

3. **Update S3 paths**
   - Replace `ipl-analysis-bucket-emmanuel` with your bucket name in all `.load()` calls

4. **Attach cluster and run**
   - Databricks: Serverless cluster or any Spark 3.x runtime
   - Click **Run All**

### Local Development (optional)
```bash
pip install -r requirements.txt
jupyter notebook IPL_Analysis.ipynb
```
> Note: Local mode requires updating S3 paths to local file paths and configuring AWS credentials.

---

## Architecture Deep Dive

```
┌─────────────────────────────────────┐
│           AWS S3 (Data Lake)        │
│  Ball_By_Ball.csv  Match.csv  ...   │
└──────────────┬──────────────────────┘
               │  spark.read.schema(...).format("csv").load("s3a://...")
               ▼
┌─────────────────────────────────────┐
│     PySpark DataFrames              │
│  - Schema enforcement (StructType)  │
│  - Filter wides/noballs             │
│  - Window functions (running total) │
│  - Derived columns (high_impact)    │
└──────────────┬──────────────────────┘
               │  createOrReplaceTempView(...)
               ▼
┌─────────────────────────────────────┐
│     Spark SQL (In-memory catalog)   │
│  - Multi-table JOINs                │
│  - GROUP BY / HAVING                │
│  - CASE WHEN / ORDER BY             │
└──────────────┬──────────────────────┘
               │  .toPandas()
               ▼
┌─────────────────────────────────────┐
│  Matplotlib / Seaborn (local viz)   │
│  - Bar charts, Count plots          │
│  - Horizontal bar charts            │
└─────────────────────────────────────┘
```

---

## Interview Talking Points

- Why use `StructType` over schema inference? → **Type safety + 2x faster reads** (no extra scan pass)
- Why register temp views? → Enables **SQL syntax** on top of DataFrames without copying data
- Why filter wides/noballs? → Ensures **accurate batting statistics** (extras don't count toward batsman's score)
- Why `toPandas()` at the end? → Spark is for distributed compute; Matplotlib runs **locally on driver**
- Window function use case → **Running totals** without self-joins, computed in one pass

---

## Potential Improvements (Production Roadmap)

- [ ] Partition data by `season_year` in S3 for partition pruning
- [ ] Use Delta Lake format instead of raw CSV for ACID transactions
- [ ] Add data quality checks with Great Expectations or Deequ
- [ ] Orchestrate with Apache Airflow DAGs
- [ ] Cache frequently joined DataFrames with `.cache()`
- [ ] Add unit tests with `pytest` + `pyspark.sql.testing`
- [ ] Parameterize S3 bucket via Databricks widgets

---

*Built as part of a big data engineering portfolio project using Databricks Community Edition and AWS S3.*
