---
name: fastbcp
description: Build, fix, explain or run FastBCP command lines. FastBCP (by arpe.io) is a high-performance bulk export tool that reads from SQL Server, PostgreSQL, Oracle, MySQL, SAP HANA, Teradata, Netezza, IBM Db2, IBM Informix, ClickHouse, ODBC/OLE DB sources (including arpe.io ADBC drivers) or straight from SQL Server backups (full, differential and log backups, .bak and .trn files, encrypted or TDE ones included; the table as at the end of the log, at a point in time, or only its changes) and Oracle RMAN backup sets (full and incremental) without restoring them, and writes CSV, TSV, Parquet, JSON, BSON, Excel or gzip files to local disk, UNC shares or cloud storage (S3, Azure Blob, ADLS Gen2, GCS, OneLake). Use when the user mentions FastBCP, or wants to bulk export / extract / unload a database table or query to files or to object storage, choose a parallel export method, or troubleshoot a FastBCP run.
---

# FastBCP

FastBCP exports a database table or query to files, in parallel. One run = one source (table or
query) → one output file, or one file per parallel chunk / partition.

Goal: produce **one correct, copy-pasteable command** for the user's OS and shell, built only from
documented parameters. Never invent hosts, credentials, table or column names, or paths: ask.

Facts below reflect FastBCP **1.9.0** (out as release candidates 1.9.0-rc1 and rc2 at the time of writing). Detailed references (load only what you need):

| Need | File |
|---|---|
| Connection types, server formats, auth, connection strings, platform support | [references/connections.md](references/connections.md) |
| Every CLI flag, defaults, tokens, YAML `--config` | [references/parameters.md](references/parameters.md) |
| Passwords as `{secret:...}` references (1.8.1+): Windows Credential Manager, KeePass, systemd, Docker / Kubernetes secrets, env vars | [references/secrets.md](references/secrets.md) |
| Parallel methods, distribute key, degree, merge | [references/parallelism.md](references/parallelism.md) |
| Formats, CSV/Parquet options, cloud targets and credentials | [references/outputs.md](references/outputs.md) |
| Install, license, Docker, env vars, logging | [references/environment.md](references/environment.md) |
| Complete commands taken from the docs | [references/examples.md](references/examples.md) |
| Pitfalls, doc inconsistencies, version changes | [references/troubleshooting.md](references/troubleshooting.md) |

If something is not covered there, read the official docs instead of guessing:
https://fastbcp-docs.arpe.io/latest/llms-full.txt (whole documentation in one file).

## Check the installed version

When you can run commands, run `./FastBCP --version` (Windows: `.\FastBCP.exe --version`) before
building a command; otherwise ask for the version when it matters (a rejected flag, an unexpected error).

- **1.9** → use this skill as is. On **1.9.0-rc1**, an Informix `INTERVAL` read in the same query as a `CLOB`, `BLOB`,
  `JSON` or `BSON` column can come out cut without an error: recommend rc2 or later (connections.md, "IBM Informix").
- **1.8** (1.8.1, or a 1.8.2 release candidate) → recommend **1.9.0**. `adbc_informix` (IBM Informix to Parquet, no
  client) and Informix through `odbc` (`Patch2=15`, Informix SQL, `SELECT FIRST n`) need 1.9. **Up to 1.8.x, without an
  error**: `Random` / `RangeId` leave out the rows with a NULL key (and `Random` those with a negative key); SAP HANA
  `SMALLDECIMAL` and `DECIMAL` without precision lose their decimals; Informix `DECIMAL` through IBM's ODBC driver is
  multiplied by 10^scale on a decimal-comma Windows. Also fixed in 1.9: `Ntile` on MySQL, Oracle table aliases with a
  parallel method, Oracle `Physical` on subpartitioned / index-organized / clustered / empty tables, compressed TDE log
  backups, and a crafted YAML `--config` crashing the process (troubleshooting.md, version notes).
