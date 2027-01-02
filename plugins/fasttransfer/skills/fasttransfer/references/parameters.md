# FastTransfer – CLI parameter reference (1.5)

Generate **long flags only**, spelled exactly as below.

## Source

| Flag | Value |
|---|---|
| `--sourceconnectiontype` | `mssql`, `msoledbsql`, `pgsql`, `pgcopy`, `mysql`, `oraodp`, `hana`, `teradata`, `nzsql`, `nzbulk`, `nzoledb`, `clickhouse`, `duckdb`, `duckdbstream`, `odbc`, `oledb`; 1.0+: `adbc_mssql`, `adbc_pgsql`, `adbc_oracle`, `adbc_netezza`, `adbc_db2`, `adbc_teradata`, `adbc_informix` (1.3+) (only with an `adbc_*` target, or `duckdb` 1.4+); 1.1+: `backup_mssql`, `backup_rman` (only with an `adbc_*` target, or `duckdb` 1.4+) |
| `--sourceserver` | server (see [connections.md](connections.md)); `backup_*`: directory of the backup files |
| `--sourcedatabase` | database; `backup_*`: backup file names or patterns, `;` separated |
| `--sourcetrusted` | switch: integrated auth |
| `--sourceuser` / `--sourcepassword` | credentials; the password can be a secret reference `'{secret:<store>:<path>}'` (1.2+, secrets.md); `backup_mssql`: certificate key file of an encrypted backup, and its password |
| `--sourceconnectstring` | full connection string; 1.2+: the whole value of any key can be a secret reference (a reference in `--sourcepassword` is then refused) |
| `--sourcedsn` | ODBC DSN |
| `--sourceprovider` | OLE DB provider |

## What to transfer

| Flag | Value |
|---|---|
| `--sourceschema` | schema (required by `DBPartition`, and by `Physical` on PostgreSQL, Oracle and SQL Server) |
| `--sourcetable` | table (required by `DBPartition`, and by `Physical` on PostgreSQL, Oracle and SQL Server) |
| `--query` | SQL query; used instead of the source table when given. With `Physical` it filters the source table. A backup source takes one table only (connections.md, "Backup sources"): `SELECT *` or a column list `FROM [schema.]table`, then `CHANGES(...)` (1.3+) or, with `backup_mssql` (1.1.6+), `ASOF(ts:...)` / `ASOF(lsn:...)` (connections.md) |
| `--fileinput` | path to a file containing the SQL query (must exist) |

A table or a query is mandatory. `--query` and `--fileinput` are mutually exclusive, and neither is
allowed with `--parallelmethod DBPartition`.

`UNION`, `INTERSECT`, `EXCEPT` / `MINUS` (1.5+): with `--parallelmethod None` only, every load mode included; a
parallel method refuses them before the target is touched. Before 1.5 they stop with *"Specified cast is not
valid"*. A `WITH ... SELECT` and a final `ORDER BY` load with `None`; with a parallel method a `WITH` works or not,
depending on the method and the engine: prefer a view. On Oracle, write a derived table without an alias:
`FROM (SELECT ...)`. `OPTION (...)`, `WITH UR` and `ORDER SIBLINGS BY` are not read.

## Target

| Flag | Value |
|---|---|
| `--targetconnectiontype` | `msbulk`, `pgcopy`, `pgsql`, `orabulk`, `oradirect`, `mysqlbulk`, `clickhousebulk`, `hanabulk`, `teradata`, `nzbulk`, `duckdb`; 1.0+: `adbc_mssql`, `adbc_pgsql`, `adbc_oracle`, `adbc_netezza`, `adbc_db2`, `adbc_teradata`, `adbc_informix` (1.3+) (only with an `adbc_*` source) |
| `--targetserver` | server, DuckDB file path, or `quack:host[:port]` (1.4+) |
| `--targetdatabase` | database |
| `--targettrusted` | switch: integrated auth |
| `--targetuser` / `--targetpassword` | credentials; the password can be a secret reference `'{secret:<store>:<path>}'` (1.2+, secrets.md) |
| `--targetconnectstring` | full connection string; 1.2+: the whole value of any key can be a secret reference (a reference in `--targetpassword` is then refused) |
| `--targetschema` | **mandatory**; exact stored case with an `adbc_*` target |
| `--targettable` | **mandatory**; the table must already exist, unless `--loadmode Create` (1.1+); exact stored case with an `adbc_*` target |

## Load behaviour

