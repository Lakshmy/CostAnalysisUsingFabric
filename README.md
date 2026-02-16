# CostAnalysisUsingFabric

Azure cost analysis pipeline built on **Microsoft Fabric Lakehouse** using PySpark Structured Streaming.

## Overview

This project ingests Azure cost export CSV files into a Delta table (`azure_costs`) for analysis, with built-in audit logging and file archival.

## Notebooks

| Notebook | Purpose |
|----------|---------|
| `azure_cost_analysis.ipynb` | Main ETL pipeline — loads CSVs, writes to Delta table, audits run history, archives processed files |
| `move_csv_to_subfolder.ipynb` | One-time utility — moves CSV files from `Files/` root to `Files/Source/` subfolder |

## Pipeline Steps

1. **Configuration** — Set source folder, date formats, table name
2. **Schema Loading** — Infer from CSV (first run) or read from existing Delta table (subsequent runs)
3. **Streaming Ingestion** — Structured Streaming with `availableNow` trigger for incremental, idempotent processing
4. **Verification** — Row count validation across CSV, stream, and Delta stages
5. **Audit Logging** — Appends run metadata to `cost_ingestion_audit` Delta table
6. **Archival** — Moves processed CSVs to date-stamped archive folders

## Prerequisites

- Microsoft Fabric workspace with a Lakehouse
- Azure cost export CSV files uploaded to the Lakehouse `Files/Source/` folder
- PySpark runtime (provided by Fabric)

## Getting Started

1. Upload your Azure cost export CSVs to `Files/Source/` in your Lakehouse
2. Open `azure_cost_analysis.ipynb` and run all cells
3. Query the `azure_costs` Delta table for analysis
