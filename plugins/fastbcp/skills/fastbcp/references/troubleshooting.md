# FastBCP – Troubleshooting, pitfalls and doc inconsistencies

## First steps when a run fails

1. Re-run with `--loglevel Debug` and a recognisable `--runid`.
2. Check `--version` against the features used. `adbc_informix`, Informix through `odbc`, and the `WHERE` of
   `arpemsbackup.log_events` need 1.9; `{secret:…}` references, `ASOF(…)`, `FASTBCP_SOURCE_STRICT_SECURITY` and `FASTBCP_GEOPARQUET_VERSION` need 1.8.1; `adbc_db2` and case-insensitive values need 1.7; `backup_mssql` needs 1.5, differential backups 1.6.7, log backups (`.trn`) and paths in its `--database` 1.7.5, `adbc.arpemsbackup.restore_log` 1.7.4 and `adbc.arpemsbackup.read_mode` 1.7.3; `Physical`, `adbc_teradata`
   and `FASTBCP_TTU_PATH` need 1.4; `DBPartition`, `adbc_oracle`, `adbc_netezza`, `FASTBCP_DBPARTITION_TARGET_MODE` and
   `AZURE_STORAGE_SAS_URL` need 1.3.
3. Test the connection with a tiny query, e.g. `--query "SELECT 1 AS x"` with method `None`.
4. Treat any non-zero exit code as a failure: **1** (refused parameters, invalid `FASTBCP_*` variable, secret not
   read), **2** (unknown flag or value, invalid `--config`, failed run), **99** (no license, invalid signature,
   missing ADBC block) and **100** (expired past grace period).

## Common mistakes

