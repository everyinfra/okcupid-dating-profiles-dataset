# OkCupid User Profiles & Demographics Text Dataset (60K+ Profiles)

> Nearly 60,000 anonymized dating platform profiles with demographics, interests, and free-text essays — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-59,906-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`59,906` total rows, `51.8 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/okcupid-dating-profiles-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `okcupid_profiles.parquet` | 59,906 | 51.79 MB | [Download Parquet](https://github.com/everyinfra/okcupid-dating-profiles-dataset/releases/ |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `okcupid_profiles.parquet` | 59,906 | 51.79 MB | age, status, sex, orientation, body_type |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/okcupid-dating-profiles-dataset/releases/download/v2026.12/okcupid_profiles.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("okcupid_profiles.parquet")
```

## Schema Preview (`okcupid_profiles.parquet`)

| Column | Parquet Type |
| --- | --- |
| `age` | `VARCHAR` |
| `status` | `VARCHAR` |
| `sex` | `VARCHAR` |
| `orientation` | `VARCHAR` |
| `body_type` | `VARCHAR` |
| `diet` | `VARCHAR` |
| `drinks` | `VARCHAR` |
| `drugs` | `VARCHAR` |
| `education` | `VARCHAR` |
| `ethnicity` | `VARCHAR` |
| `height` | `VARCHAR` |
| `income` | `VARCHAR` |
| `job` | `VARCHAR` |
| `last_online` | `VARCHAR` |
| `location` | `VARCHAR` |
| `offspring` | `VARCHAR` |
| `pets` | `VARCHAR` |
| `religion` | `VARCHAR` |

## Weekly Rolling Snapshots & Live API Extension

We refresh this repository on a recurring schedule via GitHub Actions. If your pipeline needs real-time or custom-filtered records beyond the static release, run `scripts/fetch_latest.py` with an [EveryInfra API key](https://everyinfra.com/?ref=g3-gh-okcupd-c&utm_source=github&utm_medium=dataset&utm_campaign=okcupid-dating-profiles-dataset) (Analyze social community demographics and live user discussions across 156 platforms (1,595 APIs).).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset andrewmvd/okcupid-profiles and original public platform records) and enriched with reproducible refresh tooling._
