# FastBCP – Parallel export

FastBCP splits the source into chunks and runs one query per chunk in parallel. Each query has a
`WHERE` clause that reads one part of the data.

## Parameters

| Long | Short | Default | Notes |
|---|---|---|---|
| `--parallelmethod` | `-m` | `None` | See methods below |
| `--distributekeycolumn` | `-c` | – | Column or SQL expression (e.g. `"YEAR(o_orderdate)"`). Required by `Random`, `DataDriven`, `RangeId`, `Ntile`, `Timepartition` |
| `--paralleldegree` | `-p` | `-2` | `N>0`: exactly N threads (capped at the core count); `0`: all cores; `-N`: cores / N |
| `--datadrivenquery` | `-Q` | – | `DataDriven` only: query returning the list of split values |
| `--merge` | `-M` | `false` | `true` merges the chunk files into one. CSV, TSV, BSON and binary only; refused for Parquet, JSON and XLSX since 1.8.1, and for gzip; not available for cloud targets |

Set `--sourceschema` and `--sourcetable` with any parallel method; the docs mark them as mandatory.
A `--query` can be added to filter rows, except with `DBPartition`.

FastBCP rewrites the query to add each chunk's filter. Since 1.8.1 the literals you wrote reach the database exactly as
written (`N'O''Brien'`, `0x4F00`, a backslash in a string). Up to 1.7.5 some were altered, with `None` too
(`N'O''Brien'` → `N'O'Brien'`, `N'A\B'` → `N'AB'`, `0x4F00` → `X'4F00'`, MySQL `'A\\B'` → `'A\B'`): the export failed
or **returned other rows**. Check older exports whose query holds such a literal.

## Methods

| Method | Key column | Sources | How it splits |
|---|---|---|---|
| `None` | – | any | No parallelism |
| `Random` | integer column or expression, with at least as many distinct values as the degree | any | Modulo-style split on the key (`ABS(key % n)`, `ABS(MOD(key, n))` on HANA and Informix). Kept for compatibility and benchmarks; often the slowest, don't recommend it |
| `DataDriven` | column or expression | any | One chunk per distinct value, or per value returned by `--datadrivenquery`. Values beyond the degree are queued |
| `RangeId` | integer | any | Ranges between MIN and MAX of the key |
| `Ntile` | sortable; not necessarily unique | any (MySQL since 1.9) | Evenly sized buckets (NTILE) on the key |
| `Timepartition` | `"(datecol, year)"`, `"(datecol, year, month)"`, `"(datecol, year, month, day)"`, `"(datecol, year, week)"` | any | One chunk per time period, biggest periods first (1.4+); writes `year=/month=/day=` style output. Rows with a `NULL` date go to a `<col>=NULL` directory (1.4+) |
| `Physical` (1.4+) | – | see below | Physical row location of the source engine; strategy picked from the connection type. The only parallel method for `backup_mssql` (1.5+) |
| `DBPartition` (1.3+) | – | `mssql`, `adbc_mssql`, `pgsql`, `pgcopy`, `adbc_pgsql`, `oraodp`, `adbc_oracle`, `mysql`, `teradata`, `adbc_teradata`, `adbc_db2` (1.7+, Db2 for LUW) | One extraction per native partition/subpartition (Teradata: PPI; Db2: one range predicate per visible data partition), largest first. Reads a table: `--query` and `--fileinput` are refused. Falls back to `None` with a warning when the table is not partitioned, has one partition, or the source is unsupported |
| `Ctid`, `Physloc`, `Rowid`, `NZDataSlice` | – | – | **Deprecated in 1.4** (warning in the log, removed in 2.0). Use `Physical` |

