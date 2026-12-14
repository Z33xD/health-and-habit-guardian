# Data Contract — Bronze / Silver / Gold

Catalog: `health_and_habit_guardian` (Unity Catalog, managed Delta) with one
schema per layer: `bronze`, `silver`, `gold`.

This contract describes every table produced by the notebooks under
`databricks/notebooks/{bronze,silver,gold}/`: their schemas, grain, business
keys, write semantics, timezone convention, and how late-arriving data is
handled. Notebook/job flow lives in `docs/pipeline.md`; master data and column
lineage live in the notebooks — the schema fragments below are the
contractual surface.

## Global conventions

### 1. Timezones

- All event timestamps — `timestamp`, `sleep_start`, `sleep_end` — are stored
  in **UTC**. Source CSV timestamps carry a `Z` (UTC) suffix (e.g.
  `2026-07-31T21:36:00.000Z`) and are written to Bronze as-is.
- Every Silver and Gold notebook pins the Spark session to UTC
  (`spark.conf.set("spark.sql.session.timeZone", "UTC")`) so that
  `_processed_at` (`current_timestamp()`), timestamp casts, and
  `date_trunc("week", …)` are consistently emitted in UTC.
- `date` columns are **event calendar dates** as reported by the source, not
  derived from ingestion time.
- Downstream consumers that need local time should convert UTC using a
  per-user `source_timezone` value. The synthetic seed data does not record
  one per user, so none is emitted by any layer today.

### 2. Ingestion vs. event time (late-arriving data)

There are three distinct time columns:

| Column | Meaning | Written by |
|---|---|---|
| `date` / `timestamp` | Event date / event timestamp (UTC) | source CSV → Bronze |
| `_ingested_at` | When the row entered Bronze (UTC) | Bronze |
| `_processed_at` | When the row was transformed into Silver/Gold (UTC) | Silver / Gold |

Records may arrive after their event date (wearables sync late). The write
paths treat this as a first-class case:

- The **business key** (per table, below) is the only identity used for the
  upsert.
