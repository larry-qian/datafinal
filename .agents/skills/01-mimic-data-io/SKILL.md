---
name: mimic-data-io
description: Safe, memory-efficient SQL/DuckDB and Python extraction for local MIMIC-IV clinical tabular data.
---

# MIMIC-IV Data I/O & Compliance

## Hard Guardrails
1. **Zero External Network Calls:** Never send MIMIC-IV data, schemas, or row samples to external APIs. Work strictly with local files and local databases.
2. **No Full-Table Pandas Loads:** NEVER call `pd.read_csv()` on `labevents`, `chartevents`, `prescriptions`, or `emar`. Always filter and aggregate in **DuckDB** or **PostgreSQL** first, then pull only the aggregated cohort table into pandas.
3. **Memory Cap (32GB RAM host):** Set DuckDB `memory_limit='16GB'` and `threads=4` so the OS and local LLM runtime stay responsive.
4. **No Raw Identifier Leaks:** Do not print raw `subject_id` or `hadm_id` lists into final reports or committed notebook outputs.

## Workflow
1. **Inspect Schema First:** Query `DESCRIBE` or `LIMIT 5` before writing joins. Verify exact column names and timestamp formats (`charttime`, `storetime`, `admittime`, `intime`).
2. **Use Official Concepts When Available:** Prefer standard MIMIC-IV itemid mappings (e.g., `d_labitems`, `d_items`) and derived concept definitions rather than guessing `itemid` codes.
3. **Cache Intermediate Parquets:** Save the extracted 12-hour feature table and 48-hour outcome table to `data/processed/*.parquet` so downstream modeling does not re-scan raw `.csv.gz` files.