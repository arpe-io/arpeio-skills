# FastTransfer – Connections

## Source connection types (`--sourceconnectiontype`)

| Value | Source |
|---|---|
| `mssql` | SQL Server (.NET SqlClient) |
| `msoledbsql` | SQL Server through OLE DB (Windows) |
| `pgsql` | PostgreSQL (.NET Npgsql) |
| `pgcopy` | PostgreSQL using COPY (fastest; enables binary copy when the target is also `pgcopy`) |
| `mysql` | MySQL / MariaDB |
| `oraodp` | Oracle (ODP.NET) |
| `hana` | SAP HANA |
| `teradata` | Teradata |
| `nzsql` | Netezza (native .NET driver) |
| `nzbulk` | Netezza copy (marked work in progress: prefer `nzsql`) |
| `nzoledb` | Netezza through OLE DB (Windows) |
| `clickhouse` | ClickHouse |
| `duckdb` | DuckDB (database file, or `:memory:`) |
| `duckdbstream` | DuckDB in streaming mode (lower memory). **Use it for CSV / Parquet / JSON files** |
| `odbc` | Any ODBC source (DSN or connection string; driver must be installed) |
| `oledb` | Any OLE DB source (Windows; needs `--sourceprovider`) |
| `adbc_mssql`, `adbc_pgsql`, `adbc_oracle`, `adbc_netezza`, `adbc_db2`, `adbc_teradata` (1.0+), `adbc_informix` (1.3+) | Bundled Arpe ADBC drivers, see "ADBC connection types" below. Only with an `adbc_*` target, or `duckdb` (1.4+) |
| `backup_mssql` (1.1+) | SQL Server full and differential backup files (`.bak`), and log backups (`.trn`, applied from 1.1.6), read without restoring them and without SQL Server (bundled ArpeMSBackup driver). See "Backup sources" below. Only with an `adbc_*` target, or `duckdb` (1.4+) |
| `backup_rman` (1.1+) | Oracle RMAN backup sets (full, level 0, incremental level 1 to 4), read without restoring them and without Oracle (bundled ArpeOraBackup driver). See "Backup sources" below. Only with an `adbc_*` target, or `duckdb` (1.4+) |

Older docs list `nzcopy` ("Netezza copy, WIP"): the CLI does not accept it; the value is `nzbulk`.

Embedded drivers (nothing to install): ClickHouse, DuckDB, SQL Server, MySQL, Netezza, Oracle,
PostgreSQL, SAP HANA, Teradata, since 1.0 the ADBC drivers (Db2 included), and since 1.1 the two backup
drivers. Any other database
(e.g. Sybase) goes through `odbc` / `oledb`.

## Target connection types (`--targetconnectiontype`)

| Value | Target | Notes |
|---|---|---|
| `msbulk` | SQL Server | SQL Server BulkCopy |
| `pgcopy` | PostgreSQL | COPY: binary if the source is `pgcopy`, text (CSV) otherwise |
| `pgsql` | PostgreSQL | Native driver (INSERT … UNNEST) |
| `orabulk` | Oracle | Oracle BulkCopy |
| `oradirect` | Oracle | Oracle Direct |
| `mysqlbulk` | MySQL / MariaDB | MySQL BulkCopy |
| `clickhousebulk` | ClickHouse | ClickHouse BulkCopy |
| `hanabulk` | SAP HANA | |
| `teradata` | Teradata | |
| `nzbulk` | Netezza | Netezza BulkCopy |
| `duckdb` | DuckDB | `--targetserver` is the `.duckdb` file path (created if missing), or `quack:host[:port]` (1.4+), see "DuckDB" below |
| `adbc_mssql`, `adbc_pgsql`, `adbc_oracle`, `adbc_netezza`, `adbc_db2`, `adbc_teradata` (1.0+), `adbc_informix` (1.3+) | SQL Server, PostgreSQL, Oracle, Netezza, Db2 for LUW, Teradata, Informix | Only with an `adbc_*` source |

The target table must already exist, unless `--loadmode Create` is used (1.1+, see
[parameters.md](parameters.md)). Before 1.1, FastTransfer does not create tables.

## Source connection flags

| Flag | Notes |
|---|---|
| `--sourceconnectiontype` | See table above |
| `--sourceserver` | `host`, `host:port`, `host,port`, `host\instance`, Oracle Easy Connect `host:1521/service`, Oracle TNS alias, DuckDB file path or `:memory:`. SQL Server: see "SQL Server server names" below. `backup_*`: the directory of the backup files |
| `--sourcedatabase` | Database name. Oracle: service/PDB name (e.g. `ORCLPDB`). `backup_*`: the backup file names or patterns, `;` separated |
| `--sourcetrusted` | Integrated auth (Windows / Kerberos). Not combinable with `--sourceuser`/`--sourcepassword` |
| `--sourceuser` | `backup_mssql`: the private key file of the certificate of an encrypted backup |
| `--sourcepassword` | Masked in logs. 1.2+: a secret reference `'{secret:<store>:<path>}'` (secrets.md). `backup_mssql`: the password of that key file |
| `--sourceconnectstring` | Full connection string, in double quotes. Overrides server/user/password/trusted/DSN/provider. 1.2+: any key's whole value can be a secret reference, and a reference in `--sourcepassword` is then refused |
| `--sourcedsn` | ODBC DSN (`odbc`), unless `--sourceconnectstring` is used |
| `--sourceprovider` | OLE DB provider for `oledb`, e.g. `MSOLEDBSQL`, `NZOLEDB` |