`adbc_netezza` supports `None`, `Physical` (NZDataSlice), `Ntile`, `Random`, `RangeId` and `DataDriven`.
`adbc_teradata` supports the same methods as `teradata`: `Random`, `Ntile`, `DataDriven`, `RangeId`,
`Timepartition`, `DBPartition`.
`adbc_db2` (1.7+) supports `None`, `Random`, `DataDriven`, `RangeId`, `Ntile`, `Timepartition` and `DBPartition`, not
`Physical`. `DBPartition` there gives each thread one data partition of a Db2 for LUW range-partitioned table, and
Db2 reads only that partition (no scan of the whole table per thread, no key column). Partitions not yet visible to
queries (attached and not yet validated, being detached) are skipped. A table that is not range partitioned, and
Db2 for i, fall back to `None` with a warning. The layout follows `FASTBCP_DBPARTITION_TARGET_MODE`, as for the
other sources.
`adbc_informix` (1.9+) supports `None`, `Random`, `DataDriven`, `RangeId`, `Ntile` and `Timepartition`; `Physical` is
refused and `DBPartition` falls back to `None` with a warning. The same SQL is written for an `odbc` source whose driver
reports an Informix server (1.9+; up to 1.8.x, `Random` and `Ntile` fail there). A `SELECT FIRST n` / `LIMIT n` in the
`--query` applies to each chunk.

### Random and RangeId keys (1.9)

- The key must be an **integer** column or expression. Since 1.9, a key with a fractional part logs a warning: both
  methods split on whole numbers, so rows between two integers can fall in no chunk. Use `Ntile` on such a key.
- Since 1.9, rows with a **NULL key go to the first chunk** (`OR key IS NULL`), and `Random` keeps rows with a
  **negative key** (`ABS(…)`). **Up to 1.8.x both were silently left out of the export**: if the key column is
  nullable, or `Random` ran on negative keys, count the rows of older exports.
- `Random` works on SAP HANA since 1.9 (`MOD()`; HANA has no `%`).

### Physical (1.4+)

