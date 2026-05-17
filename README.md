# IPL-Data-Analysis-Spark
IPL Data Analysis using PySpark and Databricks
# 🏏 IPL Data Analysis with PySpark

End-to-end big data pipeline analyzing Indian Premier League cricket data using Apache Spark on Databricks and AWS S3.

![PySpark](https://img.shields.io/badge/PySpark-3.x-blue) ![Databricks](https://img.shields.io/badge/Platform-Databricks-red) ![AWS](https://img.shields.io/badge/Storage-AWS%20S3-orange)

## Overview
This project processes and analyzes IPL cricket data spanning multiple seasons using Apache Spark's distributed computing engine. It covers the full data engineering lifecycle — from raw CSV ingestion on AWS S3 to insightful visualizations — demonstrating real-world big data skills.

## Tech Stack
- **PySpark** — distributed data processing
- **Databricks** — cloud Spark platform
- **AWS S3** — cloud data storage
- **Spark SQL** — SQL-based analytics
- **Matplotlib & Seaborn** — data visualization
- **Pandas** — local data manipulation

## Architecture
```
AWS S3 (CSV) → Spark DataFrames → Transform & Clean → Spark SQL → Visualizations
```

## Dataset
| File | Description |
|------|-------------|
| Ball_By_Ball.csv | Every delivery bowled (runs, extras, wickets) |
| Match.csv | Match-level data (venue, toss, winner, season) |
| Player.csv | Player profiles (name, country, batting hand) |
| Player_Match.csv | Player performance per match |
| Team.csv | IPL team names and IDs |

## Key Analyses
- 📊 Top scoring batsmen per IPL season
- 🎯 Most economical bowlers in powerplay overs (1–6)
- 🏆 Impact of toss on match outcomes
- 🏏 Average runs scored in winning matches
- 🏟️ Score distribution across venues
- ❌ Most frequent dismissal types
- 🔄 Team win rate after winning toss

## How to Run
1. Upload CSV files to your S3 bucket
2. Open `IPL_Analysis.ipynb` in Databricks
3. Update S3 paths to your bucket name
4. Click **Run all**

## Project Structure
```
IPL-Data-Analysis-Spark/
├── IPL_Analysis.ipynb   ← main notebook
└── README.md
```

## Setup
- S3 bucket policy: public read access required
- Databricks: Serverless or any Spark-enabled cluster
- Python packages: pyspark, matplotlib, seaborn, pandas

---
*Built as part of a big data engineering learning project using Databricks Community Edition and AWS S3.*
