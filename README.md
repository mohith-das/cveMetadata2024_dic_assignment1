# README.md

# CVE 2024 Data Engineering Pipeline (Bronze → Silver → Gold)

## Project Overview

This repository implements a complete end-to-end data engineering pipeline using **Databricks Community Edition** following the **Medallion Architecture** (Bronze, Silver, Gold).

The pipeline ingests and processes CVE (Common Vulnerabilities & Exposures) data from JSON files, normalizes nested structures, and performs exploratory analysis to understand trends, risks, and vendor distributions for the year **2024**.

Technologies used:

- PySpark
- Delta Lake
- Unity Catalog
- SQL

This repository satisfies all requirements for the assignment, including ingestion, transformation, reproducibility, and SQL analysis.

---

## Repository Structure

```
├── 01_ingest_cvelist.ipynb    # Bronze: ingestion + filtering + DQ checks
├── 02_bronze_to_silver.ipynb                 # Silver: normalization + explode + saveAsTable
├── 03_exploratory_analysis.ipynb             # Gold: SQL EDA views + insights
├── screenshots/                              # Screenshots of Results
└── README.md
```

---

## 1. Bronze Layer – Ingestion & Data Quality

**Notebook:** `01_ingest_cvelist.ipynb`

### Completed Tasks

- Reads CVE JSON files from a Databricks Volume.
- Attaches source lineage with `_source_file`.
- Filters records to only include **2024** using `cveMetadata.datePublished`.
- Sanitizes column names for Delta Lake compatibility.
- Performs mandatory data quality checks:

  - Count ≥ 30,000
  - No NULL `cveId`
  - Unique CVE IDs

- Writes Delta table to:

  ```
  /Volumes/workspace/default/assignment1/bronze_raw
  ```

- Registers table:

  ```
  workspace.default.cve_bronze_records
  ```

- Displays schema, DESCRIBE DETAIL, and sample rows.

**Outcome:**
A reproducible and validated raw layer ready for normalization.

---

## 2. Silver Layer – Normalization & JSON Parsing

**Notebook:** `02_bronze_to_silver.ipynb`

### Completed Tasks

- Parses nested JSON using `from_json` and auto-inferred schema via `schema_of_json`.
- Builds a clean **core CVE dimension table** including:

  - cve_id
  - date_published
  - description (English only)
  - cvss_base_score (both CNA and ADP supported)
  - cvss_vector
  - source lineage

- Constructs **affected products fact table** via `explode_outer`:

  - vendor
  - product
  - version
  - version_status
  - lessThan / lessThanOrEqual

- Handles CVE records with missing version entries.
- Saves both normalized tables using:

  ```
  saveAsTable('workspace.cve_silver.core')
  saveAsTable('workspace.cve_silver.affected_products')
  ```

### Row Counts

- `core` table: ~40,274 rows
- `affected_products` table: ~246,497 rows

**Outcome:**
A fully normalized Silver layer meeting all assignment rubric requirements.

---

## 3. Gold Layer – SQL Analysis & Insights

**Notebook:** `03_exploratory_analysis.ipynb`

### Created SQL Views

- `v_core`
- `v_affected`
- `v_monthly_counts`
- `v_severity_buckets`
- `v_top_vendors`
- `v_month_severity`

### Analyses Performed

1. **Temporal Trends**

   - Monthly CVE counts for 2024.

2. **Risk Distribution**

   - CVSS severity bucketing (Critical/High/Medium/Low/Unscored).

3. **Vendor Intelligence**

   - Top 25 vendors with the most CVEs.

4. **Severity Over Time**

   - Pivoted monthly severity distribution.

### Insights

- Identified seasonal patterns in CVE publication.
- Determined dominance of high-volume vendors.
- Evaluated risk concentration.
- Highlighted unscored and partially scored vulnerabilities.

**Outcome:**
A complete analytical layer providing cyber-risk intelligence over normalized data.

---

## How to Run the Pipeline

### 1. Clone the repository

```
git clone https://github.com/mohith-das/cveMetadata2024_dic_assignment1.git
```

### 2. Import notebooks into Databricks CE

Upload each `.ipynb` file into a workspace folder.

### 3. Start a Databricks cluster

Recommended:

- DBR 14.3 LTS
- Single-node or small cluster (CE default is fine)

### 4. Execute notebooks in this order:

1. `01_ingest_cvelist.ipynb`
2. `02_bronze_to_silver.ipynb`
3. `03_exploratory_analysis.ipynb`

---

## Screenshots

Placed into the following folder/directory `/screenshots`:

### Bronze

- Row count for 2024
- DESCRIBE DETAIL of Bronze table
- Directory listing of Delta files

### Silver

- `core` schema
- `affected_products` schema
- Sample rows for each table

### Gold

- Results of:

  - `SELECT * FROM v_monthly_counts`
  - `SELECT * FROM v_severity_buckets`
  - `SELECT * FROM v_top_vendors`
  - `SELECT * FROM v_month_severity`

---

## Key Features

- End-to-end Delta Lake pipeline
- Nested JSON parsing with schema auto-inference
- Robust CVSS metric extraction
- Exploded vendor/product/versions structure
- Clean UC-registered Silver tables
- Comprehensive SQL-based cyber risk analysis
- Fully reproducible and CE-compatible