| Connection types | Resolved strategy |
|---|---|
| `pgsql`, `pgcopy`, `adbc_pgsql` | `Ctid` (CTID ranges) |
| `oraodp`, `adbc_oracle` | `Rowid` (ROWID ranges) |
| `mssql`, `msoledbsql`, `adbc_mssql` | `Physloc` (`%%physloc%%`) |
| `nzsql`, `nzcopy`, `nzoledb`, `adbc_netezza` | `NZDataSlice` (one chunk per data slice, shared work queue) |
| `backup_mssql` (1.5+) | `Pages` (contiguous ranges of data pages, or of rowgroups and delta stores for a clustered columnstore table) |
| `backup_rman` (1.6.0+) | `Pages` (contiguous ranges of the table's blocks) |

- Needs `--sourceschema` and `--sourcetable`; a `--query` may add a simple `WHERE` filter.
  `--distributekeycolumn` is not used.
- Any other connection type stops with an error: `mysql`, `clickhouse`, `hana`, `teradata`,
  `adbc_teradata`, `adbc_db2`, `adbc_informix`, and `odbc`/`oledb` (FastBCP can't tell the engine behind them: use a
  native type).
- Oracle (`Rowid`): since 1.9, subpartitioned tables, index-organized tables, clustered tables and empty tables without
  extent are read. Up to 1.8.x `Physical` found 0 chunks on them and failed: use `Ntile` or `RangeId` there.
- The log shows the resolved strategy, e.g. `Distribute Method : Physical (Ctid)`.
- `backup_mssql` and `backup_rman` accept only `None` and `Physical`: there is no SQL engine behind a backup file to
  compute ranges, partitions or keys. Any other method stops with
  `<method> method is not available with connection type backup_mssql ==> use --parallelmethod None or Physical`.
  Each `Pages` thread reads its own slice of the shared, already indexed backup; the log shows
  `Completed Pages Load sub-process <i> : …`.
- SQL Server: on a rowstore table, chunks are made from the two low bytes of the page id; on a
  clustered columnstore table FastBCP detects it and splits on the row id. Before 1.4, `Physloc` only
  parallelised with an **odd** degree (with 2, 4, 8… one chunk got every row).
- The deprecated names still work in 1.4 and log
  `Parallel method Ctid is deprecated and will be removed in 2.0 ==> use --parallelmethod Physical`.
  Since 1.4, `Physloc` and `Rowid` also require `--sourceschema` and `--sourcetable`.

### How to choose

From the arpe.io guide "Choosing the right FastBCP parallel method" (1.4). Size the table in
**cells** = rows × columns, read from catalog statistics (refresh stale statistics first). Treat
tables with wide values (`NVARCHAR(MAX)`, `XML`, `VARBINARY`, LOBs) as one size class larger.

1. **Connection type first**: for Parquet, prefer an `adbc_*` type where one exists (`adbc_mssql`,
   `adbc_pgsql`, `adbc_oracle`, `adbc_netezza`, `adbc_teradata`, `adbc_db2` 1.7+, `adbc_informix` 1.9+).
2. **Hive layout required?** Then the layout decides: `DBPartition` with
   `FASTBCP_DBPARTITION_TARGET_MODE=HIVE` mirrors the native partitions; `Timepartition` writes
   `year=…/month=…` folders.
3. **By size:**

| Cells | Method |
|---|---|
| < 100K | `None` |
| 100K – 20M | `None` is often fastest; parallelise only for wide cells or a network bottleneck |
| 20M – 500M | `RangeId` if a selective integer leads the clustered index; else `Ntile` (gaps, date or string key), `DBPartition` (even partitions) or `Physical` (simplest, no key) |
| ≥ 500M | As above, plus `Timepartition` when there is a date column; on engines without `Physical`, `DataDriven` on a business column |

`DataDriven` also fits business-driven, partial or incremental extracts (`--datadrivenquery`).
`Random` is not part of the decision.

### Pitfalls

- `Physical` is rarely the fastest on SQL Server, and it writes one file per thread (no merge for Parquet, below).
- `RangeId` on a multi-column clustered index whose leading column has few values (e.g.
  `(region_id, customer_id)` keyed on `customer_id`): every chunk scans the whole index. Big gaps in
  the key values give unbalanced chunks; use `Ntile` instead.
- `Ntile` needs an index (or columnstore) on the key to stay cheap. Before 1.4 it could drop rows with
  sub-millisecond timestamp keys (`datetime2(4..7)`, PostgreSQL `timestamp`, Oracle `TIMESTAMP(4..9)`).
- `Timepartition` periods can be very uneven, and the date column needs an index or partitioning to
  avoid repeated scans. Before 1.4 it skipped `NULL` dates and duplicated rows with week granularity.
- `DataDriven` is unbalanced when a few values hold most rows; many values mean many queries.
- `DataDriven` with many small values: use `--paralleldegree 1`. Measured with 1.8.1 and an ADBC SQL Server source:
  about 50 ms per value with 2, 4 or 8 workers, 14 to 25 ms with one. More workers help with few, large values.
- Before 1.4, a source `WHERE` containing `OR` could export extra rows with any parallel method (the
  added predicate was not parenthesized). Add parentheses yourself on older versions.
- **A `--query` with `CONNECT BY` / `START WITH` (Oracle), `QUALIFY` (Teradata) or a `WINDOW` clause: use `None`.** Every
  parallel method rewrites the query to add its filter, and drops these clauses, up to 1.9 at least (issue #496): `CONNECT BY` and `QUALIFY` then export **other rows with no error**, and `WINDOW` fails.
- Oracle: a `--query` with a table alias works with the parallel methods since 1.9 (`AS` is no longer written before
  the alias, which Oracle refuses).

### DataDriven output layout

One folder per value, `<column>=<value>/`, with the output file in it (without merge):
`TagName=Pump%2F03%3ASpeed/measures.parquet`.

- Since 1.8.1 the folder name is **percent-encoded as Spark and Hive do**, the same on every OS: `/ \ : * ? " < > |`,
  `=`, `%`, `#`, control characters, and a trailing dot or space become `%XX` (`Pump/03:Speed` →
  `TagName=Pump%2F03%3ASpeed`, `50%` → `TagName=50%25`). Spark, Hive, DuckDB and Athena decode it when they read the
  partition column; a script that builds the paths itself must encode the same way.
- Since 1.8.1 two values that would share a folder **stop the run before anything is exported**:
  `DataDriven : 1 folder name collision(s), each value would overwrite the other: …`. Distinguish them in
  `--datadrivenquery`. Values differing only by case are refused on a local target on Windows and macOS; elsewhere
  each has its folder (with a warning for a local target).
- **Up to 1.7.5**, characters the OS forbids were replaced by `_` (on Linux, only `/`): different values (`A/B` and
  `A_B`; on Windows also `A:B`, or `abc` and `ABC`) could write the same folder, one overwriting the others without an
  error. Export again if the values hold such characters; after the upgrade, folder names holding them change.
- Since 1.8.1 the values are escaped for each database (`O'Brien`, a backslash on MySQL and ClickHouse). Up to 1.7.5, a
  value holding a `'` was not.
- A value listed twice by `--datadrivenquery` is exported once, with a warning (1.8.1+).
- Rows whose key is `NULL` are not exported: the filter of a chunk is `column = value` (on an integer key, the query of
  that chunk is invalid). Leave the nulls out of the values (`--datadrivenquery "… WHERE col IS NOT NULL"`), and export
  those rows apart (`--query "… WHERE col IS NULL"`, method `None`).

### DBPartition output layout (`FASTBCP_DBPARTITION_TARGET_MODE`)

- `CHUNK` (default): `orders_chunk_001.parquet`, `orders_chunk_002.parquet`, …
- `HIVE`: one directory per partition:
  - PostgreSQL, Oracle, MySQL: `partition=<p>/[subpartition=<sp>/]orders.parquet`
  - SQL Server: `bounds=<lower>_<upper>/orders.parquet`
  - Teradata: `L1=<n>/[L2=<n>/]orders.parquet`
- `--merge true` works in both modes, for the formats it supports (below). HIVE output can be read as a partitioned
  dataset by Spark, DuckDB, Trino or Athena.

```bash
export FASTBCP_DBPARTITION_TARGET_MODE=HIVE
./FastBCP --connectiontype oraodp --server "dbserver:1521/ORCLPDB" \
  --user "$FASTBCP_USER" --password "$FASTBCP_PASSWORD" \
  --sourceschema "SALES" --sourcetable "ORDERS" \
  --directory "/data/export/orders" --fileoutput "orders.parquet" \
  --parallelmethod DBPartition --paralleldegree 8 --merge false
```

```powershell
$env:FASTBCP_DBPARTITION_TARGET_MODE = "HIVE"
```

## Distribute key expressions

You can use an expression as the key, in the source's SQL dialect:

```
--parallelmethod DataDriven --distributekeycolumn "YEAR(o_orderdate)"
--parallelmethod DataDriven --distributekeycolumn "o_orderdate" --datadrivenquery "SELECT o_orderdate FROM dim_date WHERE ref_date > getdate() - 30"
```

In PowerShell, escape `$` inside double quotes, e.g. SQL Server partition function:
`` --distributekeycolumn "`$partition.PF_DATE(o_orderdate)" ``.

## Merge

- Default `false` since 0.32 (it was `true` before). The Parallel Parameters page states both
  defaults, so always set `--merge` explicitly when it matters.
- `--merge true`: chunk files are merged into the single `--fileoutput` file. CSV, TSV, BSON and binary, not
  gzip-compressed, local or UNC targets only.
- `--merge false`: keeps one file per chunk, `orders_chunk_000.parquet`, `orders_chunk_001.parquet`, … Required for
  Parquet, JSON, XLSX, gzip and cloud targets (there `--merge true` is ignored with a warning).
- **Since 1.8.1, `--merge true` with `.parquet`, `.json` or `.xlsx` is refused**, whatever the method, with exit code 1:
  `--merge true is not supported for .parquet output (…) ==> use --merge false or leave --merge out`. Remove it from
  the command (or from the YAML file), and read the chunks as one dataset: the folder, or `orders_*.parquet`. For one
  single file, use `--parallelmethod None`.

## Degree tips

- Start with the default `-2` (half the cores). Don't use more parallel queries than the source
  database can serve.
- `--paralleldegree -1` uses all cores. A positive value is capped at the core count.
- With `DataDriven`, if there are more distinct values than the degree, chunks are queued (throttled).