## Target connection flags

| Flag | Notes |
|---|---|
| `--targetconnectiontype` | See table above |
| `--targetserver` | Same formats as `--sourceserver`; for `duckdb`, the database file path |
| `--targetdatabase` | Database name (Oracle: service/PDB name) |
| `--targettrusted` | Integrated auth. Not combinable with `--targetuser`/`--targetpassword` |
| `--targetuser` | |
| `--targetpassword` | Masked in logs. 1.2+: a secret reference `'{secret:<store>:<path>}'` (secrets.md) |
| `--targetconnectstring` | Full connection string, overrides the other target connection flags. 1.2+: any key's whole value can be a secret reference, and a reference in `--targetpassword` is then refused |
| `--targetschema` | **Mandatory** |
| `--targettable` | **Mandatory** |

## SQL Server server names

For `mssql`, `msoledbsql`, `msbulk`, `adbc_mssql`, and `oledb` with a SQL Server provider,
`--sourceserver` / `--targetserver` take `host`, `host:port`, `host,port`, `host\INSTANCE` or
`host\INSTANCE,port`. `host` is a name, an IPv4 address or a bracketed IPv6 address (`[::1]:1433`).

- `host:port` is accepted by the native types since 1.1. On 1.0 and older, write `host,port` with them.
- `host\INSTANCE:port` and the `tcp:` prefix are refused before any connection (1.1+), with the form to
  use in the message: write `host\INSTANCE,port`, and drop `tcp:`.
- These rules apply to the server flags only: a `--sourceconnectstring` / `--targetconnectstring` is
  used as it is.

## ADBC connection types (1.0+)

The `adbc_*` types use the Arpe ADBC drivers **bundled** with FastTransfer (nothing to install). The data
travels as Arrow batches from one driver to the other, so **ADBC is needed on both ends**: an `adbc_*`
source with an `adbc_*` target, any two of the seven. From 1.4, one end can be DuckDB instead: `adbc_*` to
`duckdb`, `duckdb` / `duckdbstream` to `adbc_*`. Windows x64 and Linux x64 only.

| Type | Database | Default port | Source | Target |
|---|---|---|---|---|
| `adbc_mssql` | SQL Server | 1433 | ✓ | ✓ |
| `adbc_pgsql` | PostgreSQL | 5432 | ✓ | ✓ |
| `adbc_oracle` | Oracle | 1521 | ✓ | ✓ |
| `adbc_netezza` | Netezza | 5480 | ✓ | ✓ |
| `adbc_db2` | Db2 for LUW | 50000 | ✓ | ✓ |
| `adbc_teradata` | Teradata | 1025 | ✓ | ✓ |
| `adbc_informix` (1.3+) | IBM Informix 12.10, 14.10, 15 | 9089 | ✓ | ✓ |

### With the usual flags (preferred)

Same flags as the native types: `--sourceserver`, `--sourcedatabase`, `--sourceuser` /
`--sourcepassword` or `--sourcetrusted`, and their target twins.

- `--sourceserver` / `--targetserver`: `host`, `host:port` or `host,port`. SQL Server: a named instance
  `host\INSTANCE`. Oracle: `host[:port]/service` or a TNS alias (`--sourcedatabase` is then the service
  name).
- `--sourcetrusted` / `--targettrusted`: integrated authentication. Windows SSPI or Kerberos for SQL
  Server and PostgreSQL; Kerberos for Oracle, Db2 and Teradata. **Not available for Netezza and Informix.**
- The session is named `FastTransfer` on the server (not for Teradata), and a SQL Server source connects
  with `ApplicationIntent=ReadOnly`, as with the native types.

### With a connection string

`--sourceconnectstring` / `--targetconnectstring` take the **driver's own vocabulary**, not an ADO.NET
string:

```
uri=sqlserver://user:password@host:1433/?database=tpch
uri=postgresql://user:password@host:5432/tpch
uri=oracle://user:password@host:1521/orclpdb1
uri=netezza://user:password@host:5480/system
uri=db2://user:password@host:50000/TPCH
uri=teradata://user:password@host/SALES
uri=informix://user:password@host:9089/stores
```

- Driver options go next to `uri=`, separated by `;`, e.g.
  `uri=sqlserver://host/?database=tpch;adbc.arpemssql.trusted=true` for integrated authentication.
- SqlClient keywords such as `Trusted_Connection=Yes` or `Data Source=` are not understood
  (`Unknown database option`).
- Special characters of a password must be percent-encoded in a `uri=` (`@` → `%40`, `:` → `%3A`,
  `/` → `%2F`). Prefer the usual flags when the password comes from a shell variable.
