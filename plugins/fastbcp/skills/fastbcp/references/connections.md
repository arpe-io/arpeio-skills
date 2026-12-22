# FastBCP – Connections

## Connection types (`--connectiontype`, short `-C`, default `mssql`)

| Value | Source | Notes |
|---|---|---|
| `mssql` | Microsoft SQL Server | Default |
| `adbc_mssql` | SQL Server via arpe.io ADBC FastDriver | Parquet only, x64 only; about 2x faster for Parquet |
| `pgsql` | PostgreSQL, standard connection | |
| `pgcopy` | PostgreSQL via COPY protocol | Fastest non-ADBC PostgreSQL path |
| `adbc_pgsql` | PostgreSQL via ADBC FastDriver | Parquet only, x64 only |
| `mysql` | MySQL / MariaDB | |
| `oraodp` | Oracle (ODP.NET) | |
| `adbc_oracle` | Oracle via ADBC FastDriver | Parquet only, x64 only |
| `hana` | SAP HANA | Parquet: `SMALLDECIMAL` and `DECIMAL` without precision are written as `decimal(38,18)` since 1.9 (whole numbers, decimals lost, up to 1.8.x); a true `DECIMAL(p,0)` keeps its type. `Random` works since 1.9 |
| `teradata` | Teradata | |
| `adbc_teradata` (1.4+) | Teradata via ADBC (embedded ArpeTeradata driver); the TLS logon needs no Teradata client software | Parquet only, x64 only; no `--trusted` |
| `nzsql` | IBM Netezza | |
| `adbc_netezza` | Netezza / IBM NPS via ADBC (embedded driver, no NZdotNET, works with IBM Cloud NPS) | Parquet only, x64 only |
| `adbc_db2` (1.7+) | IBM Db2 via ADBC (embedded ArpeDb2 driver, Db2's native protocol, no IBM client software) | Parquet only, x64 only; `--database` required; no `--trusted`. See [IBM Db2](#ibm-db2-adbc_db2-17) |
| `adbc_informix` (1.9+) | IBM Informix via ADBC (embedded ArpeInformix driver, DRDA, no Informix client software) | Parquet only, x64 only; `--database` required; no `--trusted`; `--server` is the **DRDA** listener (port `9089` by default). See [IBM Informix](#ibm-informix-adbc_informix-19) |
| `clickhouse` | ClickHouse | |
| `odbc` | Any ODBC source (e.g. Db2 or Informix with IBM's ODBC / CLI driver: for Parquet, prefer `adbc_db2`, 1.7+, or `adbc_informix`, 1.9+; keep `odbc` for other formats or Db2 for z/OS) | Needs `--dsn` or `--sourceconnectstring`, and the ODBC driver installed |
| `oledb` | Any OLE DB source | Windows only. Needs `--provider` (e.g. `MSOLEDBSQL`, `NZOLEDB`, `OraOLEDB.Oracle`) |
| `backup_mssql` (1.5+) | SQL Server full and, since 1.6.7, differential backup files (`.bak`), and since 1.7.5 log backups (`.trn`), read without restoring them and without a SQL Server instance (embedded ArpeMSBackup ADBC driver) | Parquet only, x64 only; no database credentials (`--user` / `--password` name the certificate key of an encrypted backup, 1.6.6+). See below |
| `backup_rman` (1.6.0+) | Oracle RMAN backup sets, full and, since 1.6.8, incremental, read without restoring them and without an Oracle instance (embedded ArpeOraBackup ADBC driver) | Parquet only, x64 only; no credentials. See below |

`msoledbsql`, `nzcopy` and `nzoledb` also appear in the docs (e.g. as `Physical` sources) but not in
this table; use them only if the user asks. `hanaexport` was removed in 1.7 (refused by `--connectiontype` for a
long time before): use `hana`.

Since 1.7, the values of `--connectiontype` (and of `--parallelmethod`, `--parquetcompression`, `--boolformat`,
`--loglevel`, `--applicationintent`) are case-insensitive, on the command line and in a YAML `--config` file:
`--connectiontype MSSQL` is `mssql`. Generate the spelling of the table anyway, as older versions need it.

Embedded drivers (nothing to install): ClickHouse, DuckDB, SQL Server, MySQL, Netezza, Oracle,
PostgreSQL, SAP HANA, Teradata, Db2 through `adbc_db2` (1.7+), and Informix through `adbc_informix` (1.9+). Any other database goes through `odbc` /
`oledb` with its own driver.

### Platform support

| | Windows x64 | Linux x64 | Linux ARM64 |
|---|---|---|---|
| `adbc_*`, `backup_mssql`, `backup_rman` | yes | yes | **no** |
| Teradata, Netezza, SAP HANA | yes | yes | **no** |
| OLE DB | yes | **no** | **no** |
| All others | yes | yes | yes |

## Connection parameters

| Long | Short | Notes |
|---|---|---|
| `--server` | `-S` | Required unless `--sourceconnectstring` is used. Formats: `host`, `host:port`, `host,port`, `host\instance`, Oracle Easy Connect `host:1521/service`, or an Oracle TNS alias. With `adbc_db2`: `host[:port]`, port `50000` by default. With `adbc_informix`: `host[:port]` of the DRDA listener, port `9089` by default. With `backup_mssql`: the directory of the backups; with `backup_rman`: the directory of the backup pieces |
| `--database` | `-I` | Optional (engine dependent); **required** with `adbc_db2` and `adbc_informix` (the database name). Not `-d`, which is the CSV delimiter. With `backup_mssql`: the backup file names, a pattern or a `;` list; with `backup_rman`: the piece names, paths or patterns, `;` separated, `**` for subdirectories (1.6.8+) |
| `--trusted` | `-A` | Windows / Kerberos integrated auth, if the RDBMS supports it (not with `adbc_teradata`, `adbc_db2` or `adbc_informix`) |
| `--user` | `-U` | |
| `--password` | `-X` | Masked in FastBCP logs |
| `--sourceconnectstring` | `-g` | Full connection string, in double quotes. Overrides every other connection parameter. Works with any connection type |
| `--dsn` | `-N` | ODBC DSN (for `odbc`, unless `--sourceconnectstring` is used) |
| `--provider` | `-P` | OLE DB provider (required for `oledb`) |
| `--applicationintent` | – | `ReadOnly` (default) or `ReadWrite`. `mssql`, `adbc_mssql`, `oledb` only. `ReadOnly` routes to an Always On readable secondary when there is one |

Many doc examples (PostgreSQL, MySQL, ClickHouse) pass `--port "<port>"`: **this option does not exist**
(`Unknown argument found: port`, exit code 2). Give the port in `--server "host:port"` (PostgreSQL, MySQL, Netezza, …;
SQL Server: `host,port`), or in `--sourceconnectstring`. ClickHouse: use
`--sourceconnectstring "Host=…;Port=…;Database=…;Username=…;Password=…"`, with the HTTP port of the server.

## Credentials without leaking them

Since 1.8.1, give a **secret reference** instead of the password: FastBCP reads the secret when the run starts, so the
command line, the scheduler and the logs only hold its name. Stores: Windows Credential Manager, KeePass, secret files
(systemd, Docker, Kubernetes), environment variables. All the rules: [secrets.md](secrets.md).

```bash
./FastBCP ... --user "reader" --password '{secret:file:dwh_reader}' ...
./FastBCP ... --sourceconnectstring "Server=dwhserver;Database=DWH;User ID=reader;Password={secret:env:DWH_PWD}" ...
```

```powershell
.\FastBCP.exe ... --user "reader" --password '{secret:wincred:DWH_PROD_reader}' ...
```

Up to 1.7, use shell variables (for example `FASTBCP_USER` / `FASTBCP_PASSWORD`), which the shell expands into the
arguments (the password shows in the process list):

```bash
export FASTBCP_PASSWORD='...'   # or read from a secret store
./FastBCP ... --user "$FASTBCP_USER" --password "$FASTBCP_PASSWORD" ...
```

```powershell
.\FastBCP.exe ... --user $env:FASTBCP_USER --password $env:FASTBCP_PASSWORD ...
```

`pgsql` and `adbc_pgsql` also honour the libpq variables `PGUSER`, `PGPASSWORD`, `PGPASSFILE` /
`~/.pgpass` and `PGSSLROOTCERT` when `--user` / `--password` / `--sourceconnectstring` don't set them.

## Connection string examples

SQL Server:

```
--sourceconnectstring "Server=myserver;Database=mydb;User ID=FastUser;Password=FastPassword;Encrypt=True;TrustServerCertificate=True"
```

DB2 through ODBC (for Parquet, prefer [`adbc_db2`](#ibm-db2-adbc_db2-17), 1.7+):

```
--connectiontype "odbc" --sourceconnectstring "Driver={IBM DB2 ODBC DRIVER};Database=SAMPLE;Hostname=db2server.company.corp;Port=25010;Protocol=TCPIP;Uid=db2user;Pwd=password;CurrentSchema=DB2ADMIN"
```

Db2 with `adbc_db2` and TLS (1.7+; Db2's TLS is implicit, on the server's SSL port, often `50001`):

```
--connectiontype "adbc_db2" --sourceconnectstring "Server=db2server.company.corp;Port=50001;Database=SAMPLE;User Id=db2user;Password=password;SSL Mode=verify-full;SSL Root Cert=/etc/ssl/db2/ca.pem"
```

Netezza with the OLE DB provider (Windows):

```
--connectiontype "oledb" --provider "NZOLEDB"
```

### TLS profiles of the `adbc_*` types (1.8.1+)

`FASTBCP_SOURCE_STRICT_SECURITY` restricts the TLS of an `adbc_*` source: the connection uses the profile or **fails**, it
never falls back. Set it only when the user asks for such a policy.

| Value | Accepts only |
|---|---|
| `default` | The driver's usual TLS |
| `pqc` | TLS 1.3 with a hybrid post-quantum key exchange (ML-KEM) |
| `cnsa2` | TLS 1.3, ML-KEM-1024, AES-256 |
| `cnsa1` | TLS 1.2 or 1.3, P-384, AES-256-GCM |

- `TLS Profile=<value>` in `--sourceconnectstring` wins over the variable. Another value stops the run (exit code 1).
  Native and backup types ignore the variable, with a warning.
- The server must support it: `pqc` and `cnsa2` need ML-KEM on the server side (OpenSSL 3.5+, or a recent Windows with
  these groups enabled). When the handshake fails, check the server first.
- `adbc_mssql` with `pqc` / `cnsa2` uses strict encryption (SQL Server 2022+, Azure SQL, Fabric) and verifies the
  certificate: `ServerCertificate=<ca.pem>` for a private CA, `HostNameInCertificate=<name>` for another host name.
- Other drivers: a profile encrypts, it does not check who the server is; add `SSL Mode=verify-full`.
- Oracle and Db2: give the TLS port (often `2484` and `50001`); Informix (1.9+): the port of its `drsocssl` listener. Oracle: not with
  `FASTBCP_ADBC_ENCRYPTION=requested` or `required`.

### ADBC connection strings

With `adbc_mssql`, `adbc_pgsql`, `adbc_oracle`, `adbc_netezza`, `adbc_teradata`, `adbc_db2` (1.7+) and `adbc_informix` (1.9+), `--sourceconnectstring` accepts:

- native ADO.NET-style `Key=Value;` pairs, translated to driver keys. Keys with no equivalent
  (e.g. `Pooling=false`) are dropped with a warning;
- explicit `adbc.*` / `arpeio.*` keys, which take precedence over translated keys;
- a whole-connection `uri` / `adbc.<driver>.connection_string`. With this form, native keys are
  dropped, so put everything inside the URI.

Since 1.3, metadata/planning and data both go through the ADBC driver and the same connection string.

Per-driver notes:

- **adbc_netezza**: keys such as `Server`, `Host`, `Port`, `Database`, `User ID`, `Password`,
  `SSL Mode`, `sslmode`, `tls_min_version`, `char_encoding`, `login_timeout`. **NPS 7.x needs
  `tls_min_version=1.0`.**
  ```
  --connectiontype adbc_netezza --sourceconnectstring "Server=nps-host;Port=5480;Database=SALES;User ID=admin;Password=FastPassword;SSL Mode=require"
  ```
- **adbc_pgsql**: a `NaN` in a `NUMERIC` column makes the read fail. Add
  `adbc.arpepgsql.numeric_special=null` to the connection string to read it as `NULL`.
- **adbc_oracle**: resolves TNS aliases through `tnsnames.ora` (from `TNS_ADMIN`, then
  `$ORACLE_HOME/network/admin`). Encryption and integrity are negotiated (`accepted`). Override with
  the `FASTBCP_ADBC_ENCRYPTION` / `FASTBCP_ADBC_DATA_INTEGRITY` env vars. Since 1.4 (ArpeOracle 0.4.1):
  TCPS verifies the server certificate by default; Kerberos forwards the TGT only with
  `krb5_forward=true` and requires mutual authentication; token and OAuth2 logons require TCPS.
  Since 1.5 (ArpeOracle 0.4.3), `adbc.arpeoracle.data_integrity_types` chooses the Native Network
  Encryption integrity algorithm. Since 1.7.1 (ArpeOracle 0.4.9): Native Network Encryption also negotiates
  AES-128 / AES-192 and SHA-384 / SHA-512, so a server that allows only one of them connects instead of failing
  with ORA-12650; a `NUMBER` holding infinity no longer fails the query; **the driver's `auth_method=token` /
  `oauth2` logons refuse TLS that does not verify the server certificate**.
- **adbc_mssql**: an `ApplicationIntent` key in the connection string is passed to the driver.
  Supports up to 1024 columns (since 1.2). Reads `sql_variant` and the SQL Server 2025 `JSON` type
  since 1.4 (ArpeMSSQL 0.7.6). Since 1.5 (ArpeMSSQL 0.7.8), parallel connections are opened 50 ms apart
  so SQL Server spreads them over its schedulers (4-way parallel reads up to twice as fast);
  `ARPEMSSQL_CONNECT_SPACING_MS` changes the gap. Since 1.7.1 (ArpeMSSQL 0.8.4): the server version in the log
  names the build, the year, the CU and the edition; the `[TDS TIMING]` line on stderr is shown only with
  `ARPEIO_ADBC_WRITE_TIMING=1`; a logon refused by the server is reported as an authentication error.
- **adbc_teradata** (1.4+): same SQL dialect as `teradata`. Since 1.5 (ArpeTeradata 0.3.5), a `uri` or
  ADO.NET `connection_string` key is parsed, like the other drivers.
  - Connect with `--server "host[:port]"` (legacy port, default `1025`), `--user`, `--password`, optional
    `--database`, or a connection string in the Teradata provider spelling: `Server`/`Host`/`Data Source`,
    `Port`/`DBS Port`/`Port Number`, `Database`/`Initial Catalog`, `User Id`/`User Name`/`UID`,
    `Password`/`PWD`, `SSL Mode`, `HTTPS Port`, `SSL CA`, `SSL CA Path`, `TMODE`, `Login Timeout`,
    `Query Timeout`, `TTU Path`. Explicit `adbc.arpeteradata.*` keys win.
  - `--trusted` is refused (`-C adbc_teradata does not support trusted (-A) authentication`).
  - Logon: by default (`sslmode=prefer`) TLS on the HTTPS port 443, with no Teradata client software.
    If the server has no TLS, or with `SSL Mode=disable`, it uses the legacy port 1025, which needs the
    customer's Teradata Tools and Utilities (TTU, CLIv2). Linux: TTU is found through `FASTBCP_TTU_PATH`
    (see environment.md), then a `ttu/` or `TeradataToolsAndUtilitiesBase/` folder next to the binary.
    Windows: the driver finds `wincli32.dll` itself.
  - Logon mechanisms (`logmech`): `LDAP`, `JWT`, `KRB5`, `TDNEGO`. JWT and Kerberos work over TLS without TTU.
  ```
  --connectiontype adbc_teradata --sourceconnectstring "Server=td-host;Port=1025;User Id=FastUser;Password=FastPassword;SSL Mode=disable"
  ```

## IBM Db2 (`adbc_db2`, 1.7+)

`--connectiontype adbc_db2` reads Db2 through the embedded **ArpeDb2** ADBC driver (ArpeDb2 0.4.0 in 1.7.0, 0.4.4 in 1.7.1, 0.4.9 in 1.8.1), for the
metadata and the data steps. It speaks Db2's native protocol: **no IBM client software** (Data Server Driver, CLI,
ODBC) to install, the same command on Windows and Linux. Db2 SQL dialect.

| Db2 platform | `adbc_db2` |
|---|---|
| Db2 for LUW (Linux, Unix, Windows) | Main target |
| Db2 for i | Works for queries; `DBPartition` falls back to `None` |
| Db2 for z/OS | Not supported yet: use `odbc` with IBM's driver |

- `--server "host[:port]"`, port `50000` by default; `--database` **required** (the Db2 database name);
  `--user` and `--password`. Or a `--sourceconnectstring` in the ADO.NET spelling (`Server`, `Port`, `Database`,
  `User Id`, `Password`, …); explicit `adbc.arpedb2.*` keys are passed as is and win.
- `--trusted` is refused: `-C adbc_db2 does not support trusted (-A) authentication: give -U and -X`. Without
  `--database`: `-C adbc_db2 needs the database name (-I / --sourcedatabase)`.
- **TLS** is off by default. Db2's TLS is implicit, on the server's SSL port (often `50001`): give that port and the
  TLS settings in `--sourceconnectstring` (`SSL Mode=verify-full;SSL Root Cert=<ca.pem>`, see the example above).
- **Parquet only**, Windows x64 and Linux x64 only (not Linux ARM64), like every ADBC connector. For CSV, JSON,
  Excel…, use `odbc` with IBM's ODBC / CLI driver.
- Parallel methods: `None`, `Random`, `DataDriven`, `RangeId`, `Ntile`, `Timepartition`, and `DBPartition` on Db2 for
  LUW range-partitioned tables (one data partition per thread, see parallelism.md). **Not `Physical`**: use `Ntile`,
  `RangeId`, `Random` or `DBPartition`.
- Database code page: a Db2 LUW database created with a single-byte code set is read since 1.7.1 (ArpeDb2 0.4.4):
  CCSID 923 (ISO-8859-15), 850 and 1252 / 5348 (windows-1252), converted to UTF-8. 1.7.0 refuses it (`column … has
  CCSID 923, which this driver cannot decode`); any other non-Unicode CCSID is still refused, naming the column.
- Data types: `DECIMAL(p,s)` keeps its precision and scale; `DECFLOAT` reads as a double unless
  `adbc.arpedb2.decfloat_as=string`. Full mapping: https://adbc-drivers-docs.arpe.io/drivers/arpedb2/data-types
- The driver needs the ADBC block of the license file, like the other `adbc_*` (environment.md, "License").

`odbc` with IBM's Db2 ODBC / CLI driver, on a Windows machine whose regional settings use a decimal comma (French,
German, …): up to 1.6, `DECIMAL` values came out **multiplied by 10^scale**, with no error (`173665.47` →
`17366547`). Since 1.7, FastBCP adds `Patch2=15` to the connection when it detects IBM's driver on a Db2 server,
keeping the `Patch2` values given, and logs the resulting list: nothing to change. **On an Informix server, through
the same driver, this needs 1.9** (see below). Other ODBC drivers and `adbc_db2` were not affected.

## IBM Informix (`adbc_informix`, 1.9+)

`--connectiontype adbc_informix` reads Informix through the embedded **ArpeInformix** ADBC driver (0.3.1 in 1.9.0),
for the metadata and the data steps. It speaks DRDA, the protocol Informix shares with Db2: **no Informix client
software** (Client SDK, ODBC, JDBC) to install. Informix 12.10, 14.10 and 15. Informix SQL dialect.

- `--server "host[:port]"` is the server's **DRDA listener** (a `drsoctcp` line in `sqlhosts`), port `9089` by
  default, **not** the SQLI listener (`onsoctcp`, 9088 by convention), which the driver cannot speak. A server with
  no DRDA listener needs one added by its DBA.
- `--database` **required** (the Informix database name), logged or not: a database created without transaction
  logging is read too. `--user` and `--password`, or a `--sourceconnectstring` (ADO.NET-style keys, or explicit
  `adbc.arpeinformix.*` keys, which win).
- `--trusted` is refused: `-C adbc_informix does not support trusted (-A) authentication: give -U and -X`. Without
  `--database`: `-C adbc_informix needs the database name (-I / --sourcedatabase)`.
- **TLS** is off by default. It is implicit, on a `drsocssl` listener of its own: give that port and
  `SSL Mode=verify-full;SSL Root Cert=<ca.pem>` (or `adbc.arpeinformix.sslmode`) in `--sourceconnectstring`.
  `FASTBCP_SOURCE_STRICT_SECURITY` applies (see "TLS profiles" above).
- **Parquet only**, Windows x64 and Linux x64 only, like every ADBC connector. For CSV, JSON, Excel…, use `odbc`
  (see below).
- Parallel methods: `None`, `Random`, `DataDriven`, `RangeId`, `Ntile`, `Timepartition`. **Not `Physical`**
  (refused); `DBPartition` falls back to `None` with a warning.
- `--query` may use Informix's row limits: `SELECT [SKIP n] [FIRST n | LIMIT n] …`. With a parallel method the limit
  applies to **each chunk**, as `TOP` does on SQL Server: for an exact count, use `None`. `FOR READ ONLY` /
  `FOR UPDATE` are refused by FastBCP's parser: leave them out.
- **`INTERVAL` next to a `CLOB`, `BLOB`, `JSON` or `BSON` column**: Informix cuts the `INTERVAL` values of a query that
  also reads such a column. Since 1.9.0-rc2 (ArpeInformix 0.3.1) the driver runs the query inside one that reads them
  as text, so they come out whole; the server may then run that query twice (a query that sorts many rows can take
  twice as long). **1.9.0-rc1** (ArpeInformix 0.2.11) returned such a `YEAR TO MONTH` cut (`1-02` as `1`) with no
  error: upgrade, or read the interval as text (`TRIM(col::LVARCHAR)`) or in another query.
- Parquet types: `DECIMAL(p,s)` keeps precision and scale; `DATE` → date; `DATETIME` → timestamp;
  `INTERVAL YEAR TO MONTH` and `DAY(n) TO DAY` → string (`1-02`); `INTERVAL DAY TO SECOND` → int64 microseconds;
  `JSON`, `CLOB`, `LVARCHAR` → string; `BSON` → binary.
- The driver needs the ADBC block of the license file, like the other `adbc_*` (environment.md, "License").

```bash
./FastBCP \
  --connectiontype adbc_informix \
  --server "ifxhost:9089" \
  --database "stores" \
  --user "informix" \
  --password '{secret:file:ifx_reader}' \
  --sourceschema "informix" \
  --sourcetable "orders" \
  --directory "/export/orders" \
  --fileoutput "orders.parquet" \
  --parallelmethod RangeId \
  --distributekeycolumn "order_num" \
  --paralleldegree 8
```

### Informix through `odbc` (IBM's Db2 ODBC / CLI driver)

IBM's Db2 ODBC / CLI driver reaches Informix over DRDA too (`Hostname`, `Port` = the DRDA listener, `Database`,
`Uid`, `Pwd`, `Protocol=TCPIP`; Informix 12.10 may need `Authentication=SERVER`). Since **1.9**, when the driver
reports an Informix server (`IDS/…`), FastBCP:

- adds `Patch2=15`, as for Db2 (logged). **Up to 1.8.x, `DECIMAL` and `MONEY` came out multiplied by 10^scale on a
  Windows with a decimal comma, with no error**: add `Patch2=15` to the connection string yourself there;
- parses the `--query` with its Informix dialect (`SELECT FIRST n`, `SKIP`, `LIMIT`) and writes Informix SQL for the
  parallel methods. Up to 1.8.x, `Random` and `Ntile` fail on Informix through `odbc`;
- writes the `--sourceschema` / `--sourcetable` name **unquoted**: the driver connects without `DELIMIDENT`, where
  `"name"` is a string.

`DATE` columns come out as Parquet **timestamps** through `odbc` (any ODBC source, all versions); `adbc_informix`
writes dates. For Parquet, prefer `adbc_informix`: no client to install, and about 4x faster in a test on 15M rows.

## Db2, Oracle and Informix syntax in `--query` (1.7+)

FastBCP reads `--query` before sending it to the database. Since 1.7 it reads it with the SQL rules of Db2 and of
Oracle, and since 1.9 of Informix, so queries the database accepts are no longer refused or changed on the way:

| Source | Since 1.7 |
|---|---|
| Db2 (`adbc_db2`, and `odbc` when the driver reports a Db2 server) | Special registers in several words (`CURRENT DATE`, `CURRENT TIMESTAMP(6)`, `CURRENT SCHEMA`, …) and labeled durations (`CURRENT DATE - 30 DAYS`, `ORDER_DATE + 1 MONTH`) parse. Up to 1.6 these queries failed to parse |
| Informix (`adbc_informix`, and `odbc` when the driver reports an Informix server; 1.9+) | `SELECT [SKIP n] [FIRST n \| LIMIT n]` parses and is sent as written (the limit applies to each chunk of a parallel method) |
| Oracle (`oraodp`, `adbc_oracle`, and `odbc` when the driver reports an Oracle server) | `#` is part of a name (`SELECT SID, SERIAL# FROM V$SESSION` keeps `SERIAL#`); a backslash is an ordinary character (`'C:\temp\'` parses, `LIKE 'C:\temp\f1%'` matches what Oracle matches). The `(+)` outer join, `IGNORE NULLS` and `T@DBLINK` keep working |

**Up to 1.6, an Oracle `--query` with `#` or `\` could return other rows, or none, without an error**: the end of the
line after `#` was dropped, and `\t` in a string became a tab. After upgrading, check the exports whose `--query`
holds `#` or `\`.

## SQL Server backup files (`backup_mssql`, 1.5+)

Reads a table straight from SQL Server **full, differential and log backups** (`.bak`, and `.trn` since 1.7.5), without
restoring them and without any SQL Server instance. The backup is read in place (random access by page), never loaded in memory, so
backups much larger than the RAM work.

- `--server`: the **directory** holding the backups (`D:\Backups\MSSQL`, `/var/opt/mssql/backup`).
- `--database`: the **backup files** in that directory: a file name, a pattern (`*`, `?`), or a `;` list, in any
  order. Before 1.6.7, they had to be one backup. Since 1.7.5, [log backups](#log-backups-175) (`.trn`) named here are
  applied, and entries can be paths, relative to `--server` or absolute, with `**` for any number of subdirectories,
  as for `backup_rman` ("Naming the pieces" below); each entry must match a file.
- **No database credentials**: `--trusted` is not used; `--user` and `--password` only serve for
  [encrypted backups](#encrypted-backups-166); `--sourceconnectstring` only sets driver options. The
  driver is licensed like the other ADBC FastDrivers (see environment.md, "License").
- Use **1.5.1+** (ArpeMSBackup 0.1.7): 1.5.0 fails on some backups and columnstore tables (see
  troubleshooting.md). Prefer **1.7.0** (ArpeMSBackup 0.3.1): up to 1.6.8, PAGE-compressed tables with large page
  dictionaries and typed `xml` columns fail, or read wrong values (below). With clustered columnstore tables, use
  **1.7.4+** (ArpeMSBackup 0.8.1): up to 1.7.3, a `char` / `varchar` column could read wrong values, and deleted rows
  could come back on a database with accelerated database recovery.
- Backups read: full and copy-only full, uncompressed or compressed with **MS_XPRESS** or **ZSTD**
  (not QAT_DEFLATE), any `BLOCKSIZE` / `MAXTRANSFERSIZE`, SQL Server **2017, 2019, 2022, 2025**
  (Windows or Linux), several data files and filegroups.
- **Striped backups** (`BACKUP ... TO DISK = a, DISK = b, …`): name every stripe with a pattern
  (`--database "tpch_*.bak"`) or a `;` list (`"tpch_1.bak;tpch_2.bak;tpch_3.bak"`), in any order. An
  incomplete set, stripes of different backups or a lone stripe are refused, naming the missing stripes.
- A file holding several backups (`WITH NOINIT`): the [latest version](#differential-backups-167) it holds is
  read. Before 1.6.7, its last full backup, differentials ignored. Log backups written to it are applied with the
  `.trn` files of the chain, or `FASTBCP_APPLY_SOURCEDB_LOGS=true` (1.7.5+, [below](#log-backups-175)); before, never.
- Tables: heaps, clustered indexes, partitions, ROW / PAGE compression, LOBs (`(n)varchar(max)`,
  `varbinary(max)`, `text`, `ntext`, `image`, row-overflow), `xml`, sparse and persisted computed
  columns, and **clustered columnstore** (archive compression and open delta store included).
  `sql_variant` is exported as text.
- Since 1.7.0 (ArpeMSBackup 0.3.1): `xml` typed by an XML schema collection is read, its values written as SQL
  Server returns them (`12.5`, `2003-12-11Z`, `1.0E21`); `xml` text is escaped as SQL Server writes it (a carriage
  return `&#x0D;`, TAB / LF / CR in attribute values `&#x09;` / `&#x0A;` / `&#x0D;`). PAGE-compressed tables with
  many distinct values per page, or with values sharing no common prefix (hashes, codes), are read. Up to 1.6.8
  these failed (`page symbol … out of the dictionary`, `prefix longer than the anchor value`, `corrupt page
  dictionary`, `BINXML token 0xEA is not supported`), or read the next column wrong, or lost rows. Checked on every
  table and column of AdventureWorks2025 and AdventureWorksDW2025, as is, ROW and PAGE compressed, from
  uncompressed, MS_XPRESS and ZSTD backups: identical to SQL Server.
- **Refused**: tables with a `json` or `vector(n, float16)` column (SQL Server 2025, since 1.6.5): list the
  other columns in `--query`, or use `adbc_mssql`. Before 1.6.6, backups of **TDE** databases and
  **encrypted backups** (`WITH ENCRYPTION`) too. A damaged or truncated backup stops with an error, and so does
  any [backup that could be the newest and cannot be used](#backups-that-cannot-be-used).
- Source: `--sourceschema` + `--sourcetable`, or a `--query` limited to
  `SELECT * | col1, col2, … FROM [schema.]table` (no filter), with an optional final `ASOF(…)`
  ([point in time](#point-in-time-181), 1.8.1+).
- Parallel methods: `None` or `Physical` only (`Physical` resolves to `Pages`, see parallelism.md).
- Consistency: without log backups, a backup taken while the database was being written is read as its pages are;
  the transaction log in the backup is not replayed, unless `FASTBCP_APPLY_SOURCEDB_LOGS=true` (1.7.5+). A differential too: taken during writes, it can give other
  rows than a `RESTORE` of the same backups. For an exact image, back up while the table is quiet.
- Parquet types: since 1.6.5, the same Parquet as `adbc_mssql`, values and schema: `time(7)` and, since
  1.6.2, `datetime2(7)` and `datetimeoffset(7)` as microseconds, `geography` / `geometry` as WKB with
  GeoParquet metadata, `vector(n)` as a list of floats. To keep the SQL Server serialization of spatial columns:
  `--sourceconnectstring "adbc.arpemsbackup.path=<dir>;adbc.arpemsbackup.file=<file>;adbc.arpemsbackup.geospatial=varbinary"`
  (`wkb` writes plain WKB without the metadata). Check a pipeline fed by exports of an older version before
  upgrading.
- Speed (docs, degree 8, TPC-H `orders` 15M rows): about 5M rows/s from an uncompressed backup, vs
  3.3M rows/s with `adbc_mssql` and 1.4M rows/s with `mssql` on the live database; 2.1–2.6M rows/s from
  MS_XPRESS / ZSTD backups.
- Backups opened again (1.6.3+): the first export reads the structure of the backup and keeps it in a small
  index file, so the next exports open in milliseconds. It is on by default, for `backup_rman` too (1.6.4+).
  Directory: the local application data of the user, or `FASTBCP_INDEX_DIR` (1.6.6+) for an account without
  a usable home. A warning says when the index cannot be saved; the export still runs.
- Since 1.7.1 (ArpeMSBackup 0.5.0), a compressed backup is indexed in one pass instead of two (block tables and
  pages together), with unbuffered reads (`FILE_FLAG_NO_BUFFERING` / `O_DIRECT`), which helps most on a server
  whose memory is in use; `ARPEMSBACKUP_DIRECT_IO=0` goes back to the file cache. The data is also read faster
  (`orders_page`, 15M rows, PAGE + ZSTD, `-m Physical -p 4`, index saved: 1.75 s against 2.35 s with 1.7.0). An
  index saved by 1.7.0 is still reused. Since 1.7.3 (ArpeMSBackup 0.8.0), compressed full backups open faster.

### Differential backups (1.6.7+)

`backup_mssql` reads the **latest version** the files hold: the newest full backup, and the newest differential
taken from it. Always the **whole table**, not what changed. Nothing to set: give FastBCP the files.

| How the backups are stored | `--database` |
|---|---|
| One file each | A `;` list in any order, `"sales_full.bak;sales_diff.bak"`, or a pattern, `"sales_*.bak"` |
| Several days in one directory | A pattern, `"sales_*.bak"`: older backups can match too, only the latest version is read |
| One file, `WITH NOINIT` | The file, `"sales.bak"` |
| Striped | All the stripes of each backup, usually a pattern |

- FastBCP checks that the differential was taken from that full backup: names and order do not matter. A
  differential holds every change since its full backup, so one is enough.
- All the files must be backups of one database: `sales_*.bak`, not `*.bak`. Up to 1.7.4, all in the `--server`
  directory.
- Encrypted differentials work the same way, with the [key of their certificate](#encrypted-backups-166).
- The FastBCP logs give the settings (`Backup version to read : restore point "latest", restore mode "strict"`),
  **not the files read**. To be sure of what is read, name exactly the two files.

#### Backups that cannot be used

A backup that could be the newest and cannot be used **fails the export, naming it**, rather than reading older
data without saying so: a differential whose full backup is not among the files, a missing stripe, a backup
truncated, interrupted or still being written, a file matching the pattern that is not a backup, an encrypted
backup without its key, a file, filegroup or partial backup, backups of a database and of a restored copy of it.
A warning in the logs says what can be done. To change this without touching the command:

| Variable | Effect |
|---|---|
| `FASTBCP_BACKUP_RESTORE_MODE=best_effort` | The backup is skipped, and the newest usable version is read, **however old**. A warning at each export; the backups skipped go to the standard error output only, not to the FastBCP logs |
| `FASTBCP_BACKUP_RESTORE_POINT=full` | The last full backup of one backup, differentials ignored and several backups refused, as up to 1.6.6 |

The options `adbc.arpemsbackup.restore_mode` and `adbc.arpemsbackup.restore_point` in `--sourceconnectstring` do the
same, and win over the variables. Prefer fixing the files: both variables can read older rows.

#### Upgrading from 1.6.6

Measured on both versions. These **worked and now fail**, naming the backup:

| With these files | 1.6.6 | To read anyway |
|---|---|---|
| `WITH NOINIT` file whose newest differential has its full backup in another file | The older full backup of the file | Give both files, for the newest rows. `POINT=full` or `MODE=best_effort`, for the rows of 1.6.6 |
| `WITH NOINIT` file with a file, filegroup or partial backup after the full backup | The tables of that backup, from it; the other tables failed | `POINT=full`, as 1.6.6. `MODE=best_effort`, every table from the full backup, so older rows |
| `WITH NOINIT` file whose last differential lost the end of the file, after its data | The older full backup of the file | `POINT=full` or `MODE=best_effort`, for the rows of 1.6.6 |
| Full backup alone that lost the end of the file, after its data | Read | `POINT=full` only: `best_effort` has no other version to read and fails too. Check the file first: it was cut, or is still being copied |

These **read other rows**, or read what used to fail:

| With these files | 1.6.6 | 1.6.7 | To keep 1.6.6 |
|---|---|---|---|
| `WITH NOINIT` file with a full backup and differentials | The last full backup | Its newest differential: fresher rows | `POINT=full` |
| Pattern or list matching several complete backups of a database | Failed | The latest version among them | A narrower `--database` |

These **failed and still fail**, and `MODE=best_effort` now reads them: a file cut in the data of a backup with an
older complete full backup (the older version), several backups with the newest truncated or still being written (the
older version), a pattern also matching a file that is not a backup (without that file), backups of a database and of
a restored copy (the newest of the two, whichever database it is: prefer a narrower `--database`).

The first export from each backup reads its structure once more, as the format of the index changed.

### Log backups (1.7.5+)

Name the log backups (`.trn`) in `--database` with the full backup they follow, and its differential if any: the
table is read **as it is at the end of the last log backup**. The log is replayed on the pages read, as a `RESTORE`
does: a table updated, rebuilt, truncated, altered or even created after the full backup comes out as it is at the
end. Still no restore and no SQL Server.

```bash
./FastBCP \
  --connectiontype backup_mssql \
  --server "/var/opt/mssql/backup" \
  --database "sales_full.bak;sales_diff.bak;sales_log_*.trn" \
  --sourceschema "dbo" \
  --sourcetable "orders" \
  --directory "/export/orders" \
  --fileoutput "orders.parquet" \
  --parallelmethod "Physical" \
  --paralleldegree 8
```

| | |
|---|---|
| Log backups | The files named `*.trn` (any case) among the files `--database` names |
| Chain | The log backups must follow one another and the backup read, in any order of the files. Those written to the file of the full backup (`BACKUP LOG` to the same file) are applied too |
| Accelerated database recovery | The changes rolled back, and those of a transaction still open at the end of the log, are not read |
| Encrypted log backups | Read with the [key of their certificate](#encrypted-backups-166), as the backup |
| Parallel methods | `None` or `Physical` |

**The log held in the `.bak` files.** A full or differential backup carries the log written while it was taken, and a
`.bak` file can hold log backups written to it. Without `.trn` files, it is applied only with
`FASTBCP_APPLY_SOURCEDB_LOGS=true` (1.7.5+; `true` / `false`, any case; another value stops the run at startup):

| Files in `--database` | `FASTBCP_APPLY_SOURCEDB_LOGS` | The table is read |
|---|---|---|
| `.bak` only | Not set or `false` | As in the full backup and its differential (as up to 1.7.4) |
| `.bak` only | `true` | At the end of the log the `.bak` files hold |
| With `.trn` | Not set or `true` | At the end of the last log backup given |
| With `.trn` | `false` | At the end of the last log backup given, with a warning |

`adbc.arpemsbackup.restore_log=true` or `false` in `--sourceconnectstring` (1.7.4+) wins over the `.trn` files and over
the variable. To read a table **without** the log: leave the `.trn` files out (`"*.bak"`, not `"*"`) and the variable
unset, or `restore_log=false`. The FastBCP log says it at each export: `Backup log : applied
(adbc.arpemsbackup.restore_log=true): the tables are read as at the end of the log` or `Backup log : not applied: …`.

What cannot be replayed **fails the export, naming it**:

- a table changed by a transaction still open at the end of the log (without accelerated database recovery): give the
  log backup that holds its end,
- a `CREATE`, `DROP` or `ALTER` still open at the end of the log,
- a table loaded in bulk in the `BULK_LOGGED` recovery model,
- the log of a database under TDE: up to 1.8.x always. Since 1.9 (ArpeMSBackup 0.11+), its log backups taken
  `WITH COMPRESSION`, striped ones included, are read with the [key of the certificate](#encrypted-backups-166), as the
  full backup; an **uncompressed** TDE log backup is still refused, by name,
- a log backup `WITH ENCRYPTION` without its key.

Since 1.9 (ArpeMSBackup 0.13.0), the log replay also handles what accelerated database recovery has cleaned (neither
undone nor reported as a change), pages moved by `REORGANIZE` / `SHRINKFILE` while the log runs, pages the full backup
stored unformatted, and PAGE-compressed tables.

#### Point in time (1.8.1+)

`ASOF(…)` at the end of the `--query` reads the table **as it was at that moment**, for example just before a wrong
`DELETE`, as a `RESTORE … WITH STOPAT` would leave it, the transactions still open there undone:

```bash
./FastBCP \
  --connectiontype backup_mssql \
  --server "/var/opt/mssql/backup" \
  --database "sales_full.bak;sales_log_*.trn" \
  --query "SELECT * FROM dbo.orders ASOF(ts:2026-12-07T10:15:00)" \
  --directory "/export/orders_1015" \
  --fileoutput "orders.parquet" \
  --parallelmethod "Physical" \
  --paralleldegree 4
```

| Clause | Point |
|---|---|
| `ASOF(ts:YYYY-MM-DDTHH:MM:SS[.fff])` | A time, in the **local time of the database server**, not of the client and not UTC |
| `ASOF(lsn:<lsn>)` | A log sequence number, as `fn_dblog` writes it (`0000002E:00000191:0001`) or as the number in `msdb` |

- Give the full backup, its differential if any, and **every log backup up to the point**, with no gap. The database
  must be in the `FULL` recovery model; Change Data Capture is not needed.
- `None` or `Physical`; with `Physical`, every thread reads the same point. The table comes from the `--query`.
- Without a `--query`: `FASTBCP_BACKUP_RESTORE_POINT=ts:…` or `lsn:…`. The clause wins over the variable.
- Refused: `ASOF()` without a point or given twice, with a `restore_point` in `--sourceconnectstring`, with
  `FASTBCP_APPLY_SOURCEDB_LOGS=false`, or with another connection type (`backup_rman` included).
- Not supported: the log of a TDE database, In-Memory OLTP tables, a bulk load in the `BULK_LOGGED` model before the
  point.
- The log says it: `Backup log : applied (adbc.arpemsbackup.restore_log=true) up to the point in time ts:…`.

#### Changes of a table (1.7.3+)

Rather than the rows of a table, read **the changes committed in the log backups**, for an incremental load:
`adbc.arpemsbackup.read_mode` in `--sourceconnectstring`, with the directory and the files as driver options (the
list in double quotes, as it holds `;`), and no `--server` / `--database`:

```bash
./FastBCP \
  --connectiontype backup_mssql \
  --sourceconnectstring "adbc.arpemsbackup.path=/var/opt/mssql/backup;adbc.arpemsbackup.file=\"sales_full.bak;sales_log_1.trn;sales_log_2.trn\";adbc.arpemsbackup.read_mode=changes" \
  --sourceschema "dbo" \
  --sourcetable "orders" \
  --directory "/export/orders_changes" \
  --fileoutput "orders_changes.parquet" \
  --parallelmethod "None"
```

| `read_mode` | Rows |
|---|---|
| `changes` | Every change, in commit order |
| `net_changes` | One row per key, as it is at the end |
| `deletes` | The keys deleted |

- The rows start with four columns: `__action` (`I`, `U`, `D`), `__commit_lsn`, `__lsn`, `__commit_time`. Keep the
  highest `__commit_lsn` for the next run.
- The table needs a primary key. Whole rows are in the log for a table under Change Data Capture or replication, and
  for a clustered columnstore with a primary key; the deletes of any table with a primary key are read.
- Refused by name: no primary key, an update of a table that is not under Change Data Capture, a value stored out of
  the row (LOB), `TRUNCATE` / `ALTER` / `SWITCH`, log backups that do not follow the backup read.
- The log backups must be in files of their own. Parallel method `None` only. Never with the log applied
  (`restore_log=true`, `FASTBCP_APPLY_SOURCEDB_LOGS=true`).

#### Log events (1.9+)

To see **what happened** in the log (who deleted, truncated or dropped what, and when) rather than the rows, query
the driver's virtual tables with `--query`, method `None`. Since 1.9 (ArpeMSBackup 0.11+), with a `WHERE` and the
summary; the driver of 1.8.1 (ArpeMSBackup 0.10.1) already has `log_events`, without either.

```bash
./FastBCP \
  --connectiontype backup_mssql \
  --server "/var/opt/mssql/backup" \
  --database "sales_full.bak;sales_log_*.trn" \
  --query "SELECT * FROM arpemsbackup.log_events WHERE commit_time >= '2026-12-07 08:00:00' AND table_name = 'orders'" \
  --directory "/export/sales_events" \
  --fileoutput "events.parquet" \
  --parallelmethod None
```

| Table | One row per | Columns |
|---|---|---|
| `arpemsbackup.log_events` | delete, truncate or drop read from the log | `action`, `schema_name`, `table_name`, `object_id`, `rows`, `rows_inserted`, `begin_time`, `commit_time`, `commit_lsn`, `before_lsn`, `transaction_name`, `login_sid`, `transaction_id` |
| `arpemsbackup.log_events_summary` | time bucket × action × table (`adbc.arpemsbackup.events_bucket_seconds` in `--sourceconnectstring`, 60 by default) | `bucket_start`, `action`, `schema_name`, `table_name`, `object_id`, `events`, `rows`, `first_commit_time`, `last_commit_time`, `first_before_lsn`, `last_commit_lsn` |

- The events are streamed: the first rows come before the whole log is read.
- The `WHERE` is applied by the driver, and only this form is taken: `commit_time` (`=`, `>`, `>=`, `<`, `<=`,
  `BETWEEN 'a' AND 'b'`), `action`, `schema_name`, `table_name`, `object_id` (`=` or `IN`), joined by `AND`. Anything
  else is **refused**, not ignored, and so is an `action` that is not an event (`'INSERT'`).
- Give the full backup and its log backups (`.trn` in `--database`), as for the log replay.

### Encrypted backups (1.6.6+)

Backups `WITH ENCRYPTION` and backups of **TDE** databases, alone or together, are read with the private
key of the server certificate, still without SQL Server: AES 128, 192 and 256, Triple DES, compressed or
not, striped. A backup that is not encrypted ignores both parameters.

- `--user` (alias `--sourceuser`): the file of the private key: `.pvk`, `.pfx` / `.p12`, PEM or DER, or a
  `.cer` / `.crt` certificate with its private key next to it, under the same name. Several files separated
  by `;`: a backup `WITH ENCRYPTION` of a TDE database can use two certificates.
- `--password` (alias `--sourcepassword`): the password of that key, if it has one. Hidden in all logs.
- `backup_rman` does not use them: encrypted RMAN sets stay refused.
- Without the right key the export stops, and the message names the certificate by its thumbprint (the one
  `sys.certificates` shows). A wrong or missing password stops it too.

Export the key on the server that holds the certificate, as a PVK file, or a PFX file on SQL Server 2022+:

```sql
BACKUP CERTIFICATE MyCert TO FILE = 'C:\keys\MyCert.cer'
  WITH PRIVATE KEY (FILE = 'C:\keys\MyCert.pvk', ENCRYPTION BY PASSWORD = '<key password>');

BACKUP CERTIFICATE MyCert TO FILE = 'C:\keys\MyCert.pfx'
  WITH FORMAT = 'PFX', PRIVATE KEY (ENCRYPTION BY PASSWORD = '<key password>', ALGORITHM = 'AES_256');
```

Limits:

- SQL Server gives the files written by `BACKUP CERTIFICATE` to its service account alone: grant the account
  running FastBCP read access, or use `CERTPRIVATEKEY` and `CERTENCODED`, which return the same bytes.
- Keys in an EKM provider (`SERVER ASYMMETRIC KEY`) are not supported.
- An **uncompressed** backup of a TDE database taken while its key was being changed (`encryption_state` 4)
  is refused when the export reaches a page under the previous key. Take it again after the change, or
  `WITH COMPRESSION`, which reads normally.
- A non-ASCII password of a PVK file depends on the code page of the server: if it is reported as wrong,
  export the key with an ASCII password.
- Whoever has the private key can read the backups it opens, with no server involved. The index file holds
  no key and the key is needed at every export. Pass the password as a secret reference
  (`--sourcepassword '{secret:file:backup_cert}'`, 1.8.1+) or a shell variable.

## Oracle RMAN backup sets (`backup_rman`, 1.6.0+)

Reads a table straight from **RMAN backup sets**, without restoring them and without any Oracle
instance: on a backup server, from an archive, or for a database that no longer exists.

- `--server`: the **directory** holding the backup pieces (`/backup/rman/orcl`, `D:\Backups\RMAN`).
- `--database`: the **pieces**, by names, paths or patterns, several separated by `;`, quoted, in any order:
  `--database "full_*"`, `--database "db_*;ctl_*"`, `--database "l0/*;l1/**"`. Give every piece of the backup
  (the pieces of a multi-piece set, the sets of several channels or of `FILESPERSET`) and, with incremental
  backups, the whole chain. With several backups of the same files, the latest version of each datafile is read.
  See "Naming the pieces" below.
- **No credentials**: `--user`, `--password` and `--trusted` are not used; `--sourceconnectstring` only sets
  driver options (restore point and mode, 1.6.8+). The driver is licensed like the other ADBC FastDrivers
  (see environment.md, "License").
- Backups read: full backup sets (database, tablespaces, datafiles, PDBs), uncompressed or
  `AS COMPRESSED BACKUPSET` with **BASIC**, **LOW**, **MEDIUM** or **HIGH**; Oracle **19c, 21c, 23ai,
  26ai** on Linux x86-64; CDB (root and PDBs) and non-CDB; bigfile and smallfile tablespaces. `SECTION SIZE`
  and `COPIES 2` (1.6.8+). Archived log, control file and SPFILE pieces among the files are ignored (1.6.8+;
  before, archived log pieces made the open fail).
- Incremental backups (1.6.8+): levels 0 to 4, differential and cumulative, read with their level 0: the
  latest version, the whole table. See "Incremental backups" below. Up to 1.6.7: level 0 read like a full
  backup, level 1 refused (`is an incremental level 1 backup`).
- Image copies (`BACKUP AS COPY`, `RECOVER COPY` strategies) are not read.
- Tables: heap tables (chained and migrated rows, more than 255 columns, empty tables).
- **Refused**, with a message: encrypted backup sets (`SET ENCRYPTION`); a backup that could be the newest and
  cannot be used (1.6.8+, below); partitioned, index-organized,
  clustered, object, nested, temporary and external tables; tablespaces with a non-default block size;
  backups of big-endian platforms. LOB, `INTERVAL`, `ROWID` / `UROWID`, `JSON`, `VECTOR`, `XMLTYPE` and
  object columns: the table is refused, but its other columns can be exported by listing them in `--query`.
- Source: `--sourceschema` (the owner) + `--sourcetable`, or a `--query` limited to
  `SELECT * | col1, col2, … FROM [[container.]owner.]table` (no filter). A table of the root or of a PDB
  other than the only one: `CONTAINER.OWNER.TABLE` in `--query`.
- Parallel methods: `None` or `Physical` only (`Physical` resolves to `Pages`: ranges of the table's
  blocks, see parallelism.md).
- Consistency: a backup taken with the database open is read as its blocks are (redo not applied); a
  backup taken with the database mounted is consistent.
- Parquet types: the `adbc_oracle` mapping (NUMBER(p≤18,0) → int64, NUMBER(p,s) → decimal, NUMBER without
  precision → exact decimal text, DATE / TIMESTAMP(n) → timestamp with the unit of n, text → UTF-8).
- Speed (docs, a 1M-row table, degree 8, open included): under 1 s from an uncompressed, LOW, MEDIUM or
  HIGH backup; 6–7 s from a BASIC backup, or a HIGH backup of Oracle 19c. Since 1.7.2 (ArpeOraBackup 0.4.0),
  compressed backups open faster: 14.1 s against 47.8 s (Oracle 19c, BASIC, 15M rows, `Physical` on 4 threads); the
  first export from each RMAN backup after the upgrade reads its structure once more. 1.7.2 also fixes tables
  missing from some backups of a 19c pluggable database.

  ```bash
  ./FastBCP \
    --connectiontype backup_rman \
    --server "/backup/rman/orcl" \
    --database "full_*" \
    --sourceschema "SALES" \
    --sourcetable "ORDERS" \
    --directory "/export/orders" \
    --fileoutput "orders.parquet" \
    --parallelmethod Physical \
    --paralleldegree 8
  ```

### Naming the pieces (1.6.8+)

`--database` is a `;` list of entries, each relative to `--server` or absolute:

| Linux | Windows | Matches |
|---|---|---|
| `full_*`, `ORCL_??_*` | same | `*` and `?` within a name, in the `--server` directory |
| `l0/*` | `l0\*` | The files of the subdirectory `l0` |
| `l1/**` | `l1\**` | The files of `l1` and of all its subdirectories |
| `**` | `**` | Every file below `--server` |
| `**/ORCL_*` | `**\ORCL_*` | The files named `ORCL_*` in `--server` or any subdirectory |
| `l0` | `l0` | A directory named last stands for its files |
| `/backup/l0/*;/backup/l1/2026-11-*/*` | `D:\Backups\l0\*;D:\Backups\l1\2026-11-*\*` | Absolute paths, patterns included |

- Path separator: `/` on Linux (a `\` there is not a separator); on Windows `\` or `/`, both work. Write the
  command with the separator of the user's OS.
- Each entry must match at least one file, or the export fails: `no file matches 'l2/**'`. Check the
  spelling and the directory; a dropped entry is not silently ignored.
- A name starting with `.` is matched only by a pattern starting with `.`. `**` does not go down into a
  directory link it finds; a link named in the entry, or `--server` itself, is followed.
- The log gives the count: `Backup files : 42 file(s) matching 'l0/*;l1/**' in /backup/rman/orcl`.
- `backup_mssql` takes the same paths and `**` since 1.7.5; before, names or patterns in the `--server` directory only.
- Up to 1.6.7, an entry with a path separator failed (`no file matches`): names or patterns in `--server` only.

### Incremental backups (1.6.8+)

Give the level 0 and the incremental backups taken on it, or the whole directory: each datafile is read at its
**latest version**. Always the **whole table**, never only the changed rows. Nothing to set.

| How the backups are stored | `--database` |
|---|---|
| All in one directory | A pattern, `"ORCL_*"`, or `"*"`: older backups can match too, only the latest version is read |
| A directory per level | `"l0/*;l1/*"` (Windows: `"l0\*;l1\*"`) |
| A directory per day below each level | `"l0/*;l1/**"` (Windows: `"l0\*;l1\**"`) |
| Anywhere below `--server` | `"**"` |

- FastBCP checks that each incremental backup belongs to the chain: names and order do not matter, and a newer
  full or level 0 among the files starts a new chain. After a restore and `OPEN RESETLOGS`, the abandoned
  branch is not read.
- Redo is not applied: an incremental backup taken with the database open is read as its blocks are.
- A level 1 taken under heavy writes can fail a table, naming the block it lacks: the next level 1, taken at a
  quieter time, reads it.
- Reading through a chain costs little more than the level 0 alone (docs, 20M rows, 8 threads: 0.27 s → 0.34 s
  for a level 0 + 6 level 1, uncompressed); with BASIC compression a long chain costs more (5.2 s → 8.0 s with
  3 level 1). A cumulative backup or a new level 0 keeps it short.
- After a new incremental backup, only the new backup is opened in full: the level 0 already opened stays fast.

```bash
./FastBCP \
  --connectiontype backup_rman \
  --server "/backup/rman/orcl" \
  --database "l0/*;l1/**" \
  --sourceschema "SALES" \
  --sourcetable "ORDERS" \
  --directory "/export/orders" \
  --fileoutput "orders.parquet" \
  --parallelmethod Physical \
  --paralleldegree 8
```

#### RMAN backups that cannot be used

A backup that could be the newest and cannot be used **fails the export, naming it**, rather than reading older
data without saying so: an incremental backup whose level 0 or a level in between is not among the files (the
message names the backup needed: `its parent is not among the files given`), a set without one of its pieces or
still being written, an encrypted set. The tables of the other datafiles are read. A warning in the logs says what
can be done. The same variables as for `backup_mssql`:

| Variable | Effect with `backup_rman` |
|---|---|
| `FASTBCP_BACKUP_RESTORE_MODE=best_effort` | The backup is skipped, and the newest usable version is read, **however old**. The backups skipped go to the standard error output only |
| `FASTBCP_BACKUP_RESTORE_POINT=full` | The most recent full or level 0 backup of each datafile, the incremental backups ignored |

The options `adbc.arpeorabackup.restore_mode` and `adbc.arpeorabackup.restore_point` in `--sourceconnectstring`
do the same, and win over the variables. Prefer fixing the files: both variables can read older rows.

#### Upgrading from 1.6.7

Measured on both versions, Oracle 23ai:

| With these files | 1.6.7 | 1.6.8 | To keep 1.6.7 |
|---|---|---|---|
| One full or level 0 backup | Read | Same | — |
| A level 0 and incremental backups on it | Failed: `is an incremental level 1 backup` | The latest version: fresher rows | `POINT=full`: the level 0 |
| Incremental backups without their level 0 | Failed | Fails, naming the backup needed | — |
| A chain with a hole (a level missing, a newer one given) | Failed | Fails, naming the backup and what it needs | `MODE=best_effort`: the version before the hole |
| `--database` with a subdirectory (`l0/*`) | Failed: `no file matches` | Read | — |

Also on full backups: a set **without its last piece**, read short with no error up to 1.6.7, now fails, naming
it (`best_effort`: the version before it); a table truncated, then its tablespace backed up alone, read empty, is
now refused; a column added with a `DEFAULT` read `NULL` on the older rows, now its default; more than 64 pieces
and `COPIES 2` are read instead of refused; the tables of a dropped PDB are no longer listed.
