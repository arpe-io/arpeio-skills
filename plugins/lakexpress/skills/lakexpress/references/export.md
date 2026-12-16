# LakeXpress – Export: parallelism, per-table settings, output layout

All data is read by FastBCP and written as Parquet. `--compression_type`: `Zstd` (default), `Snappy`,
`Gzip`, `Lz4Raw` (Parquet `LZ4_RAW`, 0.6.16+), `Lz4` (older, deprecated framing that DuckDB refuses:
not for MotherDuck or DuckLake), `None`.

## Extraction path: ADBC or native

FastBCP reads SQL Server, PostgreSQL and Teradata (0.6.3+), Db2 and Netezza through the arpe.io ADBC
drivers it embeds, by default, and Oracle with `"use_adbc": true`; `"use_adbc": false` on the source
selects its native driver (credentials.md; Db2 has none). MySQL, MariaDB and SAP HANA are always
native. The Parquet files of the first four differ:

| Source column | Native | ADBC |
|---|---|---|
| PostgreSQL `time`, `timestamp`; SQL Server `datetime2`; Oracle `TIMESTAMP` | milliseconds | microseconds |
| PostgreSQL `timestamptz` | timestamp without time zone | UTC timestamp |
| SQL Server `datetimeoffset`, Oracle `TIMESTAMP WITH TIME ZONE` | text such as `1/1/1970 12:00:00 AM +00:00` | UTC timestamp |
| PostgreSQL `jsonb` | binary | text |
| Oracle `NUMBER` without precision | `decimal(38,18)`, truncated beyond 18 decimal places | text (`decimal(38,18)` with `--unbounded_number_type decimal_strict`) |
| Oracle `NUMBER(p)`, `p` ≤ 9 | 32-bit integer | 64-bit integer |
| Oracle `DATE`, `TIMESTAMP` before 1582-10-15 | same label (a different day) | same day on the Gregorian calendar (`0001-01-01` becomes `0000-12-30`) |

Oracle stays native by default because the publish targets declare a `NUMBER` without precision as
`decimal(38,18)` while ADBC writes it as text; for Snowflake, ADBC is the recommended path
(publishing.md). Since FastBCP 1.6.8 (bundled since 0.6.5), MySQL and MariaDB
`BIGINT UNSIGNED` and `BIT` columns are unsigned 64-bit integers in Parquet instead of text.

Db2 (ADBC only): `BOOLEAN` → 16-bit integer 0/1, `DECFLOAT` → double (digits beyond double precision
lost), `TIMESTAMP(p)` kept to microseconds, `CHAR` / `GRAPHIC` padded with spaces, `FOR BIT DATA` →
binary. Netezza: `BYTEINT` → `smallint`; `TIME WITH TIME ZONE`, `INTERVAL`, JSON types → text;
`NUMERIC` without precision → `decimal(18,0)`; `BINARY(n)` cannot be read through ADBC.

## Parallelism

| Level | Flag | Default |
|---|---|---|
| Tables at the same time | `--n_jobs` | 1 |
| FastBCP processes inside one table | `--fastbcp_p` (-1023 to 1023) | 1 |
| Minimum rows for a parallel table | `--large_table_threshold` | 100000 |

`--n_jobs 4 --fastbcp_p 2` = 4 tables at once, each split in 2. `--fastbcp_p 0` = every core of the
machine, `-N` = the cores divided by N (0.6.16+; before, any value below 2 meant one stream); with
`--n_jobs` > 1 a warning says the exports together can ask for more streams than there are cores. A value
outside -1023..1023 is refused (exit 2). Tables under the threshold always use one stream, and so do
large tables of a source without a physical method (MySQL, MariaDB, SAP HANA, Teradata, Db2) unless
`--fastbcp_table_config` gives them a key-based method.

Suggested `--fastbcp_p` (docs): < 100K rows 1; 100K–10M 2–4; 10M–100M 4–8; > 100M 8–16. Mind the load on
the source: total processes ≈ `n_jobs × fastbcp_p`.

## Methods

| Method | Source | Key column |
|---|---|---|
| `None` | all | – (sequential) |
| `Physical` | PostgreSQL (ctid), Oracle (rowid), SQL Server (physloc), Netezza (data slices) | – |
| `Random` | any | integer / bigint column |
| `DataDriven` | any | column or expression with few distinct values (`YEAR(l_shipdate)`, `TO_CHAR(l_shipdate, 'YYYY')`) |
| `RangeId` | any | numeric or date column (min/max ranges) |
| `Ntile` | any | numeric column (even chunks) |
| `Timepartition` | any | `(date_col,year)`, `(date_col,year,month)`, `(date_col,year,month,day)`, `(date_col,year,week)` |
| `DBPartition` | Db2 (range-partitioned table) | – ; not with a query, so replaced by `None` for incremental tables |

- Automatic choice: `None` below `--large_table_threshold` or with `--fastbcp_p 1`; otherwise `Physical`
  for PostgreSQL, Oracle, SQL Server and Netezza, `None` for the other sources.
- LakeXpress sends `Physical` (0.6.16+). `Ctid`, `Rowid`, `Physloc` are still accepted in
  `--fastbcp_table_config` and sent as `Physical`; on a source without a physical method they become
  `None` with a warning.
- Oracle `Physical` needs `SELECT_CATALOG_ROLE` (FastBCP reads `DBA_EXTENTS`, `DBA_SEGMENTS` and
  `DBA_OBJECTS` to build the `ROWID` ranges; `SELECT` on these three views is enough), also for
  incremental tables (0.6.9+).
- Netezza `Physical`: one stream and one file per data slice (`<table>_chunk_NNN.parquet`);
  `--fastbcp_p` only limits how many slices are read at once.