- Within a single batch, when multiple rows share a business key, only the
  winning row is written (latest `_ingested_at` in Silver; latest
  `_processed_at` in Gold — see each layer's write semantics).
- Quarantine tables keep **every** invalid row, including duplicates.

### 3. Write semantics by layer

| Layer | Write mode | Re-run behaviour |
|---|---|---|
| Bronze | `mode("append")` | Re-ingesting the same file **appends duplicates**; Bronze is a raw landing zone, dedup happens downstream |
| Silver | idempotent Delta `MERGE` | Safe to re-run; one row per business key; late rows update in place |
| Gold | idempotent Delta `MERGE` (see per-table keys) | Safe to re-run; one row per business key; derived rows update in place |

---

## Bronze layer

Notebooks: `databricks/notebooks/bronze/`.

### Conventions

- **Append-only, no validation.** Each notebook reads a seed CSV from S3
  (`spark.read … .csv` with `header` + `inferSchema`), stamps
  `_ingested_at` (`current_timestamp()`) and `_source_file`
  (`_metadata.file_path`), and appends to the Bronze Delta table. There are
  no quality flags and no dedup — every row of every run is preserved.
- **Raw inferred types.** Sleep hour columns are `double` at Bronze and are
  cast to `float` by the Silver transform. Silver re-casts activity/HR
  columns to `int` to establish the canonical schema.
- **Late-arriving data:** `_ingested_at` is what Silver's dedup orders by,
  so a re-ingest of an old file produces rows that can win the Silver upsert.

### `bronze.activity`

Grain: one row per user per day (seed data). Source:
`s3://health-guardian-zeeshan/raw/public-seed/activity/activity.csv`

| Column | Type | Notes |
|---|---|---|
| `user_id` | string | nullable at Bronze |
| `date` | date | event date |
| `steps` | int | |
| `active_minutes` | int | |
| `calories_burned` | int | |
| `resting_hr` | int | |
| `_ingested_at` | timestamp | UTC; stamped by Bronze |
| `_source_file` | string | source path (`_metadata.file_path`) |

### `bronze.heart_rate`

Grain: many rows per user per day (30-minute readings). Source:
`s3://health-guardian-zeeshan/raw/public-seed/heart_rate/heart_rate.csv`

| Column | Type | Notes |
|---|---|---|
| `user_id` | string | nullable at Bronze |
| `timestamp` | timestamp | UTC |
| `heart_rate_bpm` | int | |
| `activity_state` | string | raw source value, **not** validated (includes e.g. `sedentary`, `active`) |
| `source` | string | device/source identifier (`watch`, `phone`, `chest_strap`, …) |
| `_ingested_at` | timestamp | UTC |
| `_source_file` | string | |

### `bronze.sleep`

Grain: one row per user per night. Source:
`s3://health-guardian-zeeshan/raw/public-seed/sleep/sleep.csv`

| Column | Type | Notes |
|---|---|---|
| `user_id` | string | nullable at Bronze |
| `date` | date | event date |
| `sleep_start` | timestamp | UTC |
| `sleep_end` | timestamp | UTC |
| `sleep_duration_hours` | double | cast to `float` in Silver |
| `deep_sleep_hours` | double | cast to `float` in Silver |
| `light_sleep_hours` | double | cast to `float` in Silver |
| `rem_sleep_hours` | double | cast to `float` in Silver |
| `awake_hours` | double | cast to `float` in Silver |
| `awakenings` | int | |
| `_ingested_at` | timestamp | UTC |
| `_source_file` | string | |

### Bronze notebook entry points

| Notebook | Table | Write |
|---|---|---|
| `01_ingest_activity.ipynb` | `bronze.activity` | append |
| `02_ingest_heart_rate.ipynb` | `bronze.heart_rate` | append |
| `03_ingest_sleep.ipynb` | `bronze.sleep` | append |
| `02_heart_rate_activity.ipynb` | `bronze.heart_rate` | append — **duplicate** of `02_ingest_heart_rate`; double-ingest risk, slated for deletion |
| `03_sleep_activity.ipynb` | `bronze.sleep` | append — **duplicate** of `03_ingest_sleep`; double-ingest risk, slated for deletion |

---

## Silver layer

Notebooks: `databricks/notebooks/silver/`.

### Conventions

#### 1. Quality gating

Each transform computes diagnostic flag columns, folds them into
`_quality_status` (`VALID` / `INVALID`), then:

- **VALID** rows are deduplicated by the business key (latest `_ingested_at`
  wins) and upserted into the Silver table.
- **INVALID** rows are appended (never deduplicated) to the matching
  quarantine table.

#### 2. Late-arriving data

- The business key is the only identity used for the upsert.
- Within a single batch, when multiple rows share a business key, only the
  row with the **latest `_ingested_at`** is written to Silver (`row_number`
  over the key ordered by `_ingested_at` descending).
- Quarantine tables keep every invalid row, including duplicates.

#### 3. Write semantics

Every Silver table is written with an idempotent Delta `MERGE`:

```sql
CREATE TABLE IF NOT EXISTS <catalog>.silver.<table>
USING DELTA
AS SELECT * FROM <updates_view> WHERE 1 = 0;

MERGE INTO <catalog>.silver.<table> AS target
USING (
    SELECT <cols>
    FROM (
        SELECT *,
               ROW_NUMBER() OVER (
                   PARTITION BY <business key cols>
                   ORDER BY _ingested_at DESC NULLS LAST
               ) AS _rn
        FROM <updates_view>
    )
    WHERE _rn = 1
) AS source
ON <business key match>
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```

The `USING` clause deduplicates the source by the business key (latest
`_ingested_at` wins) so the upsert cannot fail with
`DELTA_MULTIPLE_SOURCE_ROW_MATCHING_TARGET_ROW_IN_MERGE`, no matter what the
upstream batch contains.

Consequences:

- Re-running a notebook is safe (idempotent upsert, no duplicates).
- Late-arriving rows for an existing key update the Silver row in place.
- An empty valid batch **does not truncate** the table (this is a behavioural
  change vs. the previous `mode("overwrite")` write).

> Migration note: tables created by the earlier `mode("overwrite")` runs may
> already contain duplicate business keys (they were written without any
> dedup). Since Silver is fully derivable from Bronze, the clean way to migrate
> is to `DELETE` all rows from each Silver table and re-run the transform
> notebooks once; the `MERGE` will repopulate them with one row per key.

### Tables

#### `silver.activity`

Business key (merge/upsert): `(user_id, date)`

| Column | Type | Notes |
|---|---|---|
| `user_id` | string | not null for valid rows |
| `date` | date | event date |
| `steps` | int | |
| `active_minutes` | int | |
| `calories_burned` | int | |
| `resting_hr` | int | |
| `missing_required` | boolean | diagnostic: null `user_id`/`date` |
| `invalid_steps` | boolean | diagnostic |
| `invalid_active_minutes` | boolean | diagnostic |
| `invalid_calories` | boolean | diagnostic |
| `invalid_resting_hr` | boolean | diagnostic |
| `_quality_status` | string | `VALID` / `INVALID` |
| `_processed_at` | timestamp | UTC |
| `_ingested_at` | timestamp | UTC |
| `_source_file` | string | |

#### `silver.heart_rate`

Business key (merge/upsert): `(user_id, timestamp, source)`

| Column | Type | Notes |
|---|---|---|
| `user_id` | string | not null for valid rows |
| `timestamp` | timestamp | UTC |
| `heart_rate_bpm` | int | |
| `activity_state` | string | one of `resting`, `walking`, `running`, `cycling`, `sleeping`, `unknown` |
| `source` | string | device/source identifier |
| `_invalid_activity_state` | boolean | diagnostic; feeds `_quality_status` |
| `_quality_status` | string | `VALID` / `INVALID` |
| `_processed_at` | timestamp | UTC |
| `_ingested_at` | timestamp | UTC |
| `_source_file` | string | |

#### `silver.sleep`

Business key (merge/upsert): `(user_id, date)`

| Column | Type | Notes |
|---|---|---|
| `user_id` | string | not null for valid rows |
| `date` | date | event date |
| `sleep_start`, `sleep_end` | timestamp | UTC; `sleep_end > sleep_start` for valid rows |
| `sleep_duration_hours` | float | |
| `deep_sleep_hours` | float | |
| `light_sleep_hours` | float | |
| `rem_sleep_hours` | float | |
| `awake_hours` | float | |
| `awakenings` | int | |
| `sleep_stage_total` | float | deep + light + rem (diagnostic) |
| `_stage_duration_mismatch` | boolean | diagnostic; feeds `_quality_status` (tolerance ±0.25 h) |
| `time_in_bed_hours` | float | `(sleep_end - sleep_start) / 3600` |
| `sleep_efficiency` | float | nullable; `sleep_duration / time_in_bed` |
| `_invalid_efficiency` | boolean | diagnostic (not folded into `_quality_status`) |
| `missing_required`, `invalid_sleep_time`, `invalid_sleep_duration`, `invalid_deep_sleep`, `invalid_light_sleep`, `invalid_rem_sleep`, `invalid_awake_hours`, `invalid_awakenings` | boolean | diagnostic; feed `_quality_status` |
| `_quality_status` | string | `VALID` / `INVALID` |
| `_processed_at` | timestamp | UTC |
| `_ingested_at` | timestamp | UTC |
| `_source_file` | string | |

#### `silver.quarantine_activity` / `quarantine_heart_rate` / `quarantine_sleep`

Same schema as the corresponding Silver table (all flags computed), but
append-only and containing only rows flagged `INVALID`. Quarantine writes use
`mode("append")` and are **not** deduplicated — every invalid row is preserved.

#### `silver.data_quality`

Append-only history of one row per table per run. Produced by
`00_quality_utils.ipynb` (`write_quality_summary`) invoked at the end of each
transform notebook.

| Column | Type | Notes |
|---|---|---|
| `run_id` | string | Databricks job run id, or random uuid outside a job |
| `table_name` | string | `activity`, `heart_rate`, `sleep` |
| `run_timestamp` | timestamp | UTC |
| `total_rows` | long | rows evaluated (pre-dedup batch) |
| `valid_rows` | long | |
| `invalid_rows` | long | |
| `null_user_ids` | long | |
| `duplicate_rows` | long | rows beyond the first per business key in the batch |
| `min_date` / `max_date` | date | from `date` (or `timestamp` for heart rate) |
| `quality_status` | string | `PASS` if no invalid rows; `WARNING` if some invalid but below threshold; `FAIL` if any null `user_id` or invalid ratio > 5%; `EMPTY` if `total_rows = 0` |

### Data-quality thresholds

- `invalid_threshold = 0.05` (invalid ratio above this fails the run).
- Any null `user_id` fails the run regardless of ratio.

### Silver notebook entry points

| Notebook | Table | Business key |
|---|---|---|
| `01_transform_activity.ipynb` | `silver.activity` | `(user_id, date)` |
| `02_transform_heart_rate.ipynb` | `silver.heart_rate` | `(user_id, timestamp, source)` |
| `03_transform_sleep.ipynb` | `silver.sleep` | `(user_id, date)` |
| `00_quality_utils.ipynb` | shared helper (`%run`'d by the transforms) | — |

---

## Gold layer

Notebooks: `databricks/notebooks/gold/`.

### Conventions

- **Reads Silver `VALID` rows only.** Each build filters
  `_quality_status == "VALID"` before aggregating/joining.
- **Session pinned to UTC**; `week_start` is derived with
  `date_trunc("week", date)` → Monday of the week, UTC.
- **Write semantics:** same idempotent `MERGE` pattern as Silver, but the
  in-source dedup orders by **`_processed_at DESC NULLS LAST`** (Gold rows are
  derived, so `_ingested_at` no longer applies):

```sql
MERGE INTO <catalog>.gold.<table> AS target
USING (
    SELECT <cols>
    FROM (
        SELECT *, ROW_NUMBER() OVER (
            PARTITION BY <business key cols>
            ORDER BY _processed_at DESC NULLS LAST
        ) AS _rn
        FROM <updates_view>
    )
    WHERE _rn = 1
) AS source
ON <business key match>
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```

- **Scores are project-defined heuristics (0–100), not medical metrics.**
- **Job parameters** (`01_build_daily_health` widgets): `target_sleep_hours`
  (default `8.0`, feeds `sleep_debt_hours`) and `step_goal` (default `8000`,
  informational only — the scoring bands are fixed for transparency).

### `gold.daily_health`

Produced by `01_build_daily_health.ipynb`. Business key: `(user_id, date)`.
Grain: one row per user per day. Sources: the three Silver tables, joined
`FULL OUTER` on `(user_id, date)` so a day with only some sources present is
kept.

| Column | Type | Notes |
|---|---|---|
| `user_id` | string | |
| `date` | date | event date |
| `steps` | long | sum over the day (robust to >1 record/user/day) |
| `active_minutes` | long | sum |
| `calories_burned` | long | sum |
| `resting_hr` | double | daily average |
| `sleep_hours` | float | from `silver.sleep.sleep_duration_hours` |
| `deep_sleep_hours` | float | |
| `rem_sleep_hours` | float | |
| `light_sleep_hours` | float | |
| `awake_hours` | float | |
| `awakenings` | int | |
| `sleep_efficiency` | float | |
| `avg_heart_rate` | double | daily average of `heart_rate_bpm` |
| `min_heart_rate` | int | daily minimum |
| `max_heart_rate` | int | daily maximum |
| `activity_missing` | boolean | no valid activity row for the day |
| `sleep_missing` | boolean | no valid sleep row for the day |
| `heart_rate_missing` | boolean | no valid HR row for the day |
| `activity_score` | double | 0–100; step bands: ≥10k→100, ≥7k→80, ≥3k→60, else 30; null if `steps` null |
| `sleep_score` | double | 0–100; `0.7·duration_score + 0.3·efficiency_score`; duration bands 7–9h→100, 6–7h→75, 5–6h→50, else 30; efficiency bands ≥0.85→100, ≥0.80→85, ≥0.75→70, else 50 |
| `heart_rate_score` | double | 0–100; resting-HR bands: 55–68→100, 50–55 / 68–75→75, else 50 |
| `recovery_score` | double | `0.5·sleep + 0.3·activity + 0.2·heart-rate`, renormalised over non-null components; null if all null |
| `sleep_debt_hours` | double | `max(0, target_sleep_hours − sleep_hours)`; null when sleep missing |
| `rolling_7d_sleep_debt` | double | 7-day rolling sum of `sleep_debt_hours` |
| `rolling_7d_steps` | double | 7-day rolling avg of `steps` |
| `rolling_28d_steps` | double | 28-day rolling avg of `steps` |
| `activity_drop_pct` | double | `(rolling_28d − rolling_7d) / rolling_28d`; null when baseline null/0 |
| `steps_7d_avg` | double | 7-day rolling avg of `steps` |
| `sleep_7d_avg` | double | 7-day rolling avg of `sleep_hours` |
| `resting_hr_7d_avg` | double | 7-day rolling avg of `resting_hr` |
| `recovery_7d_avg` | double | 7-day rolling avg of `recovery_score` |
| `_processed_at` | timestamp | UTC |

### `gold.weekly_trends`

Produced by `02_build_weekly_trends.ipynb`. Business key:
`(user_id, week_start)`. Grain: one row per user per calendar week
(`week_start` = Monday, UTC), aggregated from `gold.daily_health`.

| Column | Type | Notes |
|---|---|---|
| `user_id` | string | |
| `week_start` | date | Monday of the week (UTC) |
| `avg_steps` | double | weekly average |
| `avg_active_minutes` | double | |
| `avg_sleep_hours` | double | |
| `avg_sleep_efficiency` | double | |
| `avg_resting_hr` | double | |
| `avg_recovery_score` | double | |
| `sleep_debt` | double | weekly sum of `sleep_debt_hours` |
| `days_observed` | long | count of daily rows in the week |
| `activity_change_pct` | double | week-over-week change in `avg_steps`; null for the first week or zero baseline |
| `recovery_change_pct` | double | week-over-week change in `avg_recovery_score`; null for the first week or zero baseline |
| `_processed_at` | timestamp | UTC |

### `gold.risk_flags`

Produced by `03_build_risk_flags.ipynb`. Business key:
`(user_id, date, risk_type)`. Grain: one row per user per day per risk type —
the `union` of five heuristic rules over `gold.daily_health`; each rule only
fires when its underlying data is present.

| Column | Type | Notes |
|---|---|---|
| `user_id` | string | |
| `date` | date | event date |
| `risk_type` | string | one of the enum values below |
| `severity` | string | `HIGH` / `MEDIUM` |
| `score` | double | rule-specific numeric magnitude (hours, %, bpm delta, or score) |
| `reason` | string | human-readable explanation (includes "project heuristic" wording) |
| `recommended_action` | string | suggested intervention |
| `_processed_at` | timestamp | UTC |

Risk rules:

| `risk_type` | Fires when | Severity |
|---|---|---|
| `SLEEP_DEBT` | `rolling_7d_sleep_debt` ≥ 3.5 h | `HIGH` ≥ 7 h, else `MEDIUM` |
| `LOW_SLEEP` | `sleep_hours` < 6.0 (non-null) | `HIGH` < 5 h, else `MEDIUM` |
| `ACTIVITY_DROP` | `activity_drop_pct` ≥ 0.30 (non-null) | `HIGH` ≥ 0.50, else `MEDIUM` |
| `ELEVATED_RESTING_HR` | `resting_hr − resting_hr_7d_avg` ≥ 5 bpm (both non-null) | always `MEDIUM` |
| `LOW_RECOVERY` | `recovery_score` < 50 (non-null) | `HIGH` < 35, else `MEDIUM` |

### Gold notebook entry points

| Notebook | Table | Business key |
|---|---|---|
| `01_build_daily_health.ipynb` | `gold.daily_health` | `(user_id, date)` |
| `02_build_weekly_trends.ipynb` | `gold.weekly_trends` | `(user_id, week_start)` |
| `03_build_risk_flags.ipynb` | `gold.risk_flags` | `(user_id, date, risk_type)` |

---

## Notebook → table index

| Layer | Notebook | Table(s) | Business key |
|---|---|---|---|
| Bronze | `01_ingest_activity.ipynb` | `bronze.activity` | — (append) |
| Bronze | `02_ingest_heart_rate.ipynb` | `bronze.heart_rate` | — (append) |
| Bronze | `02_heart_rate_activity.ipynb` | `bronze.heart_rate` | — (append; duplicate, slated for deletion) |
| Bronze | `03_ingest_sleep.ipynb` | `bronze.sleep` | — (append) |
| Bronze | `03_sleep_activity.ipynb` | `bronze.sleep` | — (append; duplicate, slated for deletion) |
| Silver | `00_quality_utils.ipynb` | `silver.data_quality` (helper) | — (append) |
| Silver | `01_transform_activity.ipynb` | `silver.activity`, `silver.quarantine_activity` | `(user_id, date)` |
| Silver | `02_transform_heart_rate.ipynb` | `silver.heart_rate`, `silver.quarantine_heart_rate` | `(user_id, timestamp, source)` |
| Silver | `03_transform_sleep.ipynb` | `silver.sleep`, `silver.quarantine_sleep` | `(user_id, date)` |
| Gold | `01_build_daily_health.ipynb` | `gold.daily_health` | `(user_id, date)` |
| Gold | `02_build_weekly_trends.ipynb` | `gold.weekly_trends` | `(user_id, week_start)` |
| Gold | `03_build_risk_flags.ipynb` | `gold.risk_flags` | `(user_id, date, risk_type)` |