- **1.7** → recommend **1.9.0** (the points of 1.8 above apply too). Secret references (before, `{secret:…}` is sent as the password itself), `ASOF(…)` on a
  SQL Server backup, the TLS profiles and GeoParquet 2.0 need **1.8.1**. Up to 1.7.5, some literals of a `--query`
  were altered, and two `DataDriven` values could share a folder and overwrite each other
  (parallelism.md); an unknown key of a YAML `--config` is silently ignored; `--merge true` still merges Parquet.
  SQL Server log backups (`.trn` in the `backup_mssql` `--database`, applied),
  `FASTBCP_APPLY_SOURCEDB_LOGS`, and paths and `**` in that `--database` need **1.7.5**
  (before, name `.bak` files of the `--server` directory only); `adbc.arpemsbackup.restore_log` needs 1.7.4; the
  changes of a table (`adbc.arpemsbackup.read_mode`) 1.7.3. Up to 1.7.3, a `backup_mssql` clustered columnstore can
  read wrong `char` / `varchar` values, and deleted rows can come back on a database with accelerated database
  recovery; up to 1.7.1, `backup_rman` can miss tables of a 19c pluggable database (troubleshooting.md, version
  notes). On 1.7.0: `adbc_db2` refuses a database with a single-byte code page (ISO-8859-15, 850, windows-1252),
  `adbc_oracle` fails with ORA-12650 against a server that allows only AES-128 / AES-192 or SHA-384 / SHA-512, and
  `backup_mssql` indexes a compressed backup in two passes.