| Symptom / mistake | Fix |
|---|---|
| CSV/JSON requested with an `adbc_*` connector | ADBC writes Parquet only. Use the non-ADBC type (`mssql`, `pgsql`/`pgcopy`, `oraodp`, `nzsql`; Db2: `odbc` with IBM's ODBC / CLI driver) |
| `adbc_*`, Teradata, Netezza or HANA fail on Linux ARM64 | Not supported on ARM64. Use an x64 host |
| `oledb` on Linux | OLE DB is Windows only. Use `odbc` |
| `--merge true` with an `s3://`, `gs://`, `abs://`, `abfss://` or `onelake://` target | Merge is not available for cloud targets. Use `--merge false` |
| `--merge true is not supported for .parquet output …` (also `.json`, `.xlsx`; 1.8.1+) | Remove `--merge true` (or `merge: true` in the YAML file): one file per chunk, read as one dataset (the folder, or `orders_*.parquet`). For one single file, `--parallelmethod None`. Point the next step of the pipeline to the chunks |
| `--merge true is not supported with gzip compression` | Use `--merge false`, or an uncompressed `.csv` |
| `Unknown argument found: port` | `--port` does not exist, although doc examples use it. `--server "host:port"` (SQL Server: `host,port`; ClickHouse: connections.md) |
| `Value argument t(quotes) must be followed by a value` | `--quotes true` |
| CSV with `\|` between fields and decimal commas | The program's defaults. Set `--delimiter` and `--decimalseparator` |
| `Value yes/no is not allowed for argument b(boolformat)`, `Value Lzo is not allowed …` | Listed in some docs, refused by the program: `true/false`, `t/f`, `1/0`; `Zstd`, `Snappy`, `Gzip`, `Brotli`, `Lz4`, `Lz4Raw`, `None` |
| `unknown key '…' at top level; did you mean '…'?` (1.8.1+) | The YAML `--config` holds an unknown or misplaced key, silently ignored before. Use the key suggested (list in parameters.md), and check what it changes, as it now applies |
| Login fails with `{secret:…}` as the password (1.7 and older) | No secret references before 1.8.1: the text itself is sent as the password. Upgrade, or use a shell variable |
| A run stops, naming a `{secret:…}` reference (1.8.1+) | The secret was not read; nothing was connected. `wincred`: the credential must exist for the Windows account that runs the job. `env`: exported. `file`: name and directory. `keepass`: path of the entry, key. See secrets.md |
| `--password is not used with --sourceconnectstring: the secret would not be read …` (1.8.1+) | Put the reference in the connection string: `Password={secret:…}` |
| PowerShell: the password reference is not recognised | Single quotes: `'{secret:wincred:NAME}'`. Unquoted, `{…}` is a script block |
| `DataDriven : … folder name collision(s) …, each value would overwrite the other` (1.8.1+) | Two values give the same folder (on Windows and macOS, also when only the case differs). Make them distinct in `--datadrivenquery`. Up to 1.7.5 one silently overwrote the other |
| `DataDriven` folders named with `%2F`, `%3A`, … (1.8.1+) | Expected: percent-encoded as Spark and Hive do, and decoded by the engines that read the partitions (parallelism.md, "DataDriven output layout") |
| `DataDriven` slow with many small values | Use `--paralleldegree 1` (measured: parallelism.md, "Pitfalls") |
| An export fails or returns other rows with `N'O''Brien'`, `0x4F00` or a backslash in the `--query` (1.7.5 and older) | The literal was altered when FastBCP read the query. Fixed in 1.8.1: upgrade and check those exports |
| `DBPartition Method reads the partitions of a table ==> --query and --fileinput cannot be used …` | Use `--sourceschema` and `--sourcetable` only, or another method to filter |
| Query file fails | `--fileinput` must hold exactly one query, **without a trailing `;`** |
| Tokens `{sourceschema}`/`{sourcetable}` empty or rejected | Pass `--sourceschema` and `--sourcetable`, even with `--query` |
| `-d` used for the database | `-d` is the CSV delimiter. Database is `--database` (`-I`) |
| `Timepartition` key rejected | Use the format `"(datecol, year, month)"`, with parentheses and the column first |
| `Random` gives few or unbalanced chunks | The key must be integer/bigint with at least as many distinct values as the degree. Prefer `Ntile` |
| `Random` or `RangeId` export has fewer rows than the table (1.8.x and older) | Rows with a NULL key, and with `Random` a negative key, were left out without an error. Upgrade to 1.9 (they go to the first chunk), or use `Ntile` |
| Warning that the `Random` / `RangeId` key has a fractional part (1.9+) | Both split on whole numbers, so some rows can fall in no chunk. Use an integer key, or `Ntile` |
| `Ntile` fails on MySQL (1.8.x and older) | Fixed in 1.9. Use `RangeId` or `DataDriven` on older versions |
| Oracle `Physical` finds 0 chunks and fails on a subpartitioned, index-organized, clustered or empty table (1.8.x and older) | Fixed in 1.9. On older versions use `Ntile` or `RangeId` |
| An Oracle `--query` with a table alias fails with a parallel method (1.8.x and older) | `AS` was written before the alias, which Oracle refuses. Fixed in 1.9; before, write the query without aliases or use `None` |
| A parallel export of a `--query` with `CONNECT BY`, `QUALIFY` or `WINDOW` returns other rows, or fails | The method's rewrite drops these clauses (issue #496, open in 1.9). Use `--parallelmethod None` |
| `DBPartition` runs single-threaded | The table is not partitioned, has one partition, or the source is unsupported (it falls back to `None` with a warning). `adbc_db2`: the table is not range partitioned, or the server is Db2 for i |
| `$partition…` expression broken in PowerShell | Escape `$` with a backtick inside double quotes |
| DB unreachable from Docker with `localhost` | Use `host.docker.internal` or the host IP |
| Azure 403 | Firewall, RBAC role (e.g. Storage Blob Data Contributor) or SAS permissions |
| Unexpected cloud storage cost | Interrupted multipart uploads. Add a lifecycle rule that deletes incomplete multipart uploads |
| High memory with Parquet | Lower `FASTBCP_RGSIZE` and/or `--paralleldegree` |
| ADLS / OneLake upload errors or slowness | Try `FASTBCP_CLOUD_ISBUFFERED=True` (+ `FASTBCP_TMPPATH` on a large disk) |
| Run fails although the export is fine | A database log sink in `FastBCP_Settings.json` is unreachable. Fix it or remove that sink |
| The settings file is ignored on Linux | The name is `FastBCP_Settings.json`, with a capital `S`. Rename it, or give `--settingsfile` |
| `adbc_pgsql` fails on NUMERIC `NaN` (1.3) | Add `adbc.arpepgsql.numeric_special=null` to `--sourceconnectstring` |
| NPS 7.x refuses the TLS connection with `adbc_netezza` | Add `tls_min_version=1.0` to the connection string |
| `adbc_mssql` fails on `SQL_VARIANT` (before 1.4) | Upgrade to 1.4 (ArpeMSSQL 0.7.6 reads it), use `mssql`, or cast the column in a `--query` |
| `Physical method is not supported for connection type …` | `Physical` works only on SQL Server, PostgreSQL, Oracle and Netezza connection types and on `backup_mssql` / `backup_rman`. Use `Ntile`/`RangeId`/`DataDriven` (or `DBPartition`). Not on `adbc_db2` either: `Ntile`, `RangeId`, `Random` or `DBPartition`; nor on `adbc_informix` (1.9+): `Ntile`, `RangeId`, `Random`, `DataDriven` or `Timepartition` |
| `Physical method cannot identify the source engine behind connection type 'odbc'` | Use the native connection type (`mssql`, `pgsql`, `oraodp`, `nzsql`… or `adbc_*`) |
| `With Physical (…) Method you must define source schema … and source table` | Add `--sourceschema` and `--sourcetable` (1.4 also requires them for `Physloc` and `Rowid`) |
| `Parallel method Ctid is deprecated …` warning | Replace `Ctid`/`Rowid`/`Physloc`/`NZDataSlice` with `Physical`. If a log parser treats warnings as failures, update the command, not the parser |
| `Physloc` run: one chunk does all the work (before 1.4) | Known bug with an even `--paralleldegree`. Upgrade to 1.4, or use an odd degree |
| `-C adbc_teradata does not support trusted (-A) authentication` | Give `--user` and `--password` |
| `-C adbc_db2 does not support trusted (-A) authentication: give -U and -X` (1.7+) | Give `--user` and `--password`, or a `--sourceconnectstring` |
| `-C adbc_db2 needs the database name (-I / --sourcedatabase)` (1.7+) | Add `--database` (the Db2 database name) |
| `adbc_db2` on Db2 for z/OS, on Linux ARM64, or with CSV output | Not supported: Db2 for LUW (and Db2 for i, for queries), Windows x64 / Linux x64, Parquet only. Use `odbc` with IBM's ODBC / CLI driver |
| `adbc_db2` TLS connection fails | Db2's TLS is implicit, on the server's SSL port (often `50001`), off by default: give that port and `SSL Mode=verify-full;SSL Root Cert=<ca.pem>` in `--sourceconnectstring` |
| `--connectiontype adbc_db2` refused (1.6 and older) | `adbc_db2` needs 1.7. Upgrade, or use `odbc` with IBM's driver |
| `adbc_db2`: `column … VARCHAR has CCSID 923, which this driver cannot decode` (also 850, 1252, 5348; 1.7.0) | The Db2 database uses a single-byte code page. Upgrade to 1.7.1 (ArpeDb2 0.4.4), which converts these to UTF-8. Another CCSID is still refused, naming the column |
| `adbc_db2`: `DRDA connect failed: login timed out after 30 s (adbc.arpedb2.login_timeout)` now and then, on a server that answers | The Db2 database is not activated: Db2 shuts it down when its last connection closes, and the next connection waits for it to start again. Have the DBA run `db2 activate db <name>` |
| `-C adbc_informix does not support trusted (-A) authentication: give -U and -X` / `-C adbc_informix needs the database name (-I / --sourcedatabase)` (1.9+) | Give `--user` and `--password`, and `--database` (the Informix database name) |
| `--connectiontype adbc_informix` refused (1.8.x and older) | `adbc_informix` needs 1.9. Upgrade, or use `odbc` with IBM's Db2 ODBC / CLI driver (connections.md, "Informix through odbc") |
| `adbc_informix` cannot connect | Check the port: 9088 is usually the SQLI listener (`onsoctcp`). The driver needs the **DRDA** listener (`drsoctcp` in `sqlhosts`, 9089 by convention); ask the DBA for its port, or to add one |
| `adbc_informix` TLS connection fails | Informix TLS is implicit, on a `drsocssl` listener of its own: give its port and `SSL Mode=verify-full;SSL Root Cert=<ca.pem>` in `--sourceconnectstring` |
| An Informix `INTERVAL` comes out cut (`1-02` as `1`) or fails, in a query that also reads a `CLOB`, `BLOB`, `JSON` or `BSON` column (1.9.0-rc1) | Informix cuts it in such a query; ArpeInformix 0.2.11 returned it as is. Upgrade to 1.9.0-rc2 or later (ArpeInformix 0.3.1 reads it whole), or read it as text, `TRIM(col::LVARCHAR)`, or in another query |
| An Informix query with `INTERVAL` and LOB columns runs twice as long as expected (1.9.0-rc2+) | Expected: the driver wraps the query to read the intervals whole, and the server may run it twice. Export the intervals in a query without the LOB columns if it matters |
| Informix through `odbc`: `DECIMAL` / `MONEY` multiplied by 10^scale, `Random` or `Ntile` failing, `SELECT FIRST n` refused, or a syntax error on a `--sourcetable` export (1.8.x and older) | Fixed in 1.9 (`Patch2=15`, Informix SQL, unquoted table name). On older versions add `Patch2=15` to the connection string, use `DataDriven` or `RangeId`, and a `--query`; or move to `adbc_informix` (1.9+) |
| `DATE` columns written as Parquet timestamps through `odbc` | Every ODBC source, every version (kept as is in 1.9). Cast in the reader, or use the native or `adbc_*` type |
| `arpemsbackup.log_events`: `a WHERE on arpemsbackup.log_events takes commit_time (…), action, schema_name, table_name, object_id (= or IN), joined by AND` | The driver takes only that form, and only actions it reports (deletes, truncates, drops): `action = 'INSERT'` is refused. Simplify the `WHERE`, or filter after the export |
| `--config` YAML file crashes FastBCP with a stack overflow (1.8.x and older) | A crafted YAML file; CVE-2026-142212 in YamlDotNet. Fixed in 1.9 (refused with an error). Use only trusted config files |
| SAP HANA `SMALLDECIMAL` or `DECIMAL` without precision written as whole numbers (1.8.x and older) | The decimals were lost without an error. Since 1.9 they are written as `decimal(38,18)`: upgrade and export again (a value with more than ~20 integer digits then fails; digits past the 18th decimal are lost) |
| `adbc_oracle`: ORA-12650 on a server that requires native network encryption (1.7.0 and older) | The server allows only AES-128 / AES-192 or SHA-384 / SHA-512, which the driver did not offer. Upgrade to 1.7.1 (ArpeOracle 0.4.9) |
| `adbc_oracle` token or OAuth2 logon refused after an upgrade to 1.7.1 | Since ArpeOracle 0.4.6 (bundled from 1.7.1), `auth_method=token` / `oauth2` refuse TLS that does not verify the server certificate. Use TCPS with a server certificate the client can verify |
| The `[TDS TIMING]` line of `adbc_mssql` is gone from stderr (1.7.1) | ArpeMSSQL 0.8.4 prints it only with `ARPEIO_ADBC_WRITE_TIMING=1` |
| `DECIMAL` values multiplied by 10^scale (`173665.47` → `17366547`), `odbc` + IBM's Db2 ODBC driver on a Windows with a decimal comma (1.6 and older) | Fixed in 1.7: FastBCP adds `Patch2=15` itself (the `Patch2` values given are kept, the list is logged); nothing to change in the command. Upgrade, and export those tables again. Other ODBC drivers and `adbc_db2` were not affected |
| A Db2 `--query` with `CURRENT DATE`, `CURRENT TIMESTAMP(6)` or `CURRENT DATE - 30 DAYS` fails to parse (1.6 and older) | Db2 special registers and labeled durations parse since 1.7 (`adbc_db2`, and `odbc` on a Db2 server). Upgrade |
| An Oracle `--query` with `#` or `\` returns other rows, or none, without an error (1.6 and older) | The end of the line after `#` was dropped and `\t` in a string became a tab. Fixed in 1.7 (`oraodp`, `adbc_oracle`, `odbc` on an Oracle server): upgrade and check the exports whose `--query` holds `#` or `\` |
| An Oracle export returns other rows after upgrading to 1.7 | Expected if its `--query` holds `#` (`SERIAL#`) or `\` (`'C:\temp\'`, `LIKE 'C:\temp\f1%'`): 1.7 reads it with Oracle's rules; the older result was altered |
| `Value … is not allowed for argument …` with a YAML `--config` after upgrading to 1.7 | YAML values are now checked: fix the value in the file (`parallelmethod: physycal` → `Value physycal is not allowed for argument m(parallelmethod)`). Up to 1.6 it was silently ignored and the export did nothing |
| A YAML `--config` run exports nothing, without an error (1.6 and older) | A value not in the list was silently ignored. Check each value against the docs, or upgrade to 1.7, which names it |
| A value written in another case (`MSSQL`, `ZSTD`, `physical`) on 1.6 and older | Values are case-insensitive since 1.7 only. Write the documented spelling (`mssql`, `Zstd`, `Physical`) |
| `--connectiontype hanaexport` refused | Removed in 1.7 (refused by `--connectiontype` long before). Use `hana` |
| `adbc_teradata` logon fails with `DBCHINI failed`, or on the legacy port | The TTU folder is incomplete or not versioned (`ttu/20.00`, not `ttu/`), or not found: set `FASTBCP_TTU_PATH` (Linux). Or let the server use TLS (port 443), which needs no TTU |
| `adbc_oracle` fails on TCPS / Kerberos / token logon after upgrading to 1.4 | ArpeOracle 0.4.1 verifies the server certificate, needs `krb5_forward=true` to forward the TGT, and requires TCPS for token / OAuth2 |
| A script checking `--help`'s exit code breaks after 1.4 | `--help` now exits with 0 (it was 1) |
| Exit code 99 after upgrading to 1.5, run worked before | 1.5 has no build-date trial: a license file is required. With `adbc_*` / `backup_mssql`, the file also needs an `ARPE ADBC DRIVER LICENCE` block (or set `ARPEIO_ADBC_LICENCE` / `ARPEIO_ADBC_LICENCE_FILE`) |
| `FastBCP.lic` found in an unexpected place (1.5+) | The current directory is searched before the executable's directory. Pass `--license` explicitly in scheduled jobs |
| `<method> method is not available with connection type backup_mssql` | Use `--parallelmethod None` or `Physical` |
| `backup_mssql` refuses the backup | QAT_DEFLATE compression, a file with no full backup, or an incomplete stripe set (the message names the missing stripes). Before 1.6.6: a TDE database or `WITH ENCRYPTION` too. Since 1.6.7: see the rows below, and "Upgrading from 1.6.6" in connections.md |
| An export that worked with 1.6.6 fails on a backup (1.6.7+) | A backup that could be the newest and cannot be used now fails the export. The warning after the error gives the ways out; the table is in connections.md. Fix the files first: `FASTBCP_BACKUP_RESTORE_MODE=best_effort` and `FASTBCP_BACKUP_RESTORE_POINT=full` can read older rows |
| `… holds no full database backup for set N: this differential (finished …) needs the full backup …, which is not among the files given` (1.6.7+) | Give the full backup too, in `--database` (up to 1.7.4, in the same `--server` directory) |
| `…, set N: incomplete (no end of set): the backup was interrupted or the file truncated` (1.6.7+) | Copy the file again, or wait for it. A full backup alone that only lost its end: `FASTBCP_BACKUP_RESTORE_POINT=full` reads it, `best_effort` cannot as it has no other version. Check the file first |
| `…, set N: a file, filegroup or partial backup: it does not hold the whole database` (1.6.7+) | Give a full backup. In a `WITH NOINIT` file after a full backup, `FASTBCP_BACKUP_RESTORE_POINT=full` reads as 1.6.6, `best_effort` every table from the full backup, so older rows |
| `…: not a backup` (1.6.7+) | The pattern matches another file: narrow `--database` |
| `… is locked by another process: a backup still being written?` (1.6.7+) | Wait for the end of the backup, or leave that file out of `--database` |
| `… are backups of a database and of a restored copy of it …: name the files of one` (1.6.7+) | Narrow `--database` to the files of one database |
| `no usable backup in the files given: …` (1.6.7+) | No version can be read, with any setting: give a full backup that can be used |
| `… is a complete backup on its own, but N files were given: name one backup` (1.6.6 and older, or `FASTBCP_BACKUP_RESTORE_POINT=full`) | One backup only with these. Since 1.6.7, without that variable, several backups are read at their latest version |
| `FASTBCP_BACKUP_RESTORE_MODE must be one of strict\|best_effort` / `FASTBCP_BACKUP_RESTORE_POINT must be one of latest\|full…` (1.6.7+; more values since 1.8.1) | Fix the value of the variable: the run stops at startup |
| An export reads older rows than expected (1.6.7+) | `FASTBCP_BACKUP_RESTORE_MODE=best_effort` skipped a newer backup: see the standard error output, as the FastBCP logs do not list it. Or `FASTBCP_BACKUP_RESTORE_POINT=full` is set, or the differential is not in `--database`. The logs do not name the files read: name exactly the two files to be sure |
| A `WITH NOINIT` file with differentials gives other rows after upgrading (1.6.7+) | Expected: its newest differential is now read. `FASTBCP_BACKUP_RESTORE_POINT=full` gives the last full backup, as 1.6.6 |
| `[ArpeMSBackup] …: its data cannot be read without the private key of certificate 0x…` (1.6.6+) | Encrypted or TDE backup: give the key file with `--sourceuser`. The thumbprint is the one `sys.certificates` shows on the server |
| `[ArpeMSBackup] …: the private key given does not open it: it needs the private key of certificate 0x…` | Not the right certificate. A backup `WITH ENCRYPTION` of a TDE database can need two: separate the files with `;` |
| `[ArpeMSBackup] …: the private key is protected by a password` | Give it with `--sourcepassword`. If a non-ASCII PVK password is reported as wrong, export the key with an ASCII password |
| `… holds a certificate without its private key` | `--sourceuser` names a `.cer` / `.crt` with no `.pvk`, `.pfx`, `.p12`, `.key` or `.pem` of the same name next to it |
| `page … is under the previous database encryption key` | Uncompressed backup of a TDE database taken while its key was being changed. Take it again after the change, or `WITH COMPRESSION` |
| `truncated or damaged backup` (1.6.6+) | The data of the backup ends past the end of the file: copy it again. It failed before too, later in the export |
| An export hangs on a damaged or crafted `.bak` (1.6.5 and older) | Fixed in 1.6.6: it now stops with an error |
| `Backup index not saved: …` (1.6.6+) | A warning, the export still runs, but every run indexes the backup again. Set `FASTBCP_INDEX_DIR` to a writable directory, or change the `index_dir` option if `--sourceconnectstring` sets one. In a container (user uid 10001): a new Docker named volume is owned by root, change its owner once (environment.md, "Backup sources in a container"); on Kubernetes, `securityContext.fsGroup: 10001` |
| `FASTBCP_INDEX_DIR` stops the run at startup (Windows) | The path must be fully qualified: `C:\index` or `\\server\share\index`, not `C:index` or `\index` |
| `backup_mssql` refuses the table: `json` or `vector(n, float16)` column (1.6.5+) | List the other columns in `--query`, or use `adbc_mssql` |
| `backup_mssql` with CSV output, a `WHERE` in `--query`, or credentials | Parquet only; `--query` is limited to `SELECT * \| columns FROM [schema.]table`; no `--trusted`, and `--user` / `--password` are the certificate key of an encrypted backup, not a login |
| `[ArpeMSBackup] catalog of …: catalog page (x:y) not in the backup` (1.5.0) | Fixed in 1.5.1 (ArpeMSBackup 0.1.7): the driver followed a stale pointer to the system tables. Upgrade; the backup itself is fine |
| `[ArpeMSBackup] … data id … outside the dictionaries of column …` (1.5.0) | Fixed in 1.5.1: clustered columnstore segments with a secondary dictionary (large tables, e.g. TPC-H `lineitem`). Upgrade |
| `page symbol … out of the dictionary` / `prefix longer than the anchor value` (`backup_mssql`, 1.6.8 and older) | PAGE-compressed table with many distinct values per page. Fixed in 1.7.0 (ArpeMSBackup 0.3.1): upgrade. Such tables could also read the next column wrong without an error: export them again with 1.7.0 |
| `corrupt page dictionary` (`backup_mssql`, 1.6.8 and older) | PAGE-compressed pages whose values share no common prefix (hashes, codes). Fixed in 1.7.0: upgrade. Such tables could also lose rows without an error: export them again with 1.7.0 |
| `BINXML token 0xEA is not supported` (`backup_mssql`, 1.6.8 and older) | An `xml` column typed by an XML schema collection. Read since 1.7.0, values written as SQL Server returns them: upgrade |
| `backup_mssql` `xml` text differs from SQL Server's (carriage returns, TAB / LF / CR in attribute values; 1.6.8 and older) | Since 1.7.0 written as SQL Server writes it: `&#x0D;`, and `&#x09;` / `&#x0A;` / `&#x0D;` in attribute values. Upgrade |
| `backup_mssql` export differs from the live table | Without log backups, the backup is read as its pages are: the log in the backup is not replayed, a differential taken during writes included. Since 1.7.5, add the `.trn` files to `--database` for the table at the end of the last log backup, or set `FASTBCP_APPLY_SOURCEDB_LOGS=true` for the log the `.bak` files hold. Before 1.6.7, differentials are not applied either |
| `--database "*"` gives newer rows after upgrading to 1.7.5 | The pattern also matches the `.trn` files of the directory, which are now applied. Write `"*.bak"` to read without the log |
| The log is applied although `FASTBCP_APPLY_SOURCEDB_LOGS=false` (1.7.5+) | `.trn` files in `--database` are applied whatever the variable says (with a warning). Leave them out, or set `adbc.arpemsbackup.restore_log=false` in `--sourceconnectstring` |
| `ASOF takes lsn:<lsn> or ts:<YYYY-MM-DDTHH:MM:SS[.fff]>, not '…'` (1.8.1+) | Write the point in full: `ASOF(ts:2026-12-07T10:15:00)` |
| `The query reads ASOF(…) and --sourceconnectstring sets …: give the point once` (1.8.1+) | Remove the `restore_point` option from the connection string |
| `ASOF(…)` gives rows of another time (1.8.1+) | The time is the local time of the database server, not the client's nor UTC |
| `ASOF(…)` fails on the log (1.8.1+) | Give every log backup from the full backup up to the point, with no gap. Refused: the log of a TDE database, In-Memory OLTP tables, a `BULK_LOGGED` bulk load before the point |
| An `adbc_*` connection fails with `FASTBCP_SOURCE_STRICT_SECURITY` or `TLS Profile=` set (1.8.1+) | Expected when the server does not offer the profile: there is no fallback. Enable it on the server (connections.md, "TLS profiles"), or ask the user whether another profile is allowed |
| `FASTBCP_APPLY_SOURCEDB_LOGS` stops the run at startup | Its value must be `true` or `false` (any case) |
| An export with log backups fails, naming a transaction, a bulk load or the log of a TDE database (1.7.5+) | What the log cannot replay fails the export. A transaction still open at the end of the log: give the log backup that holds its end. A `BULK_LOGGED` bulk load, the log of a TDE database, a `CREATE` / `DROP` / `ALTER` still open: read without the log (leave the `.trn` files out). An encrypted log backup: give the key of its certificate |
| `adbc.arpemsbackup.read_mode` refused (1.7.3+) | The table needs a primary key; an update of a table not under Change Data Capture, a LOB stored out of the row, `TRUNCATE` / `ALTER` / `SWITCH` and log backups that do not follow the backup read are refused by name. Use `--parallelmethod None`, log backups in files of their own, and no log applied (`restore_log=true`, `FASTBCP_APPLY_SOURCEDB_LOGS=true`) |
| `backup_mssql` clustered columnstore: wrong `char` / `varchar` values, or deleted rows back on a database with accelerated database recovery (1.7.3 and older) | Fixed in 1.7.4 (ArpeMSBackup 0.8.1): upgrade and export those tables again |
| `backup_rman`: tables missing from a backup of a 19c pluggable database (1.7.1 and older) | Fixed in 1.7.2 (ArpeOraBackup 0.4.0): upgrade |
| `<method> method is not available with connection type backup_rman` | Use `--parallelmethod None` or `Physical` |
| `backup_rman` refuses the backup | Encrypted backup set (`SET ENCRYPTION`), an incomplete multi-piece set (the message names the missing piece), a non-default block size tablespace, or a big-endian platform's backup. Up to 1.6.7, an incremental level 1 set too (`is an incremental level 1 backup`): upgrade to 1.6.8 and give the whole chain, or give the full or level 0 pieces only |
| `… its parent is not among the files given: a backup of this file with … is needed` (`backup_rman`, 1.6.8+) | An incremental backup without its level 0, or without a level in between: add the missing backups to `--database` (`"l0/*;l1/**"`, or `"**"` for every subdirectory of `--server`). `FASTBCP_BACKUP_RESTORE_MODE=best_effort` reads the version before the hole, `FASTBCP_BACKUP_RESTORE_POINT=full` the level 0 only: both give older rows |
| `Backup files: no file matches '…' in …` / `'…' is not a file or a directory in …` (`backup_rman` 1.6.8+, `backup_mssql` 1.7.5+) | An entry of `--database` matches nothing: check its spelling and the directory. Every entry must match at least one file. Up to 1.6.7, any entry with a `/` gave `no file matches`: upgrade, or name the pieces in `--server` only |
| `Backup files: … has a ';' in its path` (`backup_rman`, 1.6.8+) | `;` separates the entries: rename the file or directory |
| `Backup files : cannot list …: the backups below it, if any, are not read` (warning, 1.6.8+) | A subdirectory reached by `**` cannot be read by the account running FastBCP: grant it read access, or leave it out |
| An export that worked with 1.6.7 fails on an RMAN backup (1.6.8+) | A backup set without its last piece, or a table truncated then its tablespace backed up alone, is now refused instead of read wrong. Give the whole set; see "Upgrading from 1.6.7" in connections.md |
| `backup_rman`: a level 1 fails a table, naming a block that is not in the backup (1.6.8+) | The level 1 was taken under heavy writes: the next level 1, taken at a quieter time, reads it |
| `backup_rman` refuses the table | Partitioned / IOT / clustered / object / temporary / external table, or a LOB / `INTERVAL` / `ROWID` / `JSON` / `VECTOR` column (the message names it): export the other columns with `--query "SELECT col1, col2 FROM OWNER.TABLE"` |
| `backup_rman`: table not found | Give every piece of the backup (`--database "db_*;ctl_*"`, quoted); a table of the root or of another PDB is `CONTAINER.OWNER.TABLE` in `--query` |
| `backup_rman` export differs from the live table | An online backup is read as its blocks are (redo not applied). Since 1.6.8, the latest version the files give is read: check that the newest incremental backups are in `--database`, and that `FASTBCP_BACKUP_RESTORE_POINT=full` or `best_effort` is not set (what `best_effort` skipped goes to the standard error output). Up to 1.6.7, only the full or level 0 backup is read |
| A scheduled run on Windows is much slower than in a console (1.5.1 and older) | Windows 11 keeps programs without a window on the efficiency cores. Fixed in 1.6.0 (FastBCP asks for full speed); `FASTBCP_ECOQOS=1` restores the old behaviour |
| Dates lost their time part, or gained one, after an upgrade | The default date format changed in 1.1. Set `--dateformat` explicitly |

Parquet type mappings differ between connectors (e.g. `adbc_mssql` vs `mssql`). Check the docs'
"Datatypes Conversion" pages before switching connector on an existing pipeline:
https://fastbcp-docs.arpe.io/latest/datatypes-conversion/overview

## Inconsistencies in the docs (how this skill resolves them)

| Topic | What the docs say | Rule used here |
|---|---|---|
| `--merge` default | Parallel Parameters page says both `false` and `true`; 0.32 release notes: switched to `false` | Default `false`. Always set it explicitly |
| Merge on cloud | "Not available for cloud destinations", yet one GCS example uses `--merge "True"` | Never merge on cloud targets |
| Schema/table with parallel methods | "Mandatory" on the Source Info page, but many examples use only `--query` | Set both whenever the table is known |
| Short flags | Some pages use `-d` for database, `-Q` for query, `-f` for settings file | Generate long flags only |
| `Rowid` vs `RowId` | Both spellings in examples | Use `Rowid` |
| Flag aliases | `--method`, `--degree`, `--licence` in some examples | Use `--parallelmethod`, `--paralleldegree`, `--license` |
| `--port` | Used in many examples, absent from the parameter page | Refused by the program: `host:port` in `--server` |
| `--quotes` | Shown as a switch | Takes a value: `--quotes true` |
| `--delimiter` and `--decimalseparator` defaults | `,` and `.` | The program uses a pipe and `,`: always set both for CSV |
| `yes/no`, `y/n`, `Lzo`, `.bin` | Listed as allowed | Refused: see outputs.md |
| Settings file name | `FastBCP_settings.json` or `FastBCP_Settings.json` | `FastBCP_Settings.json`, the name the program looks for |
| Connection types `nzoledb`, `nzcopy` | In examples / release notes, not in the connection type table | Use only if the user asks for them; mention they are not in the main table |
| `hanaexport` | Shown in older docs' examples; the 1.7 release notes say it was refused by `--connectiontype` for a long time, and remove it | Never generate it: use `hana` |
| Line continuation | A few Linux snippets mix `` ` `` and `\` | bash: `\`; PowerShell: `` ` `` |
| `Physical` + `--query` on `backup_mssql` | The Physical method says a `--query` may add a simple `WHERE`; the `backup_mssql` pages limit it to `SELECT … FROM [schema.]table` with no filter | No filter with `backup_mssql` |
| `backup_mssql` example on the Connection Parameters page | `./FastBCP` with a Windows path (`D:\Backups\MSSQL`) | Match the executable and path style to the OS |

## Version notes

- **0.32**: `--merge` default switched from `true` to `false`; `.csv.gz` output added.
- **1.1**: default `--dateformat` became `yyyy-MM-dd HH:mm:sszzz` (was `yyyy-MM-dd`); more
  `--boolformat` values.
- **1.2**: `odbc` + `--dsn` now honours `--user`/`--password` (before, it fell back to integrated
  auth); `adbc_mssql` supports up to 1024 columns (was < 256).
- **1.3**: `DBPartition` + `FASTBCP_DBPARTITION_TARGET_MODE`; `adbc_oracle`, `adbc_netezza`; ADBC used
  end to end (metadata + data); Oracle ADBC encryption negotiation; **Ntile could lose rows before 1.3**
  (last bucket upper bound), so re-check older Ntile exports; `adbc_mssql` named instances now
  resolved through SQL Server Browser; NZDataSlice uses a shared work queue.
- **1.4**: `Physical` parallel method (deprecates `Ctid`, `Rowid`, `Physloc`, `NZDataSlice`, removed in
  2.0); `adbc_teradata` + `FASTBCP_TTU_PATH`; `Physloc`/`Rowid` require `--sourceschema`/`--sourcetable`;
  `Physloc` fixed for even degrees (1.6–2.6× faster) and clustered columnstore; **`Ntile` could drop rows
  with sub-millisecond timestamp keys before 1.4**, and a source `WHERE` with `OR` could export extra rows
  with any parallel method, so compare row counts of older exports; `Timepartition` exports `NULL` dates
  to `<col>=NULL`, no more week duplicates, biggest periods first; `--help` exits with 0; ArpeOracle 0.4.1
  stricter security defaults; `adbc_mssql` reads `sql_variant` and SQL Server 2025 `JSON`.
- **1.5**: `backup_mssql` (SQL Server `.bak` files without restore, ArpeMSBackup 0.1.6) and the `Pages`
  strategy behind `Physical`; a license file always required (no build-date trial, no embedded ADBC trial
  token), `FastBCP.lic` looked up in the current directory first, multi-block license files, ADBC license
  forwarded inline, exit codes 99 / 100; ArpeMSSQL 0.7.8 (connections spaced 50 ms, faster 4-way reads),
  ArpeOracle 0.4.3, ArpeTeradata 0.3.5 (`uri` / `connection_string`).
- **1.5.1**: ArpeMSBackup 0.1.7, two `backup_mssql` fixes: backups whose system tables have a stale
  first-page pointer (`catalog page (x:y) not in the backup`), and clustered columnstore tables with
  secondary dictionaries (`data id … outside the dictionaries`). No option or behaviour change.
- **1.6.0**: `backup_rman` (Oracle RMAN backup sets without restore or Oracle, ArpeOraBackup 0.1.0,
  AdbcFileExport 0.5.6): uncompressed and BASIC / LOW / MEDIUM / HIGH compressed, Oracle 19c, 21c, 23ai,
  26ai; `Physical` resolves to `Pages`. On Windows, FastBCP opts out of the efficiency cores at start
  (`FASTBCP_ECOQOS=1` keeps the Windows policy). Large striped SQL Server backups ready in seconds.
- **1.6.1**: `backup_rman` refuses incremental level 1 sets. **1.6.0 read them as full backups, with no error
  and only the changed rows**: export such tables again from the full or level 0 backup.
- **1.6.2**: `datetime2(7)` and `datetimeoffset(7)` as microseconds by default, so the whole SQL Server date
  range is exported (`backup_mssql`, `adbc_mssql`); `backup_mssql` columnstore and accented path fixes.
- **1.6.3**: `backup_mssql` exports up to 2.8× faster, backups opened again in milliseconds, columnstore fixes.
- **1.6.4**: `backup_rman` backups opened again in milliseconds; **`LONG` / `LONG RAW` values longer than a block
  and `TIMESTAMP WITH LOCAL TIME ZONE` values came out wrong from 1.6.0 to 1.6.3**: export them again. Exact
  unsigned 64-bit integers from HFSQL (OLE DB) and MySQL.
- **1.6.5**: `backup_mssql` writes the same Parquet as `adbc_mssql` (`geography`, `geometry`, `vector`,
  `time(7)`, `sql_variant` change: check the pipelines reading them); far less memory on wide clustered
  columnstore tables; `json` and `vector(n, float16)` refused; `FASTBCP_UID_STRING_CASING` applies.
- **1.9.0** (1.9.0-rc1 and rc2 on 2026-12-22): **`adbc_informix`**, IBM Informix 12.10 / 14.10 / 15 through the embedded
  ArpeInformix driver, no client; Informix through `odbc` gets `Patch2=15` and Informix SQL; `SELECT [SKIP n] [FIRST n |
  LIMIT n]` parses. Fixed, **without an error before**: `Random` / `RangeId` left out NULL keys (and `Random` negative
  keys); HANA `SMALLDECIMAL` and `DECIMAL` without precision lost their decimals (now `decimal(38,18)`); Informix
  `DECIMAL` × 10^scale through `odbc` on a decimal-comma Windows. Also: a warning for a fractional `Random` / `RangeId`
  key; `Ntile` on MySQL; Oracle aliases in a parallel `--query`; Oracle `Physical` on subpartitioned, index-organized,
  clustered and empty tables; `arpemsbackup.log_events` with a `WHERE` and `log_events_summary`, compressed TDE log
  backups and log replay fixes (ArpeMSBackup 0.13.0); YamlDotNet CVE-2026-142212 (crafted `--config`). One OpenSSL
  (3.5.10) and one mimalloc shared by the drivers. Drivers: ArpeMSSQL 0.8.11, ArpePGSQL 0.6.2, ArpeOracle 0.5.5,
  ArpeNetezza 0.4.2, ArpeTeradata 0.4.5, ArpeDb2 0.4.10, ArpeInformix 0.3.1 (0.2.11 in rc1), ArpeMSBackup 0.13.0,
  ArpeOraBackup 0.4.2. Known: `odbc` writes `DATE` as timestamps; parallel methods drop `CONNECT BY` / `QUALIFY` /
  `WINDOW` (#496).
- **1.8.2**: release candidates only (`v1.8.2-rc1`, `rc2`), never final; their content is in 1.9.0.
- **1.8.1** (no 1.7.6 or 1.8.0 release): passwords as `{secret:…}` references; `ASOF(…)`, a table of a SQL Server backup
  at a point in time; TLS profiles of the `adbc_*` types (`FASTBCP_SOURCE_STRICT_SECURITY`); GeoParquet 2.0 as an option.
  **Breaking: `--merge true` refused for Parquet, JSON and XLSX; an unknown key of a YAML `--config` stops the run;
  `DataDriven` folder names percent-encoded.** Fixed: **literals of a `--query` altered (`N'O''Brien'`, `0x4F00`,
  backslashes), and `DataDriven` values sharing a folder overwriting each other**: check those exports. Passwords in
  a `uri=` masked in the logs. Drivers: ArpeMSSQL 0.8.10, ArpePGSQL 0.6.0, ArpeOracle 0.5.4, ArpeNetezza 0.4.0,
  ArpeTeradata 0.4.4, ArpeDb2 0.4.9, ArpeMSBackup 0.10.1, ArpeOraBackup 0.4.1.
- **1.7.5**: `backup_mssql` applies the log backups (`.trn`) named in `--database`: the table as it is at the end of the
  last one (**`--database "*"` now also applies the `.trn` files it matches**: `"*.bak"` reads without the log);
  `FASTBCP_APPLY_SOURCEDB_LOGS` applies the log the `.bak` files hold; its `--database` takes paths and `**` as
  `backup_rman`, each entry must match a file. Doc Wizard: log backups in `--database`.
- **1.7.4**: `backup_mssql` (ArpeMSBackup 0.8.1): the table at the end of the log with
  `adbc.arpemsbackup.restore_log=true` in `--sourceconnectstring`. Fixed: **a `char` / `varchar` column of a clustered
  columnstore could read wrong values, and deleted rows of a columnstore could come back on a database with accelerated
  database recovery**: export those tables again.
- **1.7.3**: `backup_mssql` (ArpeMSBackup 0.8.0): the changes of a table read from the log backups,
  `adbc.arpemsbackup.read_mode` = `changes`, `net_changes` or `deletes`; compressed full backups open faster.
- **1.7.2**: `backup_rman` (ArpeOraBackup 0.4.0): compressed backups open faster (14.1 s against 47.8 s, 15M rows);
  fixed: some tables could be missing from a backup of a 19c pluggable database. The first export from each RMAN
  backup after the upgrade reads its structure once more.
- **1.7.1**: FastBCP's own code unchanged; every ADBC driver updated. `backup_mssql` (ArpeMSBackup 0.5.0): a
  compressed backup indexed in one pass with unbuffered reads (`ARPEMSBACKUP_DIRECT_IO=0` goes back to the file
  cache), data read faster, an index saved by 1.7.0 still reused. `adbc_mssql` (ArpeMSSQL 0.8.4): full server
  version in the log, `[TDS TIMING]` on stderr only with `ARPEIO_ADBC_WRITE_TIMING=1`, a refused logon reported as an
  authentication error. `adbc_oracle` (ArpeOracle 0.4.9): AES-128 / AES-192 and SHA-384 / SHA-512 negotiated (no
  more ORA-12650 against a server restricted to them), a `NUMBER` holding infinity no longer fails the query;
  **behaviour change: `auth_method=token` / `oauth2` refuse TLS that does not verify the server certificate**.
  `adbc_db2` (ArpeDb2 0.4.4): databases with a single-byte code page (ISO-8859-15, 850, windows-1252) read.
  `adbc_netezza` metadata step (Adbc.AdoNet 0.1.2): a `timestamp` / `date` outside the range of `DateTime` throws an
  `OverflowException` naming the value instead of wrapping round. ArpePGSQL 0.5.6, ArpeNetezza 0.3.12, ArpeTeradata
  0.3.8: warnings can be collected through ADBC options (default unchanged: stderr). Drivers: ArpeMSSQL 0.8.4,
  ArpePGSQL 0.5.6, ArpeOracle 0.4.9, ArpeNetezza 0.3.12, ArpeTeradata 0.3.8, ArpeDb2 0.4.4, ArpeMSBackup 0.5.0,
  ArpeOraBackup 0.3.1.
- **1.7.0**: `adbc_db2` (IBM Db2 to Parquet through the embedded ArpeDb2 driver, no IBM client; Db2 for LUW, Db2
  for i for queries) and `DBPartition` on Db2 for LUW range-partitioned tables; Db2 and Oracle SQL rules when
  FastBCP reads `--query` (**an Oracle `--query` with `#` or `\` could return other rows, or none, up to 1.6**:
  check those exports); `odbc` + IBM's Db2 ODBC driver: **`DECIMAL` values multiplied by 10^scale on a Windows
  with a decimal comma up to 1.6**, fixed (`Patch2=15` added); `backup_mssql` reads PAGE-compressed tables with
  large page dictionaries and typed `xml`, and escapes `xml` as SQL Server (**such PAGE-compressed tables could read
  a column wrong or lose rows up to 1.6.8**); values of `--connectiontype`, `--parallelmethod`,
  `--parquetcompression`, `--boolformat`, `--loglevel`, `--applicationintent` case-insensitive; **YAML values
  checked: a wrong value now fails** (`Value … is not allowed for argument …`) instead of exporting nothing;
  `hanaexport` removed. Drivers: ArpeMSSQL 0.8.0, ArpePGSQL 0.5.2, ArpeOracle 0.4.5, ArpeNetezza 0.3.9,
  ArpeTeradata 0.3.6, ArpeDb2 0.4.0 (new), ArpeMSBackup 0.3.1, ArpeOraBackup 0.3.1.
- **1.6.8**: `backup_rman` reads incremental backups, levels 0 to 4, differential and cumulative: the latest version
  of each datafile from a level 0 and the incremental backups on it (ArpeOraBackup 0.3.1). `--database` takes paths,
  relative to `--server` or absolute, and `**` for any number of subdirectories; each entry must match a file.
  `FASTBCP_BACKUP_RESTORE_POINT` / `FASTBCP_BACKUP_RESTORE_MODE` apply to `backup_rman`. **A level 0 and its
  incremental backups now read fresher rows, and a set without its last piece, read short before, now fails**: see
  "Upgrading from 1.6.7" in connections.md. Also fixed: a column added with a `DEFAULT` read `NULL` on older rows;
  archived log pieces in the directory, more than 64 pieces and `COPIES 2` are read.
- **1.6.7**: `backup_mssql` reads the latest version from full and differential backups (ArpeMSBackup 0.2.0);
  `FASTBCP_BACKUP_RESTORE_POINT`, `FASTBCP_BACKUP_RESTORE_MODE`. **A backup that could be the newest and cannot be
  used now fails the export, and a `WITH NOINIT` file with differentials reads fresher rows**: see "Upgrading from
  1.6.6" in connections.md. Fixed: the end of some compressed backups was lost without an error, on about 2 % of
  the backups tried (no page lost on 168 test backups); a file or partial backup taken for a full backup. Each
  backup reads its structure once more on the first export.
- **1.6.6**: `backup_mssql` reads encrypted and TDE backups with the certificate's private key (`--sourceuser`,
  `--sourcepassword`, ArpeMSBackup 0.1.17); a damaged `.bak` no longer hangs; `FASTBCP_INDEX_DIR` and a warning
  when the index of a backup cannot be saved (ArpeOraBackup 0.1.3).
