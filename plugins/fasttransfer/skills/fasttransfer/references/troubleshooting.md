# FastTransfer – Troubleshooting and pitfalls

## First steps when a run fails

1. Re-run with `--loglevel debug` (or `verbose`) and a recognisable `--runid`.
2. Check `--version`. `--loadmode Merge`, `--keycolumns` and `UNION` in `--query` need 1.5; DuckDB with an `adbc_*` or backup type, `quack:` servers,
   `FASTTRANSFER_DUCKDB_STORAGE_VERSION` and `FASTTRANSFER_TERADATA_STAGING_TABLE` need 1.4; `adbc_informix`, `CHANGES(...)`, the `bao` / `keyring` stores and KeePass `#Field`
   need 1.3; secret references (`{secret:...}`) and the `FASTTRANSFER_SECRETS_*` variables need
   1.2; `ASOF(...)`, the `.trn` log backups applied and the TLS profiles (`FASTTRANSFER_*_STRICT_SECURITY`)
   need 1.1.6; `--loadmode Create`, `--inferdatatype`, the backup sources (`backup_mssql`,
   `backup_rman`) and `FASTTRANSFER_ADBC_SSLMODE` need 1.1; the `adbc_*` types and `Physical` need 1.0;
   `DBPartition`, `Timepartition` and
   `FASTTRANSFER_DATEFORMAT` need 0.18; the env vars `FASTTRANSFER_LOADSTEPTIMEOUT_MINUTES` and
   `FASTTRANSFER_SORTEDINPUT` need 0.17.
3. Test with a small `--query` (e.g. `TOP 1000` / `LIMIT 1000` / `FETCH FIRST 1000 ROWS ONLY`, in the
   source dialect) and `--parallelmethod None`.
4. Exit code 0 means success; any non-zero code is a failure, with the reason in the log. 99 = no or
   invalid license (or no ADBC driver block for an `adbc_*` run), 100 = license expired.

## Common mistakes

