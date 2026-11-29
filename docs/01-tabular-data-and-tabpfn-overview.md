# 01. Tabular Data & Prior Labs (TabPFN Overview)

## Tabular Data Fundamentals

Tabular data is structured information organized into a two-dimensional grid of rows and columns, similar to a spreadsheet or relational database table:

- **Rows:** Each horizontal record represents a single entity, observation, or event.
- **Columns:** Each vertical field defines one attribute and typically enforces a single data type (text, numbers, dates, booleans).
- **Cells:** Each intersection stores one specific value.
- **Common Formats & Tools:** Delimited text (CSV, TSV), spreadsheets (Excel, Google Sheets), relational databases (PostgreSQL, MySQL, SQL Server, SQLite), and analytics/ML stacks (Python `pandas`, R data frames, Apache Parquet).
- **Common Uses:** Fixed schemas enable fast filtering, sorting, joining, and aggregation for business reporting, transactional logs, survey results, and classical machine learning (gradient-boosted decision trees).

---

## Prior Labs Background

- Founded in 2024 in Freiburg im Breisgau, Germany by Prof. Frank Hutter, Noah Hollmann, and Sauraj Gambhir to build foundation models for structured, tabular data.
- Raised a €9 million pre-seed round led by Balderton Capital in February 2025.
- Acquired by **SAP in July 2026**, with a pledge of over €1 billion over four years to expand it as a frontier lab for enterprise structured-data AI.

---

## Core Technology: TabPFN

**TabPFN (Tabular Prior-Data Fitted Network)** is a pre-trained transformer family designed to replace traditional tabular ML pipelines (XGBoost, LightGBM, hyperparameter sweeps):

- **Single-pass predictions:** Pre-trained on millions of synthetic datasets, TabPFN performs in-context learning and outputs predictions in a single forward pass without training a bespoke model from scratch or manual tuning.
- **Minimal preprocessing:** Accepts raw tables directly—handling missing values, outliers, high-cardinality IDs, mixed data types, and free-text columns without manual scaling or one-hot encoding.
- **Broad task coverage:** Classification, regression, zero-shot time-series forecasting (`TabPFN-TS`), anomaly detection, interpretability, and synthetic data generation.

---

## TabPFN Model Lineup

| Model | Release | Scale & Key Capabilities | Licensing |
| :--- | :--- | :--- | :--- |
| **TabPFN v2** | 2025 (*Nature*) | Up to 10K rows and 500 features; breakthrough benchmark performance on small tables | Open weights (modified Apache license) |
| **TabPFN-2.5** | Nov 2025 | Up to 50K rows and 2K features; model distillation for lower latency | Non-commercial weights; commercial license via API/enterprise |
| **TabPFN-3.5** | Sept 2026 | Current default release; scales up to 1M rows, adds KV-cache fast inference, native text features, and Thinking mode | Apache 2.0 code; non-commercial weights (research/benchmarking only) |
| **TabPFN-4** | Nov 2026 (Preview) | New sub-quadratic architecture scaling to 10M rows; multimodal support for tables with text and images | Waitlist / upcoming release |

---

## Running & Access Options

- **Local execution:** The `tabpfn` Python package runs locally via PyTorch with GPU acceleration across NVIDIA (CUDA), AMD (ROCm), and Apple Silicon, with automatic weight downloads and offline checkpoint caching.
- **Hosted & enterprise:** Free hosted inference client (TabPFN Client), commercial API, and on-premises or private-cloud production deployments.

---

[← Back to README](../README.md) | [Next: Frontier LLMs + SQL vs. TabPFN →](02-frontier-llms-sql-vs-tabpfn.md)
