# 🚀 End-to-End ETL & Data Quality Pipeline

An end-to-end **ETL and Data Quality Pipeline** built using **Pentaho PDI, SQL, and MySQL**.

This project demonstrates how raw transactional data can be extracted from multiple relational tables, cleaned, transformed, validated, deduplicated, enriched with business metrics, and loaded into MySQL while maintaining data quality, rejection tracking, and auditability.

---

## 📌 Project Overview

The pipeline integrates data from multiple relational tables:

- Orders
- Customers
- Order Details
- Products

SQL JOIN operations are used to extract and combine the data.

The processed data then passes through multiple ETL and data quality stages using **Pentaho Data Integration (Spoon)**.

The final records are divided into two streams:

- ✅ **Valid Records → BACKUP**
- ❌ **Rejected Records → BACKUP_REJECTED**

The project processed **692 records**, with **652 valid records** and **40 rejected records**, achieving a **94.2% quality yield**.

---

## 🎯 Project Objectives

- Extract data from multiple relational tables using SQL
- Integrate data using SQL JOIN operations
- Clean and standardize raw data
- Handle NULL values
- Convert fields into appropriate data types
- Apply business validation rules
- Remove duplicate transactions
- Calculate derived business metrics
- Separate valid and invalid records
- Track rejected records and rejection reasons
- Load processed data into MySQL
- Maintain data lineage and auditability

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| **Pentaho PDI / Spoon** | ETL & Data Transformation |
| **SQL** | Data Extraction & Table Joins |
| **MySQL** | Database & Data Storage |
| **JDBC** | Database Connectivity |
| **Data Quality Rules** | Validation & Rejection Handling |

---

# 🔄 ETL Workflow

```text
Source Tables
      ↓
SQL Data Extraction
      ↓
Data Integration using JOINs
      ↓
Data Type Conversion
      ↓
Data Cleaning & Standardization
      ↓
NULL Value Handling
      ↓
Business Rule Validation
      ↓
Deduplication
      ↓
Business Metric Calculation
      ↓
Record Routing
      ↓
 ┌───────────────┐
 │               │
 ▼               ▼
VALID          INVALID
 │               │
 ▼               ▼
BACKUP      BACKUP_REJECTED
 │               │
 └───────┬───────┘
         ▼
    MySQL Database