| Symptom / mistake | Fix |
|---|---|
| "Failed parsing parameters" | A flag name or value is wrong. Check the exact spelling: `--sourceconnectstring` (not `--sourceconnectionstring`), `--degree` (not `--paralleldegree`), and allowed values (e.g. `--targetconnectiontype msbulk`, not `mssql`). `adbc_*` and `Physical` are rejected this way before 1.0; `backup_mssql`, `backup_rman`, `--loadmode Create` and `--inferdatatype` before 1.1. Since 1.1 an empty or stray argument also ends here (it crashed before) |
| Target table does not exist | Create the table first with compatible column types, or let FastTransfer create it with `--loadmode Create` (1.1+, see [parameters.md](parameters.md)). Before 1.1 FastTransfer never creates tables |
| After an upgrade to 1.1, a script with `--loadmode Replace` empties the target table | `Replace` is an alias of `Create` since 1.1: it creates the table, or **truncates** it when it exists. Up to 1.0 it behaved like `Append`. Write `Append` to keep the rows |
| Columns land in the wrong target columns, or types fail | The default mapping is by **position**. Use `--mapmethod Name` when the column order differs. 1.5+ warns when the same names are in another order |
| `--mapmethod Name`, `pgcopy` → `pgcopy` or `pgsql` target: values in the wrong columns, exit code 0 (1.4 and older) | **Wrong data silently** when the column order differs. Fixed in 1.5: upgrade, and check the tables loaded this way. Before, list the columns in the target order in `--query` |
| After an upgrade to 1.5, columns land elsewhere on a `pgsql`, `oradirect` or `teradata` target | `Position`, the default, used to map by name there. Add `--mapmethod Name` |
| `Merge`: "… key values are present more than once … rows have a NULL", exit code 2 (1.5+) | The target is untouched. Keep one row per key in the query, with no NULL in the key |
| `Merge`: the target has no primary key, or a ClickHouse table is not a `ReplacingMergeTree` on the key (1.5+) | Give `--keycolumns` |
| `Merge` does not delete the rows removed from the source (1.5+) | By design. Deletes come only from a backup source with `CHANGES(..., MODE:net)` |
| Tables `ft_merge_…` left in the target (1.5+) | A run was killed. Check that no run is active, then drop them |
| `UNION` in `--query`: *"Specified cast is not valid"* (1.4 and older), or refused with a parallel method (1.5+) | 1.5 with `--parallelmethod None`, or a view |
| "Set a Distribute Key Column when using … method" | `Random`, `Ntile`, `RangeId`, `DataDriven`, `Timepartition` need `--distributekeycolumn` |
| `DBPartition` or `Timepartition` rejected | Needs 0.18. On 0.17 use `DataDriven` (see [parallelism.md](parallelism.md)) |
| `DBPartition` with `--query` / `--fileinput` | Not allowed. Give `--sourceschema` + `--sourcetable`; to filter rows, use another method |
| `DBPartition` logs a warning and runs single-stream | The table is not partitioned, has one partition, or the source type is not supported: it fell back to `None`. Use `Timepartition` or `Ntile` |
| `Timepartition`: the source can't convert the date bounds | The bounds are sent as `yyyy-MM-dd` text: set `FASTTRANSFER_DATEFORMAT=yyyyMMdd` if the source needs that |
| `Timepartition` stops with an error before the transfer starts | `FASTTRANSFER_DATEFORMAT` has a value other than `yyyy-MM-dd` or `yyyyMMdd` |
| *"Cannot bulk load. The bulk data stream was incorrectly specified as sorted…"* (`msbulk`, partitioned target with a rowstore clustered index, `DataDriven`) | Fixed in 0.18 (the hint is no longer sent there): upgrade. On 0.18+, set `FASTTRANSFER_SORTEDINPUT=true` only when the source really is sorted on the partition column |
| `pgcopy` target, non-PostgreSQL source: NULL dates fail with *"invalid input syntax"*, NULL text loaded as empty strings | Fixed in 0.18: upgrade |
| Vulnerability scanner flags `System.Security.Cryptography.Pkcs` 9.0.13 (CVE-2026-84008, CVE-2026-70162) | Replace the binary with 0.18.1 or later. Updating the server's .NET runtime doesn't help (self-contained binary) |
| "Set a Source Schema and Source Table when using Physical (Ctid) method even if you define a query" (also `Physical (Rowid)`, `Physical (Physloc)`, or the bare engine name) | `Physical` needs `--sourceschema` + `--sourcetable` on PostgreSQL, Oracle and SQL Server, even with `--query`. New in 1.0 for SQL Server (`Physloc` took a query alone before) |
| "Physical method is not supported for source connection type …" | No physical split for that engine (MySQL, Teradata, HANA, ClickHouse, Db2, DuckDB). Use `DBPartition`, `Ntile`, `RangeId` or `DataDriven` |
| "Physical method cannot identify the source engine behind connection type 'odbc'" | Use a native or `adbc_*` type; for SQL Server through `odbc`, the deprecated `Physloc` is still accepted |
| "Parallel method Ctid is deprecated and will be removed in 2.0 ==> use --parallelmethod Physical" (warning) | Replace `Ctid` / `Rowid` / `Physloc` / `NZDataSlice` with `Physical`. The run is not affected |
| "Ctid method can be used only with Postgres source" (same for Rowid / Physloc / NZDataSlice) | A deprecated engine name on the wrong source type. Write `Physical`. See [parallelism.md](parallelism.md) |
| Inconsistent rows with `Ctid` from a `pgcopy` source into a `pgcopy` target while the table is written (0.18.0 and older) | Fixed in 0.18.1 (one exported snapshot for all chunks). Upgrade, or avoid writes during the transfer |
| Query containing the word `COPY` (e.g. a table `COPYTABLE`) truncated (0.18.0 and older) | Fixed in 0.18.1 |
| Missing or duplicated rows with `Physical` on SQL Server (`Physloc`) | The source was written during the transfer. Use it only on read-only data or snapshots, otherwise use `Ntile` |
| SQL Server `Physloc` with an even `--degree` no faster than one stream (0.18 and older) | The former split key left a single active stream. Fixed in 1.0; before, use `Ntile` or `RangeId` |
| `--useworktables` with `msbulk` or `pgcopy`: the log shows *"Fail Merge Data"*, the target stays empty, exit code 0 (0.18 and older) | **Data is lost silently.** Fixed in 1.0, where a failed merge fails the run. Before 1.0, don't use `--useworktables` with these targets |
| `Ntile` on a date / timestamp key, or `Ntile` / `DataDriven` on a key holding NULLs: fewer rows in the target than in the source, exit code 0 (0.18 and older) | **Rows are left out silently** (rows on a chunk boundary, and all NULL-key rows). Fixed in 1.0. Before, use a numeric NOT NULL key (`RangeId`, `Ntile`), and compare row counts |
| Oracle source (`oraodp`), `Ntile`: *ORA-00932 inconsistent datatypes: expected NUMBER got DATE*; `Ntile` / `DataDriven` on a `DATE` key: *ORA-01861* / *ORA-01843*; PostgreSQL `pgsql` source, `Ntile` on a `date`: *Unable to cast object of type 'System.DateOnly'* (0.18 and older) | Fixed in 1.0. Before, use `RangeId` on a numeric key, or `Rowid` / `Ctid` |
| Rows with a NULL key missing with `RangeId` or `Random` | By design: a range or a modulo never matches NULL. Use a NOT NULL key, or `Ntile` / `DataDriven` (1.0+ transfer the NULL-key rows) |
| Oracle `--query` holding `#` (e.g. `SERIAL#`) cut at the `#` (0.18 and older) | Oracle queries are parsed with Oracle rules since 1.0. Upgrade |
| Oracle `--query` with `FROM t PARTITION (P1)` fails at parse time (1.0+) | Filter with a `WHERE` on the partition key, or transfer the whole table with `DBPartition` |
| Db2 `--query` with `CURRENT DATE`, `CURRENT TIMESTAMP(6)` or `CURRENT DATE - 30 DAYS` fails to parse (0.18 and older, `odbc`) | Db2 rules apply since 1.0 (`adbc_db2`, and `odbc` on a Db2 server). Upgrade |
| `--query` with `QUALIFY`, a named `WINDOW` or `CONNECT BY`, read with `Ntile`, `Random`, `RangeId`, `DataDriven` or a physical method: the clause is lost and the rows differ (1.0 and older) | Fixed in 1.1, which keeps every clause of the query. Such a query returns other rows after the upgrade: the ones the query asks for |
| `Ntile` on an Oracle (`oraodp`) or MySQL source: fails with a `--query`, splits the rows wrongly with a table (1.0 and older) | Fixed in 1.1. Before, use `RangeId` on a numeric key, or `Physical` on Oracle |
| SQL Server: *"the tcp: prefix is not accepted (the connection is TCP anyway)…"* or *"a port after a named instance is written with a comma…"* (1.1+) | Drop `tcp:`, and write `host\INSTANCE,port`. Accepted forms: `host`, `host:port`, `host,port`, `host\INSTANCE`, `host\INSTANCE,port` |
| SQL Server native types (`mssql`, `msbulk`, `msoledbsql`) with `host:port`: the connection hangs or fails after the connect timeout (1.0 and older) | `host:port` is accepted since 1.1. Before, write `host,port` |
| `pgcopy` target, non-`pgcopy` source: fractional seconds lost, binary values loaded as the text `System.Byte[]`, a column with an upper case or spaced name not found (1.0 and older) | Fixed in 1.1. The time zone shift of `timestamptz` is not (see "Known limitations in 1.1 and 1.2") |
| `--sourcetrusted` together with `--sourceuser` | Not allowed. Use integrated auth or user/password, not both (same on the target side) |
| `--query` together with `--fileinput` | Not allowed. Use one of them |
| `nzcopy` source type rejected | Not a CLI value. Use `nzsql` (or `nzbulk`, work in progress) |
| Bulk load times out after 60 minutes (`msbulk`, `orabulk`) | Set `FASTTRANSFER_LOADSTEPTIMEOUT_MINUTES` higher |
| Slow `msbulk` load into a table with a clustered index | If the source is sorted on that index, set `FASTTRANSFER_SORTEDINPUT=true`. Tune `--batchsize` |
| `hanabulk` target: the load seems to hang, one core busy (1.3 and older) | Set `--batchsize 2000`. Default since 1.4 |
| `hanabulk` target: *"Source column type … and destination column type … do not match"*, or *"Column 'BaseTableName' does not belong to table"* from DuckDB (1.3 and older) | Fixed in 1.4. Before, cast the column to the type of the target; no workaround from DuckDB |
| Tables `FT_staging_…` left in a Teradata database (1.4+) | A run was killed. Check that no run is active, then drop them |
| Teradata target: the run ends in error because rows are missing (1.4+) | A `SET` table drops duplicate rows. Remove them in the source query, or use a `MULTISET` table |
| Problems loading into a clustered columnstore table (`msbulk`) | Try `--useworktables`, **on 1.0+ only** (see above) |
| Run fails although the source and target are fine | A database log sink in `FastTransfer_Settings.json` is unreachable. Fix it or remove that sink |
| Settings file ignored on Linux | The name is case-sensitive: `FastTransfer_Settings.json`, or pass `--settingsfile` |
| Database unreachable from Docker with `localhost` | Use `host.docker.internal` or the host IP |
| `$PARTITION…` broken in PowerShell | Escape `$` with a backtick inside double quotes |
| Double quotes inside `--query` | Double them: `"select * from ""tpch_10"".orders"` |
| Wants cloud files (`s3://`, `gs://`…) | Not documented for file imports or targets: download the files first. Exception: a SQL Server backup in S3 or Azure, read in place by `backup_mssql` (connections.md) |
| Linux: `Aborted` with a .NET trace at start, before any log of the transfer | OpenSSL 3 (or ICU) is missing: install `libssl3` and `libicu72` (Debian 12), or use the Docker image |
| Wants to export to files | That's FastBCP, not FastTransfer |