| Flag | Default | Values |
|---|---|---|
| `--loadmode` | `Append` | `Append`, `Truncate` (empties the target table first), `Create` (1.1+: creates the target table from the source when it does not exist, then loads it; when the table exists, truncates it and loads it). `Merge` (1.5+: updates the rows whose key is in the target, inserts the others, see below). `Replace` is an alias of `Create` since 1.1 and behaved like `Append` before: don't generate it |
| `--keycolumns` (1.5+) | primary key of the target | With `--loadmode Merge`, the target columns that identify a row, separated by commas: `"order_id"`, `"order_id, line_number"`. A name holding a comma goes in double quotes. Ignored, with a warning, with another load mode |
| `--inferdatatype` (1.1+) | `fast` | With `--loadmode Create`, how the column types of the created table are derived: `fast` (source metadata, no row read), `allvarchar` (every column as text), `best` (profiling scan of the source data: Oracle sources and files read through DuckDB; as `fast` for the others). Ignored, with a warning, with another load mode |
| `--mapmethod` | `Position` | `Position` (first column to first column, whatever the names), `Name` (case-insensitive name match; the columns of one side only are left out, with a warning from 1.5, and the target ones stay NULL or at their default). From 1.5 the same on every target. **1.4 and older**: `Name` from `pgcopy` to `pgcopy` and with a `pgsql` target loads columns in another order into the wrong ones, without an error; `Position` maps by name on `pgsql`, `oradirect` and `teradata` |
| `--batchsize` | `1048576` (`hanabulk`: `2000` since 1.4) | rows per bulk batch. Before 1.4 always set it for `hanabulk`: with the default the load seems to hang. No effect with an `adbc_*` target (the drivers size their own batches) |
| `--useworktables` | off | switch: load through intermediate work tables. Rare cases, e.g. a clustered columnstore index on the target. **1.0+ only** with `msbulk` / `pgcopy` (older versions load nothing and exit 0, see troubleshooting.md). Refused with an `adbc_*` target. Not used with `--loadmode Merge` |

Batch size guidance from the docs:

| Target | Suggested `--batchsize` |
|---|---|
| `msbulk` | 10,000 – 100,000 |
| `pgcopy` | 10,000 – 50,000 |
| `orabulk` | 100,000 – 500,000 |
| `oradirect` | 1,000 – 10,000 |
| `clickhousebulk` | 10,000 – 1,000,000 |
| `hanabulk` | 2,000 – 5,000 |

## Creating the target table (`--loadmode Create`, 1.1+)

`--loadmode Create` loads a table, a query or files (CSV, Parquet, JSON) into a target table that does
not exist yet.

| Target table | What happens |
|---|---|
| Does not exist | `CREATE TABLE` from the source, then load |
| Exists, with the name exactly as typed | Truncated, then loaded. Its structure is kept: nothing is inferred, nothing is altered |
| Exists only in another case (`--targettable Orders`, stored `orders`) | Error, nothing is created |

- The created table has the column names and the column order of the source. Every column is nullable,
  and the table has no key, index or constraint. The target schema must exist.
- If the load fails after the table was created, the table stays, empty or partly loaded. The next run
  finds it, truncates it and loads it.
- **Same engine on both sides** (Oracle to Oracle, SQL Server to SQL Server…): the source types are
  copied unchanged, whatever `--inferdatatype` says (`allvarchar` excepted).

### `--inferdatatype`

| Mode | Column types | When to use it |
|---|---|---|
| `fast` (default) | The declared types of the source: from the catalog for a table, from the engine for a query. No row is read | Sources with precise metadata: SQL Server, PostgreSQL, MySQL, Db2, Teradata |
| `best` | The strictest type that holds every value, found by one scan of the source. Oracle sources and files read through DuckDB; the same types as `fast` for the other sources | Oracle sources, and CSV, Parquet and JSON files |
| `allvarchar` | Text columns only: Unicode text for the text columns, plain text for the others. The values are converted on the source, in one format whatever the machine: `.` as the decimal point, ISO 8601 dates and timestamps, `true` / `false`, upper case hexadecimal for binary values. A binary column with no declared length (`BLOB`, `varbinary(max)`) stays binary | Raw landing zones, where typing happens later |

Oracle declares little about its numbers and dates, so `fast` plays safe:

