# 🏗️ SQL Data Warehouse Project

A modern **SQL Server Data Warehouse** built using the **Medallion Architecture** (Bronze → Silver → Gold) to consolidate sales data from ERP and CRM systems and enable powerful analytical reporting.

---

## 🏗️ Data Architecture

This project follows the **Medallion Architecture**:

| Layer     | Purpose                                      | Object Type | Load Strategy          |
|-----------|----------------------------------------------|-------------|------------------------|
| **Bronze**    | Raw data as-is from source systems           | Tables      | Full Load (Truncate + Insert) |
| **Silver**    | Cleansed, standardized & enriched data       | Tables      | Full Load (Truncate + Insert) |
| **Gold**      | Business-ready data (Star Schema)            | Views       | -                      |

### Layer Details

- **Bronze Layer**  
  Stores raw, unprocessed data exactly as received from the source systems.  
  Used for **traceability** and **debugging**. No transformations applied.

- **Silver Layer**  
  Intermediate layer where data is cleaned, standardized, normalized, and enriched.  
  Includes data quality fixes, derived columns, and basic business rules.

- **Gold Layer**  
  Final business-ready layer modeled as a **Star Schema** (Facts + Dimensions).  
  Optimized for reporting and analytics.

---

## 📖 Project Overview

In this project, you will:

- Design a modern data warehouse using **Medallion Architecture**
- Build complete **ETL pipelines** (Extract → Transform → Load)
- Model data into a **Star Schema** (Facts & Dimensions)
- Perform **SQL-based analytics** to answer real business questions

---

## 🛠️ Tech Stack & Tools

| Tool              | Purpose                          |
|-------------------|----------------------------------|
| **SQL Server**    | Data Warehouse engine            |
| **SSMS**          | Database development & querying  |
| **Git + GitHub**  | Version control                  |
| **draw.io**       | Architecture & data model diagrams |
| **CSV Files**     | Source data (ERP + CRM)          |

---

## 🚀 Project Requirements

### 1. Building the Data Warehouse (Data Engineering)

**Objective**  
Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision-making.

**Specifications**

- **Data Sources**: Import data from two source systems (**ERP** and **CRM**) provided as CSV files
- **Data Quality**: Cleanse and resolve data quality issues before analysis
- **Integration**: Combine both sources into a single, user-friendly data model designed for analytical queries
- **Scope**: Focus on the **latest dataset only** (historization is **not** required)
- **Documentation**: Provide clear documentation of the data model for both business stakeholders and analytics teams

---

### 2. BI: Analytics & Reporting (Data Analysis)

**Objective**  
Develop SQL-based analytics to deliver detailed insights into:

- Customer Behavior
- Product Performance
- Sales Trends

These insights empower stakeholders with key business metrics for strategic decision-making.

---

## 🔑 Naming Conventions

This project strictly follows **snake_case** naming conventions:

| Layer / Object          | Naming Rule                              | Example                  |
|-------------------------|------------------------------------------|--------------------------|
| Bronze & Silver tables  | `<source_system>_<entity>`               | `crm_cust_info`          |
| Gold Dimensions         | `dim_<entity>`                           | `dim_customers`          |
| Gold Facts              | `fact_<entity>`                          | `fact_sales`             |
| Surrogate Keys          | `<entity>_key`                           | `customer_key`           |
| Technical Columns       | `dwh_<description>`                      | `dwh_load_date`          |
| Stored Procedures       | `load_<layer>`                           | `load_silver`            |

---

## 📊 Data Modeling Approach

- **Dimensional Modeling** (Star Schema)
- Fact table at the center
- Dimension tables as lookup tables
- No historization required (SCD Type 1 / overwrite approach)

---

## 📁 Suggested Project Structure

```text
sql-data-warehouse-project/
├── 00_setup/               # Environment setup & installation guides
├── 01_raw_data/            # Source CSV files (ERP + CRM)
├── 02_docs/                # Documentation, ERD, architecture diagrams
├── 03_scripts/
│   ├── bronze/             # Bronze layer scripts
│   ├── silver/             # Silver layer scripts
│   └── gold/               # Gold layer scripts (dimensions + facts)
├── 04_analytics/           # Business questions & analytical queries
└── README.md