- `Driver=` is optional: without it, FastTransfer uses the driver it bundles for the connection type.
- `arpemssql.bulk_*` options (`arpemssql.bulk_tablock`, `arpemssql.bulk_parallel`…) in an `adbc_mssql`
  target string reach the load and win over FastTransfer's own choice (below).

### Informix (`adbc_informix`, 1.3+)

No Informix client to install. Before building a command, check:

- **The port is the server's DRDA listener** (`drsoctcp`, `9089` by convention), not the SQLI one
  (`onsoctcp`, `9088`). The DBA may have to add it (docs: examples/informix).
- `--sourcedatabase` / `--targetdatabase` is required; user and password only; names are usually
  lowercase (`orders`).
- **A database that is not ANSI-mode cuts a text longer than its column, without an error**, and lengths
  are in bytes. A table made by `--loadmode Create` counts 4 bytes per character; size the columns of a
  table you create in bytes.
- A parallel load commits every 10,000 rows per stream, so that the streams do not fill the logical log
  (error -458): `adbc.arpeinformix.ingest.commit_interval_rows` in `--targetconnectstring` changes it.
  Rows already committed stay if the load fails. It loads faster into a table fragmented by round robin.
- In a database **without transaction logging nothing is rolled back**: rows written before a failure
  stay (`SELECT name, is_logging FROM sysmaster:sysdatabases`).
- `--query` does not take Informix-only syntax (`1 UNITS DAY`, `DATETIME YEAR TO DAY`): put it in a view.
- `DATETIME` holds at most 5 fraction digits: the sixth digit of a microsecond is cut.
- TLS is off by default, and the password then crosses the network in clear text. TLS uses a listener of
  its own (`drsocssl`): `uri=informix://user:{secret:env:IFX_PWD}@host:9090/stores?sslmode=verify-full&sslrootcert=/path/ca.pem`.

### Licence

The drivers need an **ARPE ADBC DRIVER** licence block, in addition to the FastTransfer one.

- When the `--license` file holds that block next to the `FASTTRANSFER` one (one file, blocks in any
  order), FastTransfer hands it to the drivers: nothing else to set.
- A licence given to the driver directly takes precedence: `License=<file>` in the connection string, or
  the `ARPEIO_ADBC_LICENCE_FILE` environment variable.
- With no ADBC block anywhere, an `adbc_*` run stops with exit code 99.

### Target table and names

- The target table must exist, as for the native targets, unless `--loadmode Create` is used (1.1+).
- `--targetschema` and `--targettable` are used **exactly as typed** (quoted identifiers): they must
  match the stored names, case included: `ORDERS` on Oracle, Db2 and Teradata, `orders` on PostgreSQL
  and Informix, unless the table was created with quoted names in another case.
- A name that is not found stops the run before anything is truncated or loaded.

### What differs from the native types

| Topic | With `adbc_*` |
|---|---|
| Mixing with a native type | Refused before anything runs (so `--loadmode Truncate` empties nothing) |
| `--useworktables` | Refused with an ADBC target: the parallel streams load the target table directly (`adbc_teradata` since 1.4: through staging tables, see `FASTTRANSFER_TERADATA_STAGING_TABLE` in environment.md) |
| `--batchsize` | No effect (a warning says so): the drivers size their own batches |
| `--mapmethod Name` | Works; target columns with no source column stay NULL. A source column that has the name of a computed column of the target is refused: leave it out of the query |
| `--loadmode Merge` (1.5+) | Works, with every parallel method: a staging table of its own, see parameters.md |
| Parallel methods | All of them. `Physical` for `adbc_pgsql`, `adbc_oracle`, `adbc_mssql`, `adbc_netezza`; `DBPartition` for `adbc_mssql`, `adbc_pgsql`, `adbc_oracle`, `adbc_teradata`, `adbc_db2` (see parallelism.md). Informix (1.3+): neither `Physical` (refused) nor `DBPartition` (falls back to `None`) |
| Parallel load into `adbc_mssql` | A target with a clustered index (rowstore or columnstore) is loaded without TABLOCK so the streams run together; a heap keeps TABLOCK. A heap with a nonclustered index loads one stream at a time |
| Connection retry | A connection that cannot be made is tried again, up to 4 times over 10 seconds; a refused logon is not retried |
| Timeout | None by default. `FASTTRANSFER_LOADSTEPTIMEOUT_MINUTES`, when set, becomes the drivers' timeout on both ends; a timeout already in the connection string is kept |
| TLS (`adbc_pgsql`, `adbc_netezza`) | Negotiated by default. `FASTTRANSFER_ADBC_SSLMODE` (1.1+) sets the drivers' `sslmode`, see below |
| Parallel load into `adbc_db2` (1.1+) | Each stream commits every 50,000 rows. An `adbc.arpedb2.ingest.commit_interval_rows` already in the connection string is kept |
| `adbc_db2` load request size (1.1.1+) | ArpeDb2 0.4.4 sends up to 32,767 rows per request (`adbc.arpedb2.bulk.chunk_rows`, 1,000 before), so the driver's 1 MiB request limit sets the size: about 25% faster ingest. `adbc.arpedb2.bulk.chunk_rows=1000` in the connection string restores the previous size |
| `adbc_db2` database code page (1.1.1+) | A Db2 LUW database created with a single-byte code set is read and written: CCSID 923 (ISO-8859-15), 850, 1252 and 5348, converted to and from UTF-8 (ArpeDb2 0.4.4). 1.1.0 refuses it: *column … VARCHAR has CCSID 923, which this driver cannot decode*. Any other non-Unicode CCSID is still refused, naming the column |
| Oracle server warnings (1.1.1+) | ArpeOracle 0.4.9 reports the warnings the server sends (password in its grace period ORA-28002, `CREATE` compiled with errors ORA-24344…); they appear in FastTransfer's log like the other driver messages |
| Driver messages | In FastTransfer's log (all sinks), labelled with the connection type, e.g. `WARN adbc_db2 driver: …`; a repeated message goes to Debug. `arpeio.adbc.warnings_to_stderr=true` in the connection string also prints the raw output on stderr |