## Secret references (1.2+)

| Symptom / mistake | Fix |
|---|---|
| "--targetpassword is not used with --targetconnectstring: the secret would not be read. Put the reference in the connection string." (or the source) | With a connection string the password option is not used: put `Password={secret:...}` (or the driver's password key) in the connection string and drop the option |
| The run stops before connecting, naming a `{secret:...}` reference | The secret cannot be read: missing credential, unknown KeePass entry or wrong KeePass key, missing or unreadable file, unset variable. Check the store, the path (exact case and spaces of the KeePass groups and title) and the account the job runs under |
| PowerShell: the password is wrong although the secret is right | The reference was not single-quoted: `{...}` is a script block. Write `'{secret:wincred:NAME}'` |
| `wincred`: the secret is found interactively, not in the scheduled job | Each Windows account reads its own Credential Manager: create the credential logged on as the job's account. A task set to "Do not store password" cannot read it |
| `env`: the variable is set but not found (Linux) | Export it (`export DWH_PWD`), or set it in the environment of the FastTransfer process |
| `file`: warning that other users can read a secret file | `chmod 600` the file (or `0400` in a Kubernetes secret volume) |
| Oracle native type (`oraodp`, `orabulk`, `oradirect`) stops naming the reference | The secret holds both `'` and `"`, which their connection string cannot carry. Change the password |
| Login fails with `{secret:...}` on 1.1 or older | No secret references before 1.2: the reference is sent as the password itself. Upgrade, or use trusted authentication |
| Login fails for the user `{secret:...}` | `--sourceuser` / `--targetuser` take no reference: put user and password in a connection string |
| `bao`: "OpenBao refused the token (403 permission denied)" | Wrong or expired token, or no `read` on `<mount>/data/<path>` |
| `bao`: "no secret …" or "… has no field '…'" | The path is the one of `bao kv get` (mount first, no `data/`); the message lists the fields of the secret |
| `bao`: "cannot be reached" or a redirect | Check `FASTTRANSFER_SECRETS_BAO_ADDR` (`https://`, the active node or load balancer) and `…_BAO_CACERT` for a private authority |
| `keyring`: "no keyring entry" for a secret made with `cmdkey` | `keyring` reads what the Rust crate wrote; use `wincred` |
| After the upgrade to 1.3, "no entry" / "no field" for a KeePass title holding `#` | Add `#Password` at the end of the reference, or use the entry's UUID |

## ADBC (`adbc_*`, 1.0+)

| Symptom / mistake | Fix |
|---|---|
| "ADBC connection types (adbc_*) cannot be mixed with other types: source is …, target is …" | Use `adbc_*` on both ends, or on neither (1.4+: DuckDB may be one of the ends). Nothing was truncated or loaded |
| "ADBC connection types (…) are available on Linux x64 and Windows x64 only" | Linux ARM64 build: use the native types there, or run the x64 build |
| "-W (--useworktables) is not available with an ADBC target" | Remove `--useworktables`: the parallel streams load the target table directly |
| Warning "-B (--batchsize) … has no effect with an ADBC target" | Remove `--batchsize`; the drivers size their own batches |
| Exit code 99 with "Licence : …" on an `adbc_*` run | The `--license` file has no ARPE ADBC DRIVER block. Use a file holding both blocks, or `License=<file>` in the connection string, or `ARPEIO_ADBC_LICENCE_FILE` |
| Target table not found although it exists | `--targetschema` / `--targettable` are case-sensitive with `adbc_*`: `ORDERS` on Oracle, Db2 and Teradata, `orders` on PostgreSQL |
| "Unknown database option" (e.g. `data source`, `Trusted_Connection`) | The connection string is in ADO.NET vocabulary. Use the usual flags (`--sourceserver`…), or `uri=…` with driver options (connections.md) |
| Logon fails with a password holding `@`, `:` or `/` in a `uri=` | Percent-encode it (`%40`, `%3A`, `%2F`), or use `--sourceuser` / `--sourcepassword` |
| `--sourcetrusted` / `--targettrusted` refused on Netezza | No integrated logon for `adbc_netezza`: use user and password |
| Load stops on a PostgreSQL `infinity` date or timestamp, error naming the column | Only two `adbc_pgsql` ends copy them. Map them in the query, e.g. `NULLIF(valid_to, 'infinity')` |
| "The distribution key … holds a PostgreSQL infinity date or timestamp" | Use another key, `RangeId` on a numeric key, or `None` |
| Load into a PostgreSQL target stops with an error naming a column and a row | The value does not fit the column (e.g. `3000000000` into `integer`). Widen the column or cast in the query |
| Parallel load into an `adbc_mssql` heap with a nonclustered index no faster than one stream | Expected: the streams wait on each other there. A heap without index, or a clustered index, loads in parallel |
| Parallel load into an `adbc_db2` target fails at volume with *SQLCODE -911 SQLSTATE 40001* (1.0) | Lock escalation between the streams. Fixed in 1.1, where each stream commits every 50,000 rows. On 1.0, use `--parallelmethod None`, or a `--targetconnectstring` with `adbc.arpedb2.ingest.commit_interval_rows=50000` |
| `adbc_netezza` or `adbc_pgsql` cannot connect to a server without TLS, or with an old TLS version only | The drivers negotiate TLS by default. 1.1+: set `FASTTRANSFER_ADBC_SSLMODE` (`disable`, `prefer`, `require`, `verify-ca`, `verify-full`). 1.0: put the driver's `sslmode` in the connection string (`adbc.arpenz.sslmode=`, `adbc.arpepgsql.sslmode=`) |
| "FASTTRANSFER_ADBC_SSLMODE='…' is not a valid sslmode" | Use one of `disable`, `prefer`, `require`, `verify-ca`, `verify-full`. The run stopped before connecting |
| "FASTTRANSFER_SOURCE_STRICT_SECURITY='…' is not a valid TLS profile…" (or TARGET) | Use `default`, `pqc`, `cnsa2` or `cnsa1` (1.1.6+). The run stopped before connecting |
| "The connection string sets the TLS profile twice…" | Keep one `tls_profile` (or `TLS Profile`, `TlsProfile`, `?tls_profile=` in the `uri=`) per end |
| Connection fails with `pqc` or `cnsa2` | The server does not offer TLS 1.3 with ML-KEM, by design. On `adbc_mssql` these profiles use TDS 8.0 strict encryption (SQL Server 2022+, Azure SQL, Fabric) and verify the server certificate: it must chain to a trusted CA, or give `adbc.arpemssql.tls_ca_file`. Use `cnsa1` or `default` for an older server |
| Warning: a `*_STRICT_SECURITY` variable is ignored | The connection type of that end is native: TLS profiles apply to `adbc_*` types only |
| Time zone offsets differ from the source (SQL Server `datetimeoffset`, Oracle `TIMESTAMP WITH TIME ZONE`, Teradata) | They arrive as the same instant in UTC (`+00:00`) |
| `adbc_informix` cannot connect on port 9088 | That is the SQLI listener. Use the DRDA one (`drsoctcp`, 9089 by convention); the DBA may have to add it |
| Informix target: text shorter than in the source, no error | The database is not ANSI-mode: Informix cuts it. Widen the columns (lengths are in bytes) |
| Informix target: error -458 (long transaction) | The load fills the logical log. Keep the default commit interval, or lower `adbc.arpeinformix.ingest.commit_interval_rows` |
| Driver warnings no longer on stderr | They go to FastTransfer's log. Add `arpeio.adbc.warnings_to_stderr=true` to the connection string to also get the raw output |
| `adbc_db2` source or target: *column … has CCSID 923, which this driver cannot decode* (also 850, 1252, 5348) | The Db2 database uses a single-byte code page. Upgrade to 1.1.1 (ArpeDb2 0.4.4), which converts these four. Another CCSID is still refused |
| `adbc_db2`: *DRDA connect failed: login timed out after 30 s (adbc.arpedb2.login_timeout)*, now and then, on a server that answers | The database is not activated: Db2 shuts it down when its last connection closes, and the next connection waits for it to start again (seen between two runs, and between FastTransfer's planning connection and the next one). Have the DBA run `db2 activate db <name>` (it stays active until `db2stop` or `db2 deactivate db`) |
| New `WARN adbc_oracle driver: warning: ORA-28002 …` (or ORA-24344) lines in the log after an upgrade to 1.1.1 | ArpeOracle 0.4.9 reports the server's warnings, which 1.1.0 dropped. The run is not affected; ORA-28002 means the password expires soon |

## Creating the target table (`--loadmode Create`, 1.1+)

| Symptom / mistake | Fix |
|---|---|
| Warning "--inferdatatype is only used with -L Create: ignored" (same for a `FASTTRANSFER_INFER_*` variable) | Add `--loadmode Create`, or drop the option: it does nothing with `Append` or `Truncate` |
| "Target table … was not found, but … exists: names are used exactly as typed…" | The table exists in another case. Write `--targetschema` / `--targettable` as stored. Nothing was created |
| The existing target table was emptied | `Create` truncates a table that exists and keeps its structure. Use `Append` to add rows |
| The existing table keeps its old column types | By design: when the table exists nothing is inferred and nothing is altered. Drop it to have it created again |
| The load fails on a value longer than its column | A value is never truncated. With `fast` / `allvarchar`, a text column with no declared length gets 256 characters: raise `FASTTRANSFER_INFER_DEFAULT_STRING_MAXSIZE` (or `max`). With `best`, add `FASTTRANSFER_INFER_STRING_MARGIN` |
| "A row of the source does not fit a type inferred by --inferdatatype best…" | A row written after the scan, or missed by a sample. The table created by that run was dropped: run again with a full scan (unset `FASTTRANSFER_INFER_SAMPLE_PERCENT`) or with `--inferdatatype fast` |
| "Infer Data Type best : the profiling of the source failed…" | Nothing was created. Run again with `--inferdatatype fast` to skip the profiling |
| A failed run leaves the new table empty or partly loaded | Expected. The next run finds it, truncates it and loads it |
| SQL Server to SQL Server (`mssql` → `msbulk`): the table is created, then *The locale id '1033' of the source column '…' and the locale id '1036' of the destination column '…' do not match* | The created text columns take the target database's collation, and its locale differs from the source column's. Use `adbc_mssql` on both ends (the load works, the columns keep the target's collation), or create the table with the source collation on its text columns (`COLLATE SQL_Latin1_General_CP1_CI_AS`…) and load with `--loadmode Truncate`. Drop the empty table the failed run left first |
| A later `--loadmode Append` fails on larger values (table created with `best`) | The types fit the data read at creation time. Widen the columns, or create the table with `FASTTRANSFER_INFER_STRING_MARGIN` |
| "--inferdatatype allvarchar needs a source whose engine is known…" | Not available with a generic `odbc` or `oledb` source: use a native or `adbc_*` source type |
| "The select list of the query (-q / -f) cannot be rewritten for the … method…" | With `Physical` and `allvarchar` / `best`, the query must be a single `SELECT` listing its columns, or `SELECT *` on one table. Or give `--sourceschema` + `--sourcetable` without a query |
| "The MySQL target is not in strict mode…" | Set a strict `sql_mode` (`STRICT_TRANS_TABLES` or `STRICT_ALL_TABLES`) on the MySQL target. Nothing was created |
| MySQL target: the table is not created (text columns above 65,535 bytes per row) | Create it yourself, with `TEXT` columns where needed, and load it with `--loadmode Truncate` |
| "FASTTRANSFER_INFER_…='…' is not valid…" | The run stopped before any connection. `…_DEFAULT_STRING_MAXSIZE`: an integer from 1, or `max`; `…_STRING_MARGIN`: a number of characters or a factor `2x` to `10x`; `…_SAMPLE_PERCENT`: above 0 and up to 100 |

## Backup sources (`backup_mssql`, `backup_rman`, 1.1+)

| Symptom / mistake | Fix |
|---|---|
| "Source type backup_mssql reads a SQL Server backup file (ArpeMSBackup), which returns Arrow batches: the target must be an ADBC type…" | Use an `adbc_*` target (`adbc_mssql`, `adbc_pgsql`, `adbc_oracle`, `adbc_netezza`, `adbc_db2`, `adbc_teradata`). Nothing ran |
| "… method is not available with source type backup_…: a backup has no SQL engine to split it" | Only `--parallelmethod None` or `Physical` |
| `--query` with a `WHERE`, a join, a function… refused | A backup source reads one table (`SELECT [TOP n] * \| columns FROM … [ASOF(...) \| CHANGES(...)]`); `WHERE` only filters the technical columns of the changes |
| "The query reads ASOF(…) and CHANGES(…): the table at a point, or its changes between two, not both." | Keep one of the two |
| "… the source connection string sets …changes…: ask for the changes once." | Keep the `CHANGES` clause or the `changes` option, not both |
| `CHANGES` on SQL Server stops at the first update | `all` and `net` need Change Data Capture on a rowstore table, turned on before the changes; `deletes_only` does not |
| `CHANGES`: the changes stop early, no error | The table was dropped or truncated: `adbc.arpemsbackup.changes_on_drop_truncate=refuse` makes the run stop there (the default with `--loadmode Merge`, 1.5+) |
| `Merge` with `CHANGES` refused: `MODE:all`, `MODE:deletes_only`, or no `__action` in the query (1.5+) | `MODE:net`, with `__action` in the query (or `*`), or `WHERE __action IN ('I', 'U')` to leave the deletes out |
| An entry of `--sourcedatabase` matches no file | The run stops, naming it. Check the directory in `--sourceserver` and the names or patterns |
| The run stops naming a backup that cannot be used (a differential without its full backup, a missing stripe or piece, a backup still being written…) | By design, rather than reading older data without saying so; the target is untouched, `Truncate` included. Give the missing files, wait for the backup, or leave it out of `--sourcedatabase`. `FASTTRANSFER_BACKUP_RESTORE_MODE=best_effort` reads the newest usable version and `FASTTRANSFER_BACKUP_RESTORE_POINT=full` the last full (or level 0) backup: both can read older data |
| Table not found in the backup | The run stops before any pre-load step. Check `--sourceschema` / `--sourcetable` and the files given |
| Encrypted SQL Server backup | `--sourceuser` = the private key file of the certificate (`.pvk`, `.pfx`, PEM…), `--sourcepassword` = its password |
| The first read of a backup takes minutes before any row | The driver builds the index of the backup; the next reads reuse it |
| Warning "Backup index not saved: …" and every run indexes the backup again | The index directory cannot be written. Set `FASTTRANSFER_INDEX_DIR` to a writable directory (or fix `adbc.arpemsbackup.index_dir` / `adbc.arpeorabackup.index_dir` when the connection string sets it) |
| "FASTTRANSFER_INDEX_DIR must be a fully qualified path…" | Give the full path, with its drive on Windows |
| "FASTTRANSFER_BACKUP_RESTORE_POINT must be one of …" / "FASTTRANSFER_BACKUP_RESTORE_MODE must be one of …" | `latest`, `full`, and from 1.1.6 `set:`, `asof:`, `lsn:`, `ts:` for the point; `strict` or `best_effort` for the mode |
| The `.trn` log backups given are not applied (1.1.0 to 1.1.5) | Before 1.1.6 they are ignored without a word: the table is read as in the full / differential backup. Upgrade |
| "ASOF(...) reads a SQL Server backup at a point in time: -c backup_mssql only, not …" | `ASOF` is for `backup_mssql` only. Remove it, or read the backup files |
| "ASOF takes lsn:<lsn> or ts:<YYYY-MM-DDTHH:MM:SS[.fff]>, not '…'" | Write `ASOF(ts:2026-12-07T10:15:00)` (server local time) or `ASOF(lsn:…)` |
| "ASOF(...) is given more than once in the query…" | One point per read |
| "The query reads ASOF(…) and the source connection string sets …restore_point=…: give the point once." | Keep the `ASOF` clause or the `restore_point` option, not both |
| A point in time is refused: before the full backup, after the last log backup, or a gap in the log chain | Give the full (or differential) backup and every log backup up to the point. The database must be in the FULL recovery model: a `BULK_LOGGED` bulk load before the point is refused |
| A point in time is refused naming a table and a transaction | Without accelerated database recovery, a LOB value or a bulk load changed by a transaction still open at the point cannot be rebuilt exactly. Pick another point. In-Memory OLTP tables are not supported; uncompressed log backups of a TDE database need 1.3 |
| Backup source on Linux ARM64 | Not available: Windows x64 and Linux x64 only |

## Known limitations in 1.1 to 1.5

- **Native `pgcopy` target from a source that is not `pgcopy`**: `timestamptz` can be shifted by the
  server time zone, without an error. 1.1 fixed the fractional seconds and the binary values (`bytea`
  arrived as the text `System.Byte[]`); 1.0 and older also write those wrong. `inet` prefixes, `interval`
  and `infinity` values, which 1.0 changes, are not among the fixes listed for 1.1. `pgcopy` → `pgcopy`
  and `adbc_pgsql` → `adbc_pgsql` copy these exactly. For tables holding such columns, use those pairs
  (or `adbc_*` on both ends from another engine) and compare the values after the load.
- **Native PostgreSQL source (`pgsql`, `pgcopy`) into `orabulk`** fails on a `date` column (*Unable to
  cast object of type 'System.DateOnly' to type 'System.IConvertible'*). `adbc_pgsql` → `adbc_oracle` works.
- **Db2 and Teradata as `adbc_*` targets**, known limitations, unchanged from 1.0: an Oracle `NUMBER`
  into a Db2 `BIGINT`, Db2 `DECFLOAT` columns, Teradata `PERIOD` columns, Teradata load speed on large
  tables. Test such tables on a sample and compare the values. (Parallel loads into Db2 at volume failed
  in 1.0, see the ADBC table above; 1.1 commits every 50,000 rows on each stream.)
- **Parallel `orabulk` loads** into a table that is not partitioned can fail with *ORA-00054* (lock on the
  target table), and leave part of the rows. Use `--parallelmethod None`, or `adbc_oracle` on both ends.
- **Db2 source with a `--query` and `--loadmode Create`** (fixed in 1.4), in a database without a user temporary table
  space: a `DATE` is created as `TIMESTAMP` and a load to Db2 fails (to other engines it succeeds with the
  wrong type). Use `--sourceschema` + `--sourcetable` (parameters.md, "Limits").
- **No ADBC driver for Linux ARM64**, and no native Db2 type: on Linux ARM64, Db2 goes through `odbc`
  as a source only. The backup sources load into `adbc_*` targets only, so they are not available there
  either.
- **Time zone offsets** from SQL Server, Oracle and Teradata arrive as the same instant in UTC with
  `adbc_*` (unchanged from 1.0).
- **`--loadmode Create`**:
  - a text column with no declared length gets 256 characters, and a longer value fails the load (raise
    `FASTTRANSFER_INFER_DEFAULT_STRING_MAXSIZE`). XML, JSON and arrays are unbounded text;
  - SQL Server refuses NaN and infinity in `REAL` / `FLOAT`, and keeps 7 fractional digits of a
    nanosecond timestamp;
  - a MySQL `TIME` outside 00:00:00 to 23:59:59 fails on a target `TIME` column; a MySQL target table
    above the 65,535-byte row limit is refused;
  - a DuckDB target refuses a `time` value (fixed in 1.4); `mysqlbulk` refuses a `YEAR` target column;
  - `adbc_oracle` reads the date 0001-01-01 as 0000-12-30.
- **`--loadmode Create` from SQL Server to SQL Server with `msbulk`** between databases whose collations
  have different locales: the load fails after the table is created (see "Creating the target table"
  above). `adbc_mssql` on both ends works.
- **`Physical` on an Oracle source** needs `SELECT_CATALOG_ROLE`; without it the run fails after the
  target was truncated, and the target is left empty. A backup source checks before truncating; an
  Oracle source does not.
- **Not tested against a real database in 1.1.0**: `--loadmode Create` with ClickHouse, Netezza or SAP
  HANA (source or target), with Teradata as a target, and with Oracle RMAN backups (SQL Server backups
  give their declared types from 1.1.4); `NZDataSlice`
  (`Physical` on Netezza) with a `--query`. Test on a sample first, and say so to the user.

## Facts checked against the source code

The docs were corrected to match these, but older copies (and other sites) may still differ:

- Negative `--degree` **divides** the cores: `cores / abs(N)`. The default is `-4` (the `-?` usage text
  and the README shipped in the 1.1 zip still say `1`).
- `--mapmethod` defaults to `Position`.
- `pgcopy` target: binary COPY only when the source is also `pgcopy`; text (CSV) COPY otherwise.
- `--parallelmethod` and `--method` are both accepted, and so are `--distributekeycolumn` and the legacy
  `--distributeKeyColumn`. Generate the first form of each.
- `--loglevel` accepts `verbose`, `debug`, `information`, `warning`, `error` (no `fatal`).

## Version notes

- **0.16**: `--version` added; SAP HANA driver included on Linux. Last release line supporting .NET 7 (0.16.2).
- **0.17**: runs on .NET 10; new env vars `FASTTRANSFER_LOADSTEPTIMEOUT_MINUTES` and `FASTTRANSFER_SORTEDINPUT`.
- **0.18.0**: `DBPartition` and `Timepartition` parallel methods; `FASTTRANSFER_DATEFORMAT`; `msbulk`
  sorted hint no longer sent to partitioned rowstore clustered targets (fixes the "incorrectly specified
  as sorted" failure with `DataDriven`); `pgcopy` target loads NULLs from non-PostgreSQL sources correctly.
- **0.18.1** (security update, recommended for all 0.18.0 users): bundles `System.Security.Cryptography.Pkcs`
  10.0.13 (fixes CVE-2026-84008 and CVE-2026-70162, denial of service only; FastTransfer doesn't call the
  vulnerable APIs, but scanners flag them) and .NET runtime 10.0.13; driver updates (SqlClient 7.1.1,
  Oracle 23.26.301, Npgsql 10.0.3, MySqlConnector 2.6.2, DuckDB.NET 1.5.6.1, Teradata 20.0.10); `Ctid`
  with `pgcopy` source and target reads all chunks from one snapshot; queries containing `COPY` no
  longer truncated.
- **0.18.2** (licensing): the license is always validated; only `--help` and `--version` run without
  a license file (exit code 99 otherwise), and the free trial is a 30-day license file. Multi-block license files
  (several products in one file, any order). The default `FastTransfer.lic` is looked up in the working
  directory, then next to the executable. `--help`, `-?` no longer crash after parsing.
- **1.0.0**: ADBC connection types `adbc_mssql`, `adbc_pgsql`, `adbc_oracle`, `adbc_netezza`, `adbc_db2`,
  `adbc_teradata` as sources and targets, with the Arpe ADBC drivers bundled (Windows x64, Linux x64).
  `Physical` parallel method; `Ctid`, `Rowid`, `Physloc`, `NZDataSlice` deprecated (removed in 2.0).
  New SQL Server physical split key (all streams active, clustered columnstore handled); `Physloc` now
  requires `--sourceschema` + `--sourcetable`; `NZDataSlice` no longer does and accepts `nzbulk` /
  `nzoledb`; `msoledbsql` accepted for the physical split. `DBPartition` for Db2 for LUW (`adbc_db2`).
  Db2 and Oracle SQL rules for the source query. `Random` works on Db2 and Teradata. Fixes:
  `--useworktables` on `msbulk` / `pgcopy` lost the data with exit code 0; `Ntile` and `DataDriven` on
  date and timestamp keys lost rows between chunks and skipped NULL keys; Oracle `Ntile`.
- **1.1.0**: `--loadmode Create` creates the target table from the source when it does not exist, and
  truncates it when it does; `--inferdatatype allvarchar | fast | best` and the env vars
  `FASTTRANSFER_INFER_STRING_MARGIN`, `FASTTRANSFER_INFER_DEFAULT_STRING_MAXSIZE`,
  `FASTTRANSFER_INFER_SAMPLE_PERCENT`. Backup sources `backup_mssql` (SQL Server `.bak`, full and
  differential) and `backup_rman` (Oracle RMAN backup sets), read without restoring them, to `adbc_*`
  targets; env vars `FASTTRANSFER_INDEX_DIR`, `FASTTRANSFER_BACKUP_RESTORE_MODE`,
  `FASTTRANSFER_BACKUP_RESTORE_POINT`. `FASTTRANSFER_ADBC_SSLMODE` for `adbc_netezza` and `adbc_pgsql`.
  **Behaviour changes**: `--loadmode Replace` is an alias of `Create` (it behaved like `Append`); a
  source query read with `Ntile`, `Random`, `RangeId`, `DataDriven` or a physical method keeps every
  clause it holds (`QUALIFY`, named `WINDOW`, `CONNECT BY`), so a query that relied on a dropped clause
  returns different rows. Fixes: `Ntile` on an Oracle or MySQL source (failed with a query, split the
  rows wrongly with a table); `pgcopy` target (fractional seconds lost, binary values written as
  `System.Byte[]`, column names not quoted; the time zone shift is not addressed); `adbc_db2` target
  commits every 50,000 rows on each stream of a parallel load; an empty or stray command line argument
  is a parsing failure, not a crash; SQL Server `host:port` accepted, `tcp:` and `host\INSTANCE:port`
  refused with a clear message; every missing backup index directory is created private on Linux.
  Bundled drivers: ArpeMSSQL 0.8.4, ArpePGSQL 0.5.6, ArpeOracle 0.4.8, ArpeNetezza 0.3.12, ArpeDb2
  0.4.3, ArpeTeradata 0.3.8, ArpeMSBackup 0.4.1 (`adbc.arpemsbackup.index_threads_per_backup_file`),
  ArpeOraBackup 0.3.1.
- **1.1.1**: no CLI change; three bundled drivers updated. ArpeMSBackup 0.5.0: unbuffered reads to index
  a backup (`ARPEMSBACKUP_DIRECT_IO=0` goes back to the file cache) and one indexing pass for a
  compressed backup (`index_threads_per_backup_file` only with `ARPEMSBACKUP_SINGLE_PASS=0`). ArpeDb2
  0.4.4: databases in CCSID 923, 850, 1252 and 5348 read and written; bulk ingest about 25% faster
  (`adbc.arpedb2.bulk.chunk_rows` 32,767 by default instead of 1,000); a chunk above 2,114 rows no
  longer loses its other rows; reads use less memory and client CPU. ArpeOracle 0.4.9: server warnings
  reported in the log; AES-128 / AES-192 and SHA-384 / SHA-512 for native network encryption; a
  `NUMBER` holding infinity reads as `Infinity` / `+inf` instead of failing the query (a decimal or
  integer target refuses it). Bundled drivers: ArpeMSSQL 0.8.4, ArpePGSQL 0.5.6, ArpeOracle 0.4.9,
  ArpeNetezza 0.3.12, ArpeDb2 0.4.4, ArpeTeradata 0.3.8, ArpeMSBackup 0.5.0, ArpeOraBackup 0.3.1.
- **1.1.2, 1.1.3, 1.1.5**: no CLI change; newer bundled backup drivers (ArpeMSBackup 0.6.0, 0.7.0, 0.8.1).
- **1.1.4**: `--loadmode Create` from a SQL Server backup gives the column types declared in the backup.
  ArpeMSBackup 0.8.0, ArpeOraBackup 0.4.0.
- **1.1.6**: `backup_mssql` reads a table **at a point in time**: `ASOF(ts:...)` / `ASOF(lsn:...)` at the end
  of `--query`, or `FASTTRANSFER_BACKUP_RESTORE_POINT=ts:|lsn:`; the `.trn` log backups among the files
  are applied (they were ignored without a word before; `adbc.arpemsbackup.restore_log=false` keeps the
  old reading); `FASTTRANSFER_BACKUP_RESTORE_POINT` also takes `set:` and `asof:`. TLS profiles for the
  `adbc_*` types, post-quantum included: `FASTTRANSFER_SOURCE_STRICT_SECURITY` /
  `FASTTRANSFER_TARGET_STRICT_SECURITY` = `default`, `pqc`, `cnsa2`, `cnsa1`. Bundled drivers: ArpeMSSQL
  0.8.8, ArpePGSQL 0.5.10, ArpeOracle 0.5.2, ArpeNetezza 0.3.15, ArpeDb2 0.4.7, ArpeTeradata 0.4.2,
  ArpeMSBackup 0.9.0, ArpeOraBackup 0.4.0.
- **1.2.0**: **secret references** instead of passwords, `{secret:<store>:<path>}` in `--sourcepassword` /
  `--targetpassword` or in any key of a connection string, from the Windows Credential Manager
  (`wincred`), a KeePass database (`keepass`), secret files (`file`: systemd credentials, Docker and
  Kubernetes secrets) or environment variables (`env`); `Secrets` section of the settings file and the
  `FASTTRANSFER_SECRETS_*` variables (secrets.md). **Behaviour change**: a reference in a password option
  is refused when the same side's connection string is given. Column names holding emoji work with
  `--mapmethod Name`; log masking hardened. Bundled drivers: ArpeMSSQL 0.8.10, ArpePGSQL 0.5.11,
  ArpeOracle 0.5.3, ArpeNetezza 0.3.16, ArpeDb2 0.4.8, ArpeTeradata 0.4.3, ArpeMSBackup 0.10.0,
  ArpeOraBackup 0.4.1.
- **1.2.1**: `backup_mssql` (ArpeMSBackup 0.10.1): refused reads and **wrong rows without an error** at
  points in time fixed (accelerated database recovery, heaps); a `ts:` point stops where `STOPAT` does.
- **1.2.2**: newer drivers (ArpeMSBackup 0.11.1), OpenSSL 3.5.10; compressed log backups of a TDE
  database read; a secret in the password of a `uri=` is percent-encoded by FastTransfer (store it as it
  is). On Windows, `adbc_netezza` `verify-ca` / `verify-full` without a root certificate use the Windows
  certificate store.
- **1.2.3**: ArpeMSBackup 0.12.0: private keys in memory (`certificate_data`), a password per key.
  **Behaviour change**: a `;` in the `--sourcepassword` of an encrypted backup separates passwords.
- **1.2.4**: ArpeMSBackup 0.13.0: **rows missing or wrong with the log applied** fixed; log backups given
  by path or URL are applied (they were ignored); SAS signatures and object storage credentials masked.
- **1.3.0**: `adbc_informix` source and target (ArpeInformix 0.3.1); `CHANGES(...)` on backup sources;
  `bao` and `keyring` secret stores, KeePass `#Field`. ArpeMSBackup 1.0.0: more rows missing, or deleted
  rows back, with the log applied fixed (accelerated database recovery, heaps under row versioning);
  uncompressed TDE log backups read. ArpeOraBackup 0.6.0: compressed archived logs. **Behaviour
  changes**: a `#` in a KeePass entry name starts a field; `:` refused in a secret file name; a backup
  query the drivers cannot read is refused before the backup is opened; `adbc_oracle` on Windows without
  `ssl_root_cert` or a wallet trusts only the Windows certificate store (`SSL_CERT_FILE` / `SSL_CERT_DIR`
  no longer read); `adbc_netezza` with `char_encoding=utf8` on Latin-9 columns gives `�` (the default
  `latin9` reads them). Bundled drivers: ArpeMSSQL 0.8.12, ArpePGSQL 0.6.3, ArpeOracle 0.5.7,
  ArpeNetezza 0.4.3, ArpeDb2 0.4.11, ArpeTeradata 0.4.6, ArpeInformix 0.3.1, ArpeMSBackup 1.0.0,
  ArpeOraBackup 0.6.0.
- **1.4.0**: DuckDB 2.0; `adbc_*` and backup sources to `duckdb`, `duckdb` / `duckdbstream` to `adbc_*`;
  DuckDB to a `.duckdb` file in one statement; remote DuckDB (`quack:`); `FASTTRANSFER_DUCKDB_STORAGE_VERSION`;
  Teradata targets through staging tables (`FASTTRANSFER_TERADATA_STAGING_TABLE`), several times faster; `hanabulk`
  usable with its default settings.
  Fixed: a `DECIMAL` above 28 digits from SAP HANA was rounded without an error; a `duckdb` target lost rows with exit code 0; `TIMESTAMPTZ` shifted and `DECIMAL` above 28 digits
  cut from DuckDB to a native target; `oradirect` failed on any `TIMESTAMP` column; `--loadmode Create` from
  a Db2 query needs no user temporary table space. **Behaviour changes**: new `.duckdb` files not readable
  by DuckDB 1.x by default; `.duckdb` sources read-only; a `DECIMAL` above 28 digits from DuckDB or SAP HANA
  stops `pgsql`, `hanabulk`, `nzbulk`, `teradata`; a parallel Teradata load creates and drops `FT_staging_…` tables; `FastTransfer_Settings.json` next to the executable is now read. Bundled
  drivers: those of 1.3.0.
- **1.5.0**: `--loadmode Merge` with `--keycolumns` on every target, and the deletes of `CHANGES(..., MODE:net)`
  applied to the target; `FASTTRANSFER_MERGE_TEMP_TABLE_TYPE` / `_SCHEMA` / `_DATASPACE`; `UNION`, `INTERSECT`,
  `EXCEPT` / `MINUS` and `WITH` in the source query with `--parallelmethod None`. Fixed: `--mapmethod Name` loaded
  columns in the wrong ones without an error (`pgcopy` → `pgcopy`, `pgsql` target), failed on `mysqlbulk`,
  `oradirect`, `clickhousebulk` and `pgcopy` with some column orders, and was not taken by `teradata`; column names that
  need quotes on `orabulk` and `clickhousebulk`; generated columns of a SAP HANA target. **Behaviour change**:
  `--mapmethod Position` maps by position on `pgsql`, `oradirect` and `teradata` too. Bundled drivers: those of 1.3.0.