| Oracle source | Created by `fast` as |
|---|---|
| `NUMBER` with no precision | A float (`FLOAT(53)`, `DOUBLE PRECISION`…) |
| `NUMBER(p,0)` | `SMALLINT`, `INT` or `BIGINT` by precision, `DECIMAL(p,0)` above 18 digits |
| `NUMBER(p,s)` | `DECIMAL(p,s)` |
| `DATE` | `DATETIME2(0)` / `TIMESTAMP(0)`: an Oracle `DATE` holds a time |

`best` looks at the data:

| Source column | Created by `best` as |
|---|---|
| Oracle `NUMBER` with no precision, `NUMBER(*,0)`, `NUMBER(p,0)` above 18 digits, `FLOAT` | `SMALLINT`, `INT`, `BIGINT` or `DECIMAL(p,s)`, from the real range and number of decimals; a float above 18 decimals |
| Oracle `DATE` | `DATE` when no row has a time part |
| Oracle `CLOB`, a file `VARCHAR` | A bounded text column of the length of the longest value |
| File integers, `DECIMAL`, `DOUBLE` | The smallest integer or decimal type |
| File `TIMESTAMP` | `DATE`, or a timestamp with the fractional digits really used |

- **The types are guarded.** Every narrowed column is read through a check: a row that does not fit the
  inferred type (written after the scan, or missed by a sample) fails the load instead of being rounded
  or truncated. The table created by that run is then dropped, so the next run infers the types again.
- The types fit the data read at creation time: a later `--loadmode Append` with larger values fails on
  the target.

### Text lengths, types with no equivalent

- A text column with no declared length (`CLOB`, `text`, `varchar(max)`, a Parquet string) gets
  **256 characters** in `fast` and `allvarchar`. A value longer than its column fails the load, it is
  never truncated: raise `FASTTRANSFER_INFER_DEFAULT_STRING_MAXSIZE`.
- XML, JSON and arrays are created with the unbounded text type of the target (`NVARCHAR(MAX)`, `TEXT`,
  `CLOB`…).
- A column whose type has no equivalent on the target (range, network address, interval, enum…) is
  created as text, with a warning.
- **Informix target** (1.3+): text is created as `VARCHAR` up to 255 bytes and `LVARCHAR` above,
  unbounded text as `TEXT`, binary as `BYTE`. An Informix `INTERVAL` to another engine becomes text.
  With `allvarchar`, the `FLOAT` / `SMALLFLOAT` columns of an Informix source stay floating point.

| Environment variable | Default | Effect |
|---|---|---|
| `FASTTRANSFER_INFER_DEFAULT_STRING_MAXSIZE` | `256` | Length of a text column with no declared length, in `fast` and `allvarchar`: from 1 to the largest bounded text length of the target, or `max` for the unbounded type |
| `FASTTRANSFER_INFER_STRING_MARGIN` | `0` | Margin added to a length measured by `best`: a number of characters (`50`) or a factor from `2x` to `10x` |
| `FASTTRANSFER_INFER_SAMPLE_PERCENT` | `100` | `best` reads a sample instead of every row: a block sample of an Oracle table (a query is read in full), `USING SAMPLE` on files |

An invalid value stops the run, naming the variable. Without `--loadmode Create`, a variable that is set
is ignored with a warning.

### Limits

- `allvarchar` needs a source whose engine is known: it is not available with a generic `odbc` or
  `oledb` source.
- With a `--query` and `--parallelmethod Physical`, `allvarchar` and `best` need a query that is a
  single `SELECT` listing its columns, or `SELECT *` on one table. Otherwise give `--sourceschema` and
  `--sourcetable` without a query.
- **MySQL target**: the server must be in strict mode. The text columns of a row hold at most 65,535
  bytes (4 bytes per character in utf8mb4): a table above that limit is not created. Create it yourself,
  with `TEXT` columns where needed, and load it with `--loadmode Truncate`.
- **SQL Server target**: NaN and infinity are refused in `REAL` and `FLOAT` columns.
- **Db2 source with a `--query`, before 1.4**: the precise types need a **user temporary table space**, which a Db2
  database does not have by default. Without one (warning "The precise source types could not be read")
  a `DATE` becomes a `TIMESTAMP` and text lengths are lost, and a load to a Db2 target then fails. Use
  `--sourceschema` + `--sourcetable`, or ask the DBA for `CREATE USER TEMPORARY TABLESPACE`.
- **Informix target in a database that is not ANSI-mode**: Informix cuts a text longer than its column,
  without an error.
- **MySQL source**: a `TIME` is a duration; a value outside 00:00:00 to 23:59:59 fails on a target `TIME`
  column.