### TLS for PostgreSQL and Netezza (1.1+)

`adbc_pgsql` and `adbc_netezza` negotiate TLS by default, which fails against a Netezza server without
TLS or with an old TLS version only. The environment variable `FASTTRANSFER_ADBC_SSLMODE` sets the
drivers' `sslmode`: `disable`, `prefer`, `require`, `verify-ca` or `verify-full` (case-insensitive).

- It applies to both ends, with the usual flags and with connection strings alike, and to every
  connection of the run (parallel streams included).
- Any other value stops the run before it connects.
- An `sslmode` already in the connection string is kept (`adbc.arpenz.sslmode=`,
  `adbc.arpepgsql.sslmode=`, or `?sslmode=` in the `uri=`). On 1.0, the connection string is the only
  place to set it.
- It does not apply to `adbc_mssql` (always encrypted, server certificate trusted) nor to `adbc_oracle`
  (`adbc.arpeoracle.encryption` / `data_integrity`).

```powershell
$env:FASTTRANSFER_ADBC_SSLMODE = "disable"     # e.g. a Netezza server without TLS
```

### TLS profiles, post-quantum included (1.1.6+)

`FASTTRANSFER_SOURCE_STRICT_SECURITY` / `FASTTRANSFER_TARGET_STRICT_SECURITY` make the drivers of that end
enforce a TLS profile, on every `adbc_*` type. A strict profile fails the connection rather than fall
back to weaker algorithms.

| Profile | Enforced |
|---|---|
| `default` | Nothing: the driver's usual negotiation |
| `pqc` | TLS 1.3 with hybrid post-quantum ML-KEM key exchange only |
| `cnsa2` | TLS 1.3, ML-KEM-1024, AES-256 (CNSA 2.0) |
| `cnsa1` | TLS 1.2 or 1.3, P-384, AES-256-GCM (CNSA 1.0) |

- A profile in the connection string wins: `tls_profile=pqc` (or `TLS Profile=`, `TlsProfile=`) in
  `--sourceconnectstring` / `--targetconnectstring`, or `?tls_profile=pqc` in the `uri=`. Two different
  profiles for one end stop the run.
- Neither set: the host-wide `ARPEIO_ADBC_TLS_PROFILE` applies when set; an explicit `default` overrides it.
- An invalid value stops the run before it connects; on a native type the variable is ignored with a warning.
- **Encryption is not authentication.** On `adbc_mssql`, `pqc` and `cnsa2` use TDS 8.0 strict encryption
  (SQL Server 2022+, Azure SQL, Fabric), which verifies the server certificate (a private CA goes in
  `adbc.arpemssql.tls_ca_file`). On the other types a profile restricts the algorithms but does not verify
  the server: add the driver's verifying mode, e.g. `FASTTRANSFER_ADBC_SSLMODE=verify-full` for
  `adbc_pgsql` / `adbc_netezza`.

```bash
export FASTTRANSFER_SOURCE_STRICT_SECURITY=pqc
export FASTTRANSFER_TARGET_STRICT_SECURITY=cnsa1
```

### Data types

The values travel as Arrow data, which differs from the native types in a few places:

- SQL Server `datetimeoffset`, Oracle `TIMESTAMP WITH TIME ZONE` and Teradata time zone offsets arrive as
  the same instant in UTC (offset `+00:00`).
- SQL Server `time(7)` and `datetime2(7)` are cut to microseconds unless
  `adbc.arpemssql.timestamp_precision=nanosecond` is set (dates between 1677 and 2262 only).
- A PostgreSQL target converts a value whose type differs from its column (an Oracle `NUMBER` into
  `bigint`, text into `integer` or `date`). A value that does not fit (`3000000000` into `integer`) stops
  the load with an error naming the column and row. Decimals are rounded to the column's scale. Text
  into a non-text column makes that load a text-format `COPY`, slower than the binary one.