- Incremental tables keep the physical method (0.6.9+: LakeXpress passes `--sourceschema` /
  `--sourcetable` with `--query`); each thread reads its part of the whole table, so some files of an
  increment can be empty.

`Timepartition` writes Hive-style folders: `year=2008/month=01/<table>.parquet`; rows whose date is
NULL go to a `<col>=NULL/` folder. `DataDriven` also writes one folder per value
(`<table>/region=EU/<table>.parquet`). Both fail in 0.6.11 to 0.6.14 (fixed in 0.6.15). Since 0.7.1
(FastBCP 1.8.1) a `DataDriven` value with a character such as `/` or `:` gets a percent-encoded folder
name, and values that would share a folder are refused instead of overwriting each other: a reader that
relies on the old folder name must be updated.

## Parquet row groups

`--parquet_row_group_size 1000000` (0.7.0+) sets the rows per row group, for every table and every run
of the sync. Larger groups compress better and need more memory during the export; smaller ones let
engines skip more data. Without the option, a `FASTBCP_RGSIZE` set in the environment applies, else the
FastBCP default; with both, the option wins. The run log says which is used (`Parquet row groups: …`).

## Per-table override: `--fastbcp_table_config`

```text
--fastbcp_table_config "[schema.]table:method:key_column:degree;[schema.]table:method:key_column:degree"
```

- The flag can be repeated or entries joined with `;`.
- **The degree is required** (integer): an entry without a valid degree is silently ignored.
- Method and key can be empty to keep the automatic method with the given degree: `orders:::4` (0.6.2+;
  before, such a table was exported sequentially); no key for `Physical`: `orders:Physical::4`.
- The degree accepts `0` and negative values like `--fastbcp_p`; `schema.table:None::1` forces one stream.
- Without a schema, the entry applies to that table in every schema (warning logged).

```bash
--fastbcp_table_config "dbo.lineitem:DataDriven:YEAR(l_shipdate):8;dbo.orders:Physical::4"
--fastbcp_table_config "lineitem:DataDriven:TO_CHAR(l_shipdate, 'YYYY'):8;orders:Physical::4"
--fastbcp_table_config "SALES.ORDERS:RangeId:ORDER_ID:8"      # Db2: names in upper case
--fastbcp_table_config "CARRIER_CLAIMS:Timepartition:(CLM_FROM_DT,year,month):4" \
--fastbcp_table_config "PRESCRIPTION_DRUG_EVENTS:Timepartition:(SRVC_DT,year,month):4"
```

Persistent alternative, which takes priority over the CLI: rows in the `partition_columns` table of the
LakeXpress DB.

```sql
INSERT INTO partition_columns (
    source_db_type, source_database, source_schema, source_table,
    fastbcp_method, fastbcp_parallel_degree, fastbcp_distribution_key
) VALUES ('postgres', 'analytics', 'public', 'events', 'Physical', 4, NULL);
```

Priority: `partition_columns` > `--fastbcp_table_config` > automatic.

## Table selection

- `--source_schema_name`: comma list of schemas, `LIKE` patterns (`"tpch_1%"`); omitted = all schemas.
- `--include` / `--exclude`: comma lists of table `LIKE` patterns (`%` any characters, `_` one); they can
  be combined (`--include "report_%" --exclude "%_test"`).
- `--min_rows` / `--max_rows`: by row count.
- Tables and views are exported (Db2: base tables only; Netezza: user tables only). Db2 and Netezza
  names are matched as the catalog stores them (upper case unless created quoted). A selection that matches nothing ends with exit 44 (exit 0 and the
  warning `No tables found to export` before 0.6.2).

## Output layout

```text
<base>/[<sub_path>/]<schema>/<table>/<table>.parquet                    one stream
<base>/[<sub_path>/]<schema>/<table>/<table>_chunk_NNN.parquet          split export
<base>/[<sub_path>/]<schema>/<table>/baseline_to_<d_new>/…              incremental table, first run
<base>/[<sub_path>/]<schema>/<table>/incremental_from_<d_old>_to_<d_new>/…   incremental table, later runs
```

- Each run of an incremental table writes to its own folder inside the table folder (0.6.10+; before,
  the run folder sat above `<schema>/`, and files already exported are not moved). A bound with a
  fraction of a second adds it after `_`: `incremental_from_20260602T123000_5_to_20260701T080000_75`.
- After a table's export, LakeXpress deletes from its folder (the run folder for an incremental table)
  the `<table>.parquet` / `<table>_chunk_NNN.parquet` files an earlier export left (0.6.11+), so the
  storage credentials need list and delete rights (credentials.md). Other files and sub-folders are kept.

`<base>` is `--output_dir` (local, saved as an absolute path since 0.4.9) or the storage entry's
`directory`. `--sub_path staging/daily/2025-01-15` adds folders (date partitioning, environments,
projects). `--sub_path "daily/$(date +%Y%m%d)"` is evaluated once, by the shell running `config create`:
the value is then fixed in the configuration.

## CDM metadata

`--generate_metadata` writes Common Data Model files (`manifest.json`, `<table>.cdm.json`) next to the
Parquet files; `--manifest_name` names the manifest (default: schema or database name). The files of a schema are
written to `<sub_path>/<schema>/`; an incremental `append` table is listed as
`<schema>/<table>/*/*.parquet` (every run). An exported table that the metadata cannot describe fails
the run with exit 48 (0.6.14+; exit 0 before), after which `sync` still publishes. `--resume` does not
generate CDM metadata.

## Monitoring a run (LakeXpress DB)

```sql
SELECT source_schema, source_table, job_status, started_at, completed_at, num_rows_exported
FROM export_jobs
WHERE run_id = '<RUN_ID>'
ORDER BY started_at DESC;
```