- Tested on SQL Server, PostgreSQL, Oracle, MySQL, Db2, Teradata (as a source), DuckDB files and, in 1.4,
  SAP HANA and Teradata as a target. Not tested in 1.1.0: ClickHouse, Netezza, and the backup sources. Before
  1.4, a SAP HANA source adds a `$rowid$` column to the created table: create the table by hand. More limits: troubleshooting.md, "Known limitations in 1.1".

## Merging into the target table (`--loadmode Merge`, 1.5+)

The source rows are loaded into a staging table, with the parallel method asked for. Then the keys are checked, and
one transaction updates the rows whose key is in the target and inserts the others. An error leaves the target as
it was. Every source type and every target type (Netezza not tested).

| Topic | Behaviour |
|---|---|
| Target table | Must exist: load it once with `--loadmode Create`, then add its primary key |
| Key | `--keycolumns`, else the primary key of the target. Neither: the run stops. A unique index on the key makes the merge faster and guarantees it; without one, a warning |
| Duplicate or NULL keys in the source rows | Exit code 2 with the number of keys, before the target is touched: remove them in the query (`ROW_NUMBER()`, last version of each key) |
| Target rows absent from the source | **Kept**. Deleted only with a backup source and `CHANGES(..., MODE:net)`, for the rows whose `__action` is `D` (connections.md) |
| Target column with no source column | Keeps its value in the rows updated; default or NULL in the rows inserted |
| Identity column outside the key | Written in the new rows, never updated. Oracle, Db2, SAP HANA `GENERATED ALWAYS`: refused when the source has the column; leave it out, or make it `GENERATED BY DEFAULT` |
| Log | `Merge : 1200 rows inserted, 300 rows updated in 850 ms`. Oracle, Db2, Informix and SAP HANA give the total only |

- **ClickHouse** (no transaction): a `ReplacingMergeTree` ordered by the key only gets an `INSERT`, read it with
  `FINAL`; another `MergeTree` needs `--keycolumns` and gets a `DELETE` then an `INSERT`, and is refused with replicas.
- **MySQL** tables without transactions (MyISAM), **Informix** databases without logging: an error in the merge step
  can leave part of the rows. A warning says so.
- **When to use it**: the fewer rows changed, the more it saves. On 15 M rows, `Merge` of 1% took 3.3 s against 24.7 s
  for a `Truncate` reload on SQL Server (5.3 s against 14.3 s on PostgreSQL). When a large part of the table changed, a
  reload can be as fast, but it empties the table during the load.
- **Staging table**: temporary with `--parallelmethod None`, permanent in the schema of the target with a parallel
  method (right to create tables needed), dropped at the end. `FASTTRANSFER_MERGE_TEMP_TABLE_TYPE`, `_SCHEMA` and
  `_DATASPACE` change it (environment.md).

## Parallelism

| Flag | Default | Values |
|---|---|---|
| `--parallelmethod` | `None` | `None`, `Physical` (1.0+), `Ntile`, `RangeId`, `DataDriven`, `Random`, `DBPartition` (0.18+), `Timepartition` (0.18+). `Ctid`, `Rowid`, `Physloc`, `NZDataSlice` are deprecated in 1.0: use `Physical` (`--method` is an accepted alias). A backup source (1.1+) only takes `None` or `Physical` |
| `--distributekeycolumn` | – | column or SQL expression in the source dialect; `Timepartition`: `"(col,year)"`, `"(col,year,month)"`, `"(col,year,month,day)"` or `"(col,year,week)"` |
| `--degree` | `-4` | `N>0` threads, `0` = all cores, `-N` = cores / N |
| `--datadrivenquery` | – | query returning the values to split on (`DataDriven`) |

Details: [parallelism.md](parallelism.md).

## Advanced

| Flag | Purpose |
|---|---|
| `--runid "<id>"` | Run identifier for logs; a GUID is generated if omitted |
| `--loglevel` | `verbose`, `debug`, `information` (default), `warning`, `error` |
| `--settingsfile "<path>"` | Settings file (default `FastTransfer_Settings.json`): logging (environment.md) and, 1.2+, the `Secrets` section (secrets.md) |
| `--license "<path\|url\|content>"` | License (default `FastTransfer.lic` in the working directory, then next to the binary). `--licence` is an alias |
| `--nobanner` | Hide the startup banner |
| `--version` | Print the version (works without a license) |
| `-?` / `--help` | Print the usage (works without a license) |

There is no YAML config file and no `--traceparent` in FastTransfer 1.1 (those are FastBCP features).