- PostgreSQL `infinity` / `-infinity` dates and timestamps are copied exactly between two `adbc_pgsql`
  ends. Towards another database the load stops with an error naming the column: map them in the source
  query, e.g. `NULLIF(valid_to, 'infinity')`. A distribution key holding `infinity` cannot be used with
  `Ntile`, `DataDriven` or `Timepartition`.

## Backup sources (`backup_mssql`, `backup_rman`, 1.1+)

FastTransfer reads a table straight from backup files, without restoring them and without a running
SQL Server or Oracle instance. The drivers (ArpeMSBackup, ArpeOraBackup) are bundled. They return Arrow
data, like the ADBC sources, so **the target must be an `adbc_*` type** (any of the seven); another target
is refused before anything runs. Windows x64 and Linux x64 only. The `--license` file needs the ARPE
ADBC DRIVER block, as for any run with an `adbc_*` target.

| Type | Reads |
|---|---|
| `backup_mssql` | SQL Server full and differential backups (`.bak`): compressed, striped, encrypted or TDE ones included; from 1.1.6 the log backups (`.trn`) given with them are applied, and a table can be read at a point in time |
| `backup_rman` | Oracle RMAN backup sets: full, level 0 and incremental level 1 to 4; from 1.3 the backups of the archived logs too, to read the changes of a table |

### Flags

The usual source flags, with these meanings:

| Flag | Meaning for a backup source |
|---|---|
| `--sourceserver` | Directory of the backup files |
| `--sourcedatabase` | File names or patterns in that directory, separated by `;` |
| `--sourceschema`, `--sourcetable` | Table to read |
| `--query` | `SELECT [TOP n] * \| col, col... FROM [schema.]table [ASOF(...) \| CHANGES(...)] [WHERE filters]`. `TOP n` is `backup_mssql` only, as is `ASOF` (1.1.6+); `CHANGES` is 1.3+. With `backup_rman` the table can be `[[container.]owner.]table`. `WHERE` filters the technical columns of the changes only (`=`, `<`, `>`, `<=`, `>=`, `BETWEEN`, `IN`, joined by `AND`). No other SQL (function, alias, join, `OR`, `ORDER BY`…): 1.3 refuses it before the backup is opened |
| `--sourceuser`, `--sourcepassword` | `backup_mssql`, encrypted backup only: the private key file of the certificate (`.pvk`, `.pfx`, PEM…) and its password (1.2+: a secret reference) |
| `--sourceconnectstring` | Driver options, given directly (`adbc.arpemsbackup.*` / `adbc.arpeorabackup.*`). An option given there wins over the environment variables |

Which files to give in `--sourcedatabase`:

- `backup_mssql`: the full backup and its differentials, and every stripe, e.g.
  `"mydb_full.bak;mydb_diff_*.bak"`. From 1.1.6, add the log backups to read the table at the end of the
  log or at a point in time: `"mydb_full.bak;mydb_log_*.trn"` (any `.trn` among the files is applied;
  `adbc.arpemsbackup.restore_log=false` in `--sourceconnectstring` reads the full / differential only).
  Before 1.1.6 the `.trn` files are **ignored without a word**: the table is read as in the full backup.
- `backup_rman`: `*` and `?` in a name, `**` for any number of directories, and a directory stands for
  its files, e.g. `"l0;l1/**"`.
- An entry that matches no file stops the run, naming it.

**Backups in object storage** (`backup_mssql`, documented from 1.2.4): the files of `BACKUP ... TO URL` are
read where they are (Amazon S3 and compatible, Azure Blob, ADLS Gen2; not Google Cloud Storage nor
OneLake; `backup_rman` reads local files only).

- `--sourceserver` = a prefix ending with `/` (`s3://<endpoint>/<bucket>/<prefix>/`,
  `https://<account>.blob.core.windows.net/<container>/`, `abfss://<filesystem>@<account>.dfs.core.windows.net/<path>/`)
  with the names in `--sourcedatabase`; or whole URLs, `;` separated, in `--sourceserver` alone (signed URLs).
- Credentials follow the AWS and Azure default chains (managed identity, IAM role, `az login`, AWS
  profile): often nothing to set. Otherwise driver options in `--sourceconnectstring`, as secret
  references: `adbc.arpemsbackup.path=…;adbc.arpemsbackup.file='…';adbc.arpemsbackup.azure.sas_token={secret:…}`
  (also `azure.account_key`, `azure.tenant_id` / `client_id` / `client_secret`, `s3.access_key_id` /
  `secret_access_key` / `session_token` / `profile`).
- Connections are HTTPS with the certificate verified; from 1.2.4 the signature of a SAS and the
  credentials are masked in the logs.

### Parallel read

A backup has no SQL engine, so the methods that send a query do not apply. Two values of
`--parallelmethod` are accepted:

| Value | What it does |
|---|---|
| `None` | One stream |
| `Physical` (resolved to `Pages`) | Each of the `--degree` streams reads one slice of the table |

Any other method stops the run: `… method is not available with source type backup_mssql: a backup has
no SQL engine to split it ==> use --method None or Physical`.

### Which version of the data is read

