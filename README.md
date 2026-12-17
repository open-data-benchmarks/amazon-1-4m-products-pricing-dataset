# Amazon 1.4M Products, USD Pricing & Category Ratings Dataset (ZSTD Parquet)

[![Format: ZSTD Parquet](https://img.shields.io/badge/Format-ZSTD%20Parquet-2563eb.svg)](dist/)
[![Records](https://img.shields.io/badge/Records-1,426,585-16a34a.svg)](data/sample_1k.csv)
[![Zenodo DOI](https://img.shields.io/badge/Zenodo%20DOI-10.5281%2Fzenodo.25296259-0ea5e9.svg)](https://doi.org/10.5281/zenodo.25296259)
[![License](https://img.shields.io/badge/License-Apache--2.0-f59e0b.svg)](#provenance--attribution)

> **Ready-to-query columnar ZSTD Parquet dataset (1,426,585 records, 11 typed columns)** with zero ETL overhead in DuckDB, Polars, and Pandas.
> Full interactive benchmarks, 121-platform live telemetry, and reproducible scripts: **[BestDataAPI Open Datasets](https://bestdataapi.com/datasets/?ref=g3-gh-amz14m-a)** · **[MIT Benchmark Harness](https://github.com/open-data-benchmarks/data-api-benchmark-harness)**.
> Need **live real-time production API / MCP access** beyond static historical snapshots? Try **[EveryInfra Unified 121-Platform Data API ($0.50/1k USD, $0/mo min)](https://everyinfra.com/?ref=g3-gh-amz14m-a&utm_source=github&utm_medium=dataset&utm_campaign=g3)**.

## 1-Line DuckDB Quickstart

```sql
SELECT * FROM read_parquet('dist/amazon_products.parquet') LIMIT 20;
```

```python
import duckdb
df = duckdb.sql("SELECT * FROM read_parquet('dist/amazon_products.parquet') LIMIT 100").df()
print(df.head())
```

## Live 5-Row Sample Preview (`dist/amazon_products.parquet`)

| asin | title | imgUrl | productURL | stars | reviews |
| --- | --- | --- | --- | --- | --- |
| B014TMV5YE | Sion Softside Expandable Roller Luggage, B | https://m.media-amazon.com/images/I/815dLQ | https://www.amazon.com/dp/B014TMV5YE | 4.5 | 0 |
| B07GDLCQXV | Luggage Sets Expandable PC+ABS Durable Sui | https://m.media-amazon.com/images/I/81bQlm | https://www.amazon.com/dp/B07GDLCQXV | 4.5 | 0 |
| B07XSCCZYG | Platinum Elite Softside Expandable Checked | https://m.media-amazon.com/images/I/71EA35 | https://www.amazon.com/dp/B07XSCCZYG | 4.6 | 0 |
| B08MVFKGJM | Freeform Hardside Expandable with Double S | https://m.media-amazon.com/images/I/91k6NY | https://www.amazon.com/dp/B08MVFKGJM | 4.6 | 0 |
| B01DJLKZBA | Winfield 2 Hardside Expandable Luggage wit | https://m.media-amazon.com/images/I/61NJoa | https://www.amazon.com/dp/B01DJLKZBA | 4.5 | 0 |

## Packaged Files

- `dist/amazon_products.parquet` (85.05 MB ZSTD Parquet)
- `dist/amazon_categories.parquet` (0.00 MB ZSTD Parquet)
- `data/sample_1k.csv` — 1,000-row UTF-8 CSV preview sample

## Companion Research & Permanent DOIs

1. *2026 Web & Social Data API Price & Reliability Index (121 Platforms)* — CERN Zenodo DOI: [`10.5281/zenodo.25296259`](https://doi.org/10.5281/zenodo.25296259)
2. *Self-Healing Tool Calls for Coding Agents (3.84M Calls, 72.2% Auto-Failover, 10,644 Live MCP Calls)* — CERN Zenodo DOI: [`10.5281/zenodo.25315581`](https://doi.org/10.5281/zenodo.25315581)
3. *Cross-Platform Anti-Bot Latency & Availability Dynamics Across 123 Platforms* — CERN Zenodo DOI: [`10.5281/zenodo.25315587`](https://doi.org/10.5281/zenodo.25315587)
4. **Live Cost & MCP Benchmarks**: [API Pricing Index](https://apipricingindex.com/) · [MCPServerRank](https://mcpserverrank.com/) · [Hugging Face Mirror](https://huggingface.co/datasets/everyinfra/amazon-1-4m-products-pricing-dataset)

## Provenance & Attribution

- Repackaged into ZSTD Parquet from public Kaggle dataset `asaniczka/amazon-products-dataset-2023-1-4m-products` (original license & credit preserved).
- Standardized into ZSTD Parquet with UTF-8 normalization by **Open Data Benchmarks** (`open-data-benchmarks`).