- **1.6** → no `adbc_db2` (Db2 goes through `odbc` and IBM's driver); write values in their documented case; a
  wrong value in a YAML `--config` is silently ignored. Recommend **1.7.0** for an Oracle `--query` holding `#` or
  `\` (silently altered), IBM's Db2 ODBC driver on a Windows with a decimal comma (`DECIMAL` × 10^scale), or a
  `backup_mssql` failure on a PAGE-compressed table or typed `xml` (troubleshooting.md). RMAN incremental backups,
  paths and `**` in the `backup_rman` `--database`, and `FASTBCP_BACKUP_RESTORE_*` with `backup_rman` need
  **1.6.8**; before, a level 1 is refused and only the full or level 0 backup is read, from `--server` only.
  Differential backups and `FASTBCP_BACKUP_RESTORE_*` with `backup_mssql` need **1.6.7**; before, a file is read
  at its last full backup and differentials are ignored, without an error: restore them and use `mssql` /
  `adbc_mssql`. Encrypted and TDE backups and `FASTBCP_INDEX_DIR` need **1.6.6**; before, such a backup is
  refused: restore it and use `mssql` / `adbc_mssql`. Before 1.6.5, `backup_mssql` writes some column types
  differently from `adbc_mssql` (see the version notes in troubleshooting.md).
- **1.5** → With `backup_mssql`, recommend **1.5.1**: 1.5.0 fails on some
  backups (`catalog page (x:y) not in the backup`) and on some columnstore tables
  (`data id … outside the dictionaries`). `backup_rman` (Oracle RMAN backups) needs **1.6.0**; before,
  restore the backup and use `oraodp` / `adbc_oracle`.
- **1.4** → `backup_mssql` doesn't exist yet (restore the backup and use `mssql` / `adbc_mssql`).
  `FastBCP.lic` is only looked up next to the executable, not in the current directory.
- **1.3** → `Physical` and `adbc_teradata` don't exist yet: use the engine method name instead
  (`Ctid`, `Rowid`, `Physloc`, `NZDataSlice`, see parallelism.md) and `teradata`. Avoid `Physloc`
  with an even `--paralleldegree` before 1.4 (one chunk did all the work); use an odd degree.
- **`Unknown argument found: version`** → a very old build: run `./FastBCP '-?'` to see what it accepts,
  and suggest upgrading.
- **Older** → options added since may be missing (see the version notes in troubleshooting.md):
  check the flag there, or suggest upgrading.
- **Newer** → this skill may miss new options or changed defaults: confirm anything you rely on in
  the official docs above, and say that you did.

## Workflow

1. **Source** – engine → `--connectiontype`; server, database, auth (`--trusted`, `--user`/`--password`,
   or `--sourceconnectstring`). See connections.md. IBM Db2 to Parquet (1.7+): `adbc_db2`,
   `--server "host[:port]"` (port 50000 by default), `--database` required, `--user` / `--password`.
   IBM Informix to Parquet (1.9+): `adbc_informix`, `--server "host[:port]"` of the server's **DRDA** listener (port
   9089 by default, not the SQLI one), `--database` required, `--user` / `--password`; other formats: `odbc` with IBM's
   Db2 ODBC / CLI driver.
   A SQL Server `.bak` file (1.5+): `backup_mssql`, `--server` = backup directory, `--database` = backup file, pattern or `;` list, no credentials; a full backup
   and its differential (1.6.7+): name both, or a pattern matching them; its log backups (1.7.5+): add the `.trn`
   files, `"sales_full.bak;sales_log_*.trn"`, for the table at the end of the last one, or at a point in time with
   `ASOF(ts:…)` at the end of the `--query` (1.8.1+); paths and `**` (1.7.5+) as
   for `backup_rman`; for an encrypted or TDE backup
   (1.6.6+), `--sourceuser` = file of the certificate's private key, `--sourcepassword` = its password, if any.
   Oracle RMAN backup pieces
   (1.6.0+): `backup_rman`, `--server` = directory of the pieces, `--database` = their names or patterns
   (`;` separated), no credentials; a level 0 and its incremental backups (1.6.8+): name the whole chain, with
   paths and `**` for subdirectories (`"l0/*;l1/**"`, Windows `"l0\*;l1\**"`, or `"**"`).
2. **What to export** – `--sourceschema` + `--sourcetable`, or `--query` / `--fileinput`.
   Both can be combined (needed for `{sourceschema}`/`{sourcetable}` tokens or a filtered parallel export).
3. **Target** – `--directory` (local path, UNC, or cloud URI) + `--fileoutput`.
   **The file extension sets the format**: `.parquet .csv .tsv .json .bson .xlsx .binary .csv.gz .tsv.gz .json.gz`.
4. **Format options** – only those relevant to the format (CSV: always set `--delimiter` and
   `--decimalseparator`, their defaults are `|` and `,`; quotes, date format…; Parquet:
   compression). See outputs.md.
5. **Parallelism** – only for large tables. Pick the method with the table below.
6. **Ops** – `--runid`, `--loglevel`, `--nobanner` for scripts, and the license: a license file is
   required for every run, **including the free trial**. Leave `--license` out only when the file is
   `FastBCP.lic` in the current directory or next to the executable; otherwise add
   `--license "<path|url>"` (or the content from a variable). When you leave it out, say so in the
   summary ("assumes `FastBCP.lic` next to the binary"). `adbc_*` and `backup_mssql` also need the ADBC
   driver block in that file (1.5+; exit code 99 otherwise).
7. **Output** – one fenced code block for the right shell, then a one-line summary and any assumption made.

## Choosing a parallel method

Size the table in **cells** (rows × columns, from catalog statistics); count wide columns
(`NVARCHAR(MAX)`, `XML`, `VARBINARY`, LOBs) as one size class larger.

| Situation | `--parallelmethod` | `--distributekeycolumn` |
|---|---|---|
| Under ~20M cells | `None` (default). Splitting usually costs more than it saves | – |
| Integer key leading a selective clustered index (identity…), no big gaps | `RangeId` (min/max ranges) | key column |
| Indexed integer, date or string key, gaps or skew | `Ntile` (even row counts; key need not be unique) | key column |
| Natively partitioned table, partitions of similar size (SQL Server, PostgreSQL, Oracle, MySQL, Teradata and their `adbc_*`; Db2 for LUW range partitioning with `adbc_db2`, 1.7+) | `DBPartition` | – |
| No usable key, SQL Server / PostgreSQL / Oracle / Netezza (1.4+) | `Physical` | – |
| Date column, want `year=…/month=…` folders | `Timepartition` | `"(col, year, month)"` |
| One file per business value, an expression like `YEAR(col)`, or incremental extracts | `DataDriven` (+ optional `--datadrivenquery`) | column or expression |
| Engine without `Physical` (Teradata, MySQL, HANA, ClickHouse, Db2, Informix, ODBC/OLE DB) and no good key | `DataDriven` on a business column | column |
| SQL Server backup file (`backup_mssql`, 1.5+) or Oracle RMAN backup (`backup_rman`, 1.6.0+), any size worth splitting | `Physical` (resolves to `Pages`); only `None` and `Physical` are allowed | – |

`Random` and `RangeId` need an **integer** key; up to 1.8.x they leave out the rows whose key is NULL (since 1.9 these
go to the first chunk). A `--query` with `CONNECT BY`, `QUALIFY` or `WINDOW` must use `None`: the parallel methods drop
these clauses (issue #496). Don't recommend `Random` unless asked (kept for compatibility and benchmarks; often the slowest). `Ctid`, `Rowid`,
`Physloc` and `NZDataSlice` are **deprecated** in 1.4: write `Physical`, which picks the same strategy
from the connection type (only on 1.3 and older use the engine name). On SQL Server, `Physical` is
rarely the fastest: prefer `RangeId`/`Ntile` on a good clustered key. Details: parallelism.md.

Then set `--paralleldegree` (default `-2` = cores/2; `0` = all cores; `N>0` = exactly N threads,
capped at core count; `-N` = cores/N) and decide on `--merge` (see parallelism.md).

## Hard rules

- **Use long flags only.** Short flags are inconsistent across doc pages (e.g. `-d` is the CSV
  delimiter, not the database; database is `-I`). Long flags are unambiguous.
- **ADBC connectors** (`adbc_mssql`, `adbc_pgsql`, `adbc_oracle`, `adbc_netezza`, `adbc_teradata`, `adbc_db2`, `adbc_informix`, `backup_mssql`, `backup_rman`) write **Parquet only**
  and run on Windows/Linux **x64 only**. If the user wants CSV with ADBC, explain and propose the
  non-ADBC connector.
- **Merge** (`--merge true`) works for CSV, TSV, BSON and binary only, not gzip, and **not for cloud destinations**.
  Since 1.8.1 it is **refused for Parquet, JSON and XLSX** (exit code 1), whatever the method: a parallel export
  writes one file per chunk, read as one dataset. A single Parquet file needs `--parallelmethod None`.
  Its default is `false` since 0.32. For cloud targets, omit it or set `--merge false`.
- `--port` does not exist: give the port in `--server "host:port"` (SQL Server: `host,port`; ClickHouse: connections.md).
  `--quotes` takes a value: `--quotes true`.
- `--fileinput` SQL files must contain one query **without a trailing `;`**.
- `DBPartition` needs `--sourceschema` + `--sourcetable`, no key column and no `--query` / `--fileinput`; it falls back to `None`
  with a warning when the table is not partitioned (Db2: not range partitioned, or Db2 for i).
- `Physical` (and the deprecated `Physloc`, `Rowid`, `Ctid`) needs `--sourceschema` + `--sourcetable`
  and no key column; a `--query` may only add a simple `WHERE`. It fails on `odbc`, `oledb`, `mysql`,
  `clickhouse`, `hana`, `teradata`, `adbc_teradata`, `adbc_db2` and `adbc_informix`.
- `adbc_teradata`, `adbc_db2` and `adbc_informix` refuse `--trusted`: use `--user`/`--password` (or a connection string).
  `adbc_db2` targets Db2 for LUW; Db2 for i works for queries; Db2 for z/OS is not supported (use `odbc`).
- `adbc_informix` (1.9+): `--server` is the **DRDA** listener (`drsoctcp`, 9089 by default), never the SQLI port
  (9088); `--database` required; `DBPartition` falls back to `None`. A `SELECT FIRST n` / `LIMIT n` in the `--query`
  applies to each chunk of a parallel method.
- `backup_mssql`: no database credentials; a striped backup needs every stripe (pattern or `;` list);
  `--query` only as `SELECT * | columns FROM [schema.]table`, no `WHERE`, with an optional final `ASOF(…)`
  (1.8.1+); the exception is the log events, `SELECT * FROM arpemsbackup.log_events [WHERE …]` (the `WHERE` and
  `log_events_summary` 1.9+, in a narrow form: connections.md, "Log events"). A TDE or encrypted backup needs
  the private key of the certificate (1.6.6+): never guess the key file or its password, ask.
- `backup_mssql` (1.6.7+) reads the **latest version** the files hold, the whole table; with log backups (1.7.5+),
  as it is at the end of the last one. A pattern such as `"*"` also applies the `.trn` files it matches: write
  `"*.bak"` to read without the log. What the log cannot replay fails the export, naming it. Only what changed, for
  an incremental load: `adbc.arpemsbackup.read_mode` (1.7.3+, connections.md, "Log backups"), method `None`.
  A backup that could be the newest and cannot be used fails the export, naming it. Before proposing
  `FASTBCP_BACKUP_RESTORE_MODE=best_effort` or `FASTBCP_BACKUP_RESTORE_POINT=full`, say that they can read
  **older rows**: first fix the files named in the error. Details and the upgrade table: connections.md.
- `backup_rman`: no credentials; give **every piece** of the backup (every set, every piece of a
  multi-piece set) by patterns or a `;` list, quoted. Since 1.6.8, incremental backups are read with their
  level 0, at the **latest version**, the whole table: give the whole chain; a missing level fails the export,
  naming the backup needed. The same rule as `backup_mssql` applies before proposing `FASTBCP_BACKUP_RESTORE_*`
  (older rows). Up to 1.6.7, level 1 sets are refused (level 0 is read);
  `--query` only as `SELECT * | columns FROM [[container.]owner.]table`, no `WHERE`; encrypted sets
  are refused.
- `backup_mssql`, the table **at a point in time** (1.8.1+): end the `--query` with
  `ASOF(ts:2026-12-07T10:15:00)` (local time of the database server) or `ASOF(lsn:…)`, and give the full backup and
  every log backup up to that point. Ask for the exact time; never guess it. See connections.md, "Point in time".
- Methods `Random`, `DataDriven`, `RangeId`, `Ntile`, `Timepartition` require `--distributekeycolumn`.
  Ask for the column if unknown, never guess one.
- Parallel methods: the docs say `--sourceschema`/`--sourcetable` are mandatory. Set them whenever the
  table is known, even if a `--query` is also given (`DBPartition` refuses a query).
- Quote every value containing spaces, backslashes, `$`, `&`, `|` or other shell characters.
  In PowerShell, escape a literal `$` with a backtick (e.g. `` "`$partition.PF(col)" ``).

## Secrets

- Never write a real password or license content into a command you show. Prefer `--trusted`
  (integrated auth); otherwise, since 1.8.1, a **secret reference** in single quotes, which FastBCP reads itself:
  `--password '{secret:wincred:DWH_PROD_reader}'` (Windows Credential Manager), `'{secret:keepass:…}'`,
  `'{secret:file:…}'` (systemd, Docker, Kubernetes) or `'{secret:env:FASTBCP_PASSWORD}'`. Also as the value of a key in
  `--sourceconnectstring`. Ask which store the user has. See secrets.md.
- Up to 1.7, reference a shell variable the user sets beforehand, `--password "$FASTBCP_PASSWORD"` (bash) or
  `--password $env:FASTBCP_PASSWORD` (PowerShell): the shell expands it, so the password shows in the process list.
- Cloud credentials come from `--cloudprofile` or the provider's standard env vars / managed identity,
  never from the command line, and not from secret references. See outputs.md.
- FastBCP masks passwords in its own logs (inside a `uri=`, since 1.8.1 only), but not in shell history.

## Shell conventions

| OS / shell | Executable | Line continuation |
|---|---|---|
| Linux / macOS (bash, zsh) | `./FastBCP` | `\` |
| Windows PowerShell | `.\FastBCP.exe` | `` ` `` (backtick) |
| Windows cmd.exe | `FastBCP.exe` | `^` |
| Docker | `docker run --rm arpeio/fastbcp:latest` | `\` |

Order arguments: connection → source → output → format → parallelism → advanced.

## Example

SQL Server table to Parquet on Linux, integrated auth, parallel without a key column:

```bash
./FastBCP \
  --connectiontype mssql \
  --server "sqlprod01" \
  --database "Sales" \
  --trusted \
  --sourceschema "dbo" \
  --sourcetable "Orders" \
  --directory "/exports/{sourcedatabase}/{sourcetable}" \
  --fileoutput "orders_{startdate}.parquet" \
  --parallelmethod Physical \
  --paralleldegree -2 \
  --runid "sales_orders_daily" \
  --nobanner
```

## Running and checking

- Check the version first (see above). Help is `./FastBCP --help` (1.4+, exit code 0) or
  `./FastBCP '-?'` (quoted: `?` is a shell wildcard). Before 1.4, `--help` printed the usage followed by
  parameter errors and exited with code 1; use `'-?'` there.
- Add `--loglevel Debug` to diagnose a failing run; reuse the scheduler's run id in `--runid`.
- For a quick test on a large table, export a filtered `--query` first (e.g. a `WHERE` on a date).
- Exit code: treat any non-zero exit code as a failure and read the log. 1: a refused combination of parameters, an
  invalid `FASTBCP_*` variable or a secret that cannot be read; 2: an unknown flag or value, an invalid `--config`, or
  a failed run; since 1.5, 99 (no or invalid license, or missing ADBC block) and 100 (license expired past its grace period).