The **latest version the files hold**: full backup plus differential, or level 0 plus incrementals.

- A backup that could be the newest and cannot be used stops the run, naming it, and FastTransfer logs
  what can be done.
- The backup is opened and the table looked up **before any pre-load step**: a refused backup, or a
  table the backup does not hold, stops the run with the target untouched, `--loadmode Truncate`
  included.
- The log gives the settings: `Backup version to read : restore point latest, restore mode strict`.

| Environment variable | Values | Effect |
|---|---|---|
| `FASTTRANSFER_BACKUP_RESTORE_MODE` | `strict` (default), `best_effort` | `best_effort` reads the newest usable version instead of stopping: an older version of the table can be read without failing the transfer. A warning says so; the backups skipped are reported on the standard error output only, not in the FastTransfer logs |
| `FASTTRANSFER_BACKUP_RESTORE_POINT` | `latest` (default), `full`; from 1.1.6 also `set:`, `asof:`, `lsn:`, `ts:` | `full` reads the last full (or level 0) backup and ignores the differential and incremental ones. `set:<id>`: one backup set (SQL Server `backup_set_uuid`; RMAN `<stamp>.<count>`). `asof:<YYYY-MM-DDTHH:MM:SS>`: the newest backup finished (RMAN: checkpoint) at or before that time. `lsn:<lsn>` / `ts:<time>`: `backup_mssql` at a point in time, as `ASOF(...)` (below) |

Any other value stops the run before anything is read. The driver options `restore_mode` and
`restore_point` (`adbc.arpemsbackup.…` / `adbc.arpeorabackup.…`) in `--sourceconnectstring` do the same
and win over the variables.

An encrypted backup with several keys (1.2.3+): `--sourceuser "a.pvk;b.pvk"` with one password for all
or one each, `;` separated, so a `;` in `--sourcepassword` separates passwords (the whole value is still
tried first). Keys can also be given in memory, in base 64, with `adbc.arpemsbackup.certificate_data` /
`certificate_data_password`, as secret references.

### A table at a point in time (`backup_mssql`, 1.1.6+)

Give the full (and differential) backup with the log backups, and end the `--query` with
`ASOF(ts:<YYYY-MM-DDTHH:MM:SS[.fff]>)` or `ASOF(lsn:<lsn>)`:

```bash
./FastTransfer \
  --sourceconnectiontype backup_mssql \
  --sourceserver "/backups/erp" \
  --sourcedatabase "erp_full.bak;erp_log_*.trn" \
  --query "SELECT * FROM dbo.orders ASOF(ts:2026-12-07T10:15:00)" \
  --targetconnectiontype adbc_pgsql ...
```

- The table is read as `RESTORE ... WITH STOPAT` / `STOPATMARK` would leave it: the log applied up to
  the point, the transactions still open there undone. The time is the server's local time; the LSN as
  `fn_dblog` writes it or as the number of `msdb`.
- `Physical` streams and `--loadmode Create` all read the same point. The log says which point was read.
- Without a query: `FASTTRANSFER_BACKUP_RESTORE_POINT=ts:...` or `lsn:...`. An `ASOF` clause wins over the
  variable (with a note in the log); `ASOF` together with a `restore_point` in `--sourceconnectstring` is
  refused: one point per read. `ASOF` on another source type than `backup_mssql` is refused.
- **Prerequisites**: the database in the **FULL** recovery model (a `BULK_LOGGED` bulk load before the
  point is refused); a full (or differential) backup and **every log backup up to the point, with no
  gap** (a point before the base or after the last log is refused); the certificate for log backups
  taken `WITH ENCRYPTION`. **No Change Data Capture, no change tracking**: nothing to enable on the
  source database or table.
- TDE: the log backups are read with the private key of the certificate, compressed ones from 1.2.2,
  uncompressed ones from 1.3. Not supported: In-Memory OLTP tables. Without accelerated database
  recovery, a LOB value or a bulk load changed by a transaction still open at the point is refused,
  naming the table and the transaction.

### The changes of a table (`CHANGES(...)`, 1.3+)

End the `--query` with `CHANGES(...)` and give the log with the backup it follows: the rows are the
inserts, updates and deletes committed between two points of the log. No query on the database.

```bash
./FastTransfer \
  --sourceconnectiontype backup_mssql \
  --sourceserver "/backups/erp" \
  --sourcedatabase "erp_full.bak;erp_log_*.trn" \
  --query "SELECT * FROM dbo.orders CHANGES(FROMLSN:0000002E:00000191:0001, MODE:net)" \
  --targetconnectiontype adbc_pgsql ... --loadmode Create
```

| Part | `backup_mssql` | `backup_rman` | Without it |
|---|---|---|---|
| Lower bound, excluded | `FROMLSN:<lsn>` | `FROMSCN:<scn>` | from the backup read |
| Upper bound, included | `TOLSN:<lsn>` | `TOSCN:<scn>` | to the end of the log |
| What is returned | `MODE:all` (every change, commit order), `MODE:net` (one row per key), `MODE:deletes_only` | same | `all` |

