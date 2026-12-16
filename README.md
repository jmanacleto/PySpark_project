> *English README for recruiters & ATS — Notebook de estudo com PySpark SQL.*

# PySpark Study Notebook — Cleaning & Feature Preparation

A foundational **study notebook** (`PySpark_project.ipynb`) practicing PySpark `SparkSession` setup, explicit schema definition, basic null/price filtering (`df.filter(col("price") > 0)`), and `VectorAssembler` feature preparation for MLlib.

- **Stack:** Python · PySpark · Spark SQL
- **Scope / Limitations:** Introductory study exercise on sample data (`dados.csv`), not a production pipeline. For a complete Medallion Lakehouse pipeline with Delta Lake, `MERGE`, and Time Travel, see [`lakehouse-mini`](https://github.com/jmanacleto/lakehouse-mini).