- `CHANGES()` reads every change. Window after window: the upper bound of one run is the lower bound of
  the next. A bound the files do not cover is refused.
- The rows start with technical columns: `__action` (`I`, `U`, `D`), `__commit_lsn`, `__lsn`,
  `__commit_time` (RMAN: `__commit_scn`, `__scn`, `__commit_time`, `__xid`), then the table's columns. With
  a column list, name the technical ones wanted. With `backup_mssql`, `deletes_only` gives the key
  columns only.
- **SQL Server**: the full backup and the `.trn` log backups; the table needs a **primary key**; `all` and
  `net` need **Change Data Capture** (or replication) on a rowstore table, or the read stops at the first
  update. A table **dropped or truncated** ends its changes there **without an error**: add
  `adbc.arpemsbackup.changes_on_drop_truncate=refuse` in `--sourceconnectstring` to stop instead.
- **Oracle**: the backup and those of the archived logs (`BACKUP ARCHIVELOG`), e.g.
  `--sourcedatabase "l0/*;arch/*"`; updates need `ALTER TABLE … ADD SUPPLEMENTAL LOG DATA (ALL) COLUMNS`.
- `--loadmode Create` creates the target with these columns; `Physical` streams read the same changes.
- **Applied to a copy of the table, deletes included (1.5+)**: `MODE:net` with `--loadmode Merge`,
  `--keycolumns` = the primary key of the source, and `--mapmethod Name` (the technical columns are then left out of
  the target). `I` and `U` are inserted or updated, `D` deleted, in one transaction. `__action` must be in the query,
  by its name or with `*`; `WHERE __action IN ('I', 'U')` keeps the deleted rows. `MODE:all`, `MODE:deletes_only` and
  `WHERE __action = 'DELETES'` are refused. The copy must exist, with its primary key, and be as the table was at the
  lower bound. **Start each run where the previous one ended** (`TOLSN` / `TOSCN` of one run =
  `FROMLSN` / `FROMSCN` of the next): a row inserted then deleted in the window is not in the net changes, and would
  stay in the copy if an earlier run had put it there. The same window twice is safe. With `Merge`, a table dropped or
  truncated stops the run on both types.
  Refused with `ASOF`, or when the connection string already sets the `changes` option.

### The backup index

On the first read, the driver builds an index of each backup and saves it (minutes on a large compressed
backup); the next reads reuse it and start at once.

- Default directory: under `%LOCALAPPDATA%` on Windows, `$XDG_CACHE_HOME` or `~/.cache` on Linux.
- `FASTTRANSFER_INDEX_DIR` chooses another directory. It must be a fully qualified path.
- FastTransfer warns when the directory cannot be written (`Backup index not saved: …`): every run then
  indexes the backup again. Set `FASTTRANSFER_INDEX_DIR` to a writable directory (typical for a service
  account with no usable home directory).
- `backup_mssql` with 1.1.1 (ArpeMSBackup 0.5.0): the backup is indexed with unbuffered reads, and a
  compressed backup in one pass, block tables and pages together (a 36 GB compressed backup in 6 stripes
  was indexed in 5.5 s). Two environment variables of the driver go back to the 1.1.0 behaviour:
  `ARPEMSBACKUP_DIRECT_IO=0` reads through the file cache, `ARPEMSBACKUP_SINGLE_PASS=0` indexes in two
  passes.

### Driver options in a connection string

`--sourceconnectstring` replaces the source connection flags, so it also names the files, with the
driver's own options separated by `;`:

```
--sourceconnectstring "adbc.arpemsbackup.path=D:\MSSQLBACKUP;adbc.arpemsbackup.file=tpch_full.bak;adbc.arpemsbackup.restore_log=false"
```

`path` is the directory (`--sourceserver`), `file` the file names or patterns (`--sourcedatabase`);
`certificate` and `certificate_password` stand for `--sourceuser` / `--sourcepassword`, and `index_dir`
for `FASTTRANSFER_INDEX_DIR`. Prefer the usual flags when no driver option is needed.

### Limits

- The target must be an `adbc_*` type, or `duckdb` (1.4+).
- Only the `None` and `Physical` parallel methods.
- A query reads one table: no join, no `WHERE` on its columns, but a subset of the columns works.
- Not available on Linux ARM64.
- `--loadmode Create`: from 1.1.4 a SQL Server backup gives the declared column types; with an Oracle RMAN
  backup it is not tested yet: test on a sample first.

## Credentials without leaking them

From 1.2, give a **secret reference** instead of the password: `--targetpassword '{secret:wincred:DWH_PROD_loader}'`,
or `Password={secret:...}` in a connection string. The stores (Windows Credential Manager, KeePass, secret
files for systemd / Docker / Kubernetes, environment variables) and the rules are in secrets.md.

Before 1.2 FastTransfer reads credentials from its flags only: keep them in shell variables and let the
shell expand them (the password then shows in the process list):

```bash
export FT_SOURCE_PASSWORD='...'
./FastTransfer ... --sourceuser "etl" --sourcepassword "$FT_SOURCE_PASSWORD" ...
```

```powershell
.\FastTransfer.exe ... --sourceuser "etl" --sourcepassword $env:FT_SOURCE_PASSWORD ...
```

Passwords given with `--sourcepassword` / `--targetpassword` or inside a connection string are masked in
console, file and database logs; a secret reference is logged by its name (`secret wincred:DWH_PROD_loader`).

## Source query dialects (1.0+)

FastTransfer parses the source `--query` (and `--datadrivenquery`) with the SQL rules of the source
engine. Since 1.0 this includes Db2 and Oracle:

| Source | What parses |
|---|---|
| Db2 (`adbc_db2`, and `odbc` when the driver reports a Db2 server) | Special registers in several words (`CURRENT DATE`, `CURRENT TIMESTAMP(6)`, `CURRENT SCHEMA`…), labeled durations (`CURRENT DATE - 30 DAYS`, `ORDER_DATE + 1 MONTH`), `FETCH FIRST n ROWS ONLY` |
| Oracle (`oraodp`, `adbc_oracle`, and `odbc` when the driver reports an Oracle server) | `#` in a name (`SELECT SID, SERIAL# FROM V$SESSION`), a backslash as an ordinary character (`'C:\temp\'`), the `(+)` outer join, `IGNORE NULLS`, `T@DBLINK`, `CONNECT BY`, `ROWNUM` |

Since 1.1, a query read with `Ntile`, `Random`, `RangeId`, `DataDriven` or a physical method keeps every
clause it holds (`QUALIFY`, a named `WINDOW`, `CONNECT BY`) when the method adds its predicate. 1.0 and
older lost such a clause, so the same query can return different rows after an upgrade.

On an Oracle source, a `PARTITION (P1)` clause in the `FROM` of `--query` fails at parse time: filter
with a `WHERE` on the partition key instead, or transfer the whole table with
`--parallelmethod DBPartition`.

## Special sources from the docs

- **ODBC DSN** (e.g. MySQL ODBC, or Db2 with IBM's driver when the target is not `adbc_*`):
  `--sourceconnectiontype "odbc" --sourcedsn "MyDsn"`, plus `--sourceuser`/`--sourcepassword` when the DSN
  does not hold the credentials.
- **DuckDB database file**: `--sourceconnectiontype "duckdbstream" --sourceserver "D:\data\db.duckdb"`. See
  "DuckDB" below.
- **Tableau Hyper file through the PostgreSQL protocol** (Hyper API server running):
  `--sourceconnectiontype "pgsql" --sourceserver "localhost:8095" --sourcedatabase "D:\path\file.hyper" --sourceuser "tableau_internal_user"`.
- **Files** (CSV, Parquet, JSON): see [files.md](files.md).
- **Backup files** (SQL Server `.bak`, Oracle RMAN, 1.1+): see "Backup sources" above.

## DuckDB (1.4+)

FastTransfer 1.4 embeds DuckDB 2.0 (1.3: DuckDB 1.5).

- **Pairs**: `adbc_*` and `backup_*` → `duckdb`, and `duckdb` / `duckdbstream` → `adbc_*`, travel as Arrow
  batches; with the other types, row by row. As a source prefer `duckdbstream`: `duckdb` holds the whole
  result in memory.
- **DuckDB or files → `.duckdb` file**: one `INSERT ... SELECT` run by DuckDB. `--parallelmethod`,
  `--degree` and `--useworktables` are not used: leave them out. One transaction.
- **File format**: a `.duckdb` file created by 1.4 is not readable by DuckDB 1.x, unless
  `FASTTRANSFER_DUCKDB_STORAGE_VERSION` is set to `1.0`, `1.2`, `1.3`, `1.4` or `1.5` (default `2.0`). Ask which
  DuckDB reads the file when it is meant for another tool.
- **Source read-only**: a `.duckdb` source is opened read-only; a wrong path is an error. To write from the
  query: `--sourceconnectstring "Data Source=D:\data\db.duckdb;ACCESS_MODE=READ_WRITE"`.
- **Target errors**: a refused row (duplicate key, NULL in a NOT NULL column) stops the run and rolls back its
  stream. Before 1.4 it lost rows with exit code 0. `--mapmethod Position` needs equal column counts.
- **Remote DuckDB (Quack)**: `quack:<host>[:<port>]` (default port 9494) as the server of `duckdb` or
  `duckdbstream`, the token of `quack_serve` as the password (a secret reference works). Nothing to download.
  Windows x64 and Linux x64 only; same DuckDB version on the server. HTTPS except for `localhost`;
  `disable_ssl=true` or `ssl_fingerprint=<SHA-256>` in the connection string. No `--useworktables` as a target.
  Memory: up to `memory_limit` (4 GB) per stream.
- **Types**: `TIMESTAMPTZ` is loaded as its UTC instant (MySQL `TIMESTAMP`: server 8.0.19+). A `DECIMAL` above 28
  digits stops a load into `pgsql`, `hanabulk`, `nzbulk` or `teradata`: use `pgcopy` or `adbc_*`, or cast.
