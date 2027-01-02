# FastTransfer – Install, license, Docker, environment variables, logging

## Install

FastTransfer is a self-contained .NET 10 binary: `FastTransfer.exe` on Windows, `FastTransfer` on Linux.
It embeds its own .NET runtime and libraries, so updating the .NET runtime on the server does not patch
it: replace the binary (e.g. 0.18.1 or later for the October 2026 .NET security fixes).
Download it after a trial request at https://arpe.io/get-trial?product=FastTransfer. The zip also holds a
`README.md` describing the options of that exact version.

```powershell
Expand-Archive -Path .\FastTransfer.zip -DestinationPath .\FastTransfer
.\FastTransfer.exe --version
```

```bash
unzip FastTransfer.zip -d FastTransfer && cd FastTransfer
chmod +x FastTransfer
./FastTransfer --version
```

On Linux the distribution's **ICU and OpenSSL 3** libraries are needed (Debian 12: `libicu72 libssl3`);
minimal images often lack them, and without OpenSSL FastTransfer aborts with a .NET trace at the license
check. The Docker image has them.

A real-time antivirus may scan the whole executable (about 250 MB: it holds its runtime and its
database drivers) each time it starts. On a Windows machine this added 1.2 to 1.5 seconds to every
launch, `--version` included, against about 0.1 second with real-time scanning off; it matters mostly
when many short transfers are chained. To avoid it, exclude from real-time scanning the folder of the
executable, and the folder its files are extracted to on the first launch: `%TEMP%\.net\FastTransfer`
on Windows, `$HOME/.net/FastTransfer` on Linux, or the folder set in `DOTNET_BUNDLE_EXTRACT_BASE_DIR`.
The first launch after an installation or an upgrade extracts about 300 files (240 MB) there, and can
take from a few seconds to a few minutes when an antivirus scans each of them.

Supported OS:

- **Windows x64**: 10/11, Server 2012–2025.
- **Linux x64 and ARM64**: RHEL 8–10, Debian 12, Ubuntu 20.04–24.10, Alpine, Amazon/Azure Linux, SLES,
  and others.
- **macOS**: use Docker.

| Sources and targets | Windows x64 | Linux x64 | Linux ARM64 |
|---|---|---|---|
| SQL Server, PostgreSQL, Oracle, MySQL, Netezza, ClickHouse, DuckDB; `odbc` source | ✓ | ✓ | ✓ |
| SAP HANA, Teradata | ✓ | ✓ | – |
| `oledb` source (and `msoledbsql`, `nzoledb`) | ✓ | – | – |
| ADBC (`adbc_mssql`, `adbc_pgsql`, `adbc_oracle`, `adbc_netezza`, `adbc_db2`, `adbc_teradata`, 1.0+; `adbc_informix`, 1.3+) | ✓ | ✓ | – |
| Backup sources (`backup_mssql`, `backup_rman`), to an `adbc_*` target (or `duckdb`, 1.4+), 1.1+ | ✓ | ✓ | – |
| Remote DuckDB (`quack:`), 1.4+ | ✓ | ✓ | – |

Embedded drivers: ClickHouse, DuckDB, SQL Server, MySQL, Netezza, Oracle, PostgreSQL, SAP HANA,
Teradata, and since 1.0 the Arpe ADBC drivers (ArpeMSSQL, ArpePGSQL, ArpeOracle, ArpeNetezza, ArpeDb2,
ArpeTeradata; ArpeInformix since 1.3), and since 1.1 the backup drivers (ArpeMSBackup, ArpeOraBackup). Others need an ODBC or
OLE DB driver installed.

## License

- Default lookup: `FastTransfer.lic` in the working directory, then next to the executable (0.18.2+;
  before, pass `--license` with the full path).
- `--license` accepts a file path, a UNC path, an HTTP(S) URL, or the license content:
  ```bash
  ./FastTransfer ... --license "/opt/fasttransfer/FastTransfer.lic"
  ./FastTransfer ... --license "$FT_LICENSE"          # content held in a shell variable
  ```
- **A license file is always required, including for the free trial** (the trial request at
  https://arpe.io/get-trial?product=FastTransfer sends one, valid 30 days). There is no license-free
  trial mode: only `--help` and `--version` run without a license. The only way to run without
  `--license` is a file named exactly `FastTransfer.lic` in the working directory or in the executable's
  directory.
- The file can hold several blocks, in any order: `FASTTRANSFER`, and other products' blocks
  (MigratorXpress, ADBC drivers…). **`adbc_*` runs (1.0+) also need the ARPE ADBC DRIVER block**: put it
  in the same file, or give it to the drivers with `License=<file>` in the connection string or the
  `ARPEIO_ADBC_LICENCE_FILE` environment variable (see connections.md). A backup source (1.1+) loads
  into an `adbc_*` target, so the same applies.
- License errors: exit code 99 = no or invalid license (or no ADBC block for an `adbc_*` run), 100 =
  license expired. Check the file name and location (or the `--license` value) and the expiry date, then
  contact arpe.io.

## Docker

Image `arpeio/fasttransfer`:

- Tags: `latest`, or `vX.Y.Z` (pin a version in production). Images are rebuilt weekly for security patches.
- Base image `debian:trixie-slim`; entrypoint `/usr/local/bin/FastTransfer`.
- Volumes: `/config` (settings files), `/data` (input files), `/work` (working directory), `/logs`.
- Pass the **license content** with `--license "$licenseContent"`.

```bash
export licenseContent=$(cat ./FastTransfer.lic)
docker run --rm \
  -v /local/data:/data \
  arpeio/fasttransfer:latest \
  --sourceconnectiontype "duckdbstream" \
  --sourceserver ":memory:" \
  --query "SELECT * FROM read_csv('/data/lineitem*.CSV')" \
  --targetconnectiontype "msbulk" \
  --targetserver "host.docker.internal,1433" \
  --targetuser "$FT_TARGET_USER" --targetpassword "$FT_TARGET_PASSWORD" \
  --targetdatabase "tpch_test" --targetschema "dbo" --targettable "lineitem" \
  --parallelmethod "Random" --distributekeycolumn "l_orderkey" \
  --mapmethod "Name" --loadmode "Truncate" --degree 16 \
  --license "$licenseContent"
```

- Inside a container, `localhost` is the container. Use `host.docker.internal` or the host IP to reach a
  database on the host. Integrated (trusted) auth generally doesn't work from a Linux container; use SQL
  logins.
- File paths in `read_*` are container paths (`/data/...`): mount the folder with `-v`.
- 1.2+: rather than a password expanded on the command line, mount the secret under `/run/secrets`
  (Docker Compose `secrets:`, a Kubernetes secret volume) and pass `--targetpassword '{secret:file:<name>}'`;
  the license file can be mounted the same way and given as `--license /run/secrets/<name>` (secrets.md).
- `docker run --rm arpeio/fasttransfer:latest '-?'` prints the help.

Integrations: Airflow (DockerOperator), Kestra (Docker Run), the `pg_fasttransfer` PostgreSQL extension
(PG 15–18), and FastWrappers-TSQL for SQL Server (`dbo.xp_RunFastTransfer_secure`).

## Environment variables read by FastTransfer

| Variable | Applies to | Default | Purpose |
|---|---|---|---|
| `FASTTRANSFER_LOADSTEPTIMEOUT_MINUTES` | `msbulk`, `orabulk` | `60` | Timeout of a bulk load step, in minutes. Raise it for very large loads (0.17+) |
| `FASTTRANSFER_LOADSTEPTIMEOUT_MINUTES` | `adbc_*` (1.0+) | no limit | When set, becomes the drivers' timeout on both ends: the longest wait on a silent server, and for PostgreSQL and Netezza the longest a statement may run. A timeout already in the connection string is kept |
| `FASTTRANSFER_LOADSTEPTIMEOUT_MINUTES` | DuckDB to DuckDB (1.4+) | no limit | When set, stops the load after that time |
| `FASTTRANSFER_DUCKDB_STORAGE_VERSION` | `duckdb` target (1.4+) | `2.0` | Format of a new `.duckdb` file, the oldest DuckDB that opens it: `1.0`, `1.2`, `1.3`, `1.4`, `1.5`, `2.0` |
| `FASTTRANSFER_TERADATA_STAGING_TABLE` | `teradata`, `adbc_teradata` targets (1.4+) | `permanent` in parallel, else `volatile` | How the target is loaded: `none` (directly, much slower on a table with a primary index), `volatile` (a volatile table per stream; needs spool space), `permanent` (tables `FT_staging_...` created in the target database, then one `INSERT ... UNION ALL`; falls back to `volatile` when they cannot be created). Any other value stops the run |
| `FASTTRANSFER_MERGE_TEMP_TABLE_TYPE` | `--loadmode Merge` (1.5+) | `auto` | Staging table of the merge: `volatile` (temporary table of the session, refused with a parallel method), `permanent` (ordinary table, dropped at the end), `global_temporary` (SQL Server `##`, Oracle, Db2, SAP HANA, Teradata), `auto` (`volatile` without a parallel method, `permanent` with one) |
| `FASTTRANSFER_MERGE_TEMP_TABLE_SCHEMA` | `--loadmode Merge` (1.5+) | schema of the target | Schema (database on MySQL, ClickHouse, Teradata) of the `permanent` and `global_temporary` staging tables. It must exist |
| `FASTTRANSFER_MERGE_TEMP_TABLE_DATASPACE` | `--loadmode Merge` (1.5+) | default of the database | Where they are stored: tablespace (Oracle, PostgreSQL, MySQL, Db2), filegroup (SQL Server), dbspace (Informix), storage policy (ClickHouse) |
| `FASTTRANSFER_SORTEDINPUT` | `msbulk` | `false` | `true` tells SQL Server bulk copy the input is sorted on the clustered index (partitioned target: on the partition column) (0.17+). Since 0.18 also forces the hint that `DataDriven` / `DBPartition` / `Timepartition` skip on rowstore clustered targets (see parallelism.md) |
| `FASTTRANSFER_DATEFORMAT` | any source, `Timepartition` only | `yyyy-MM-dd` | Format of the date bounds sent to the source: `yyyy-MM-dd` or `yyyyMMdd`; any other value stops FastTransfer (0.18+) |
| `ARPEIO_ADBC_LICENCE_FILE` | `adbc_*` (1.0+) | – | Licence file handed to the ADBC drivers; takes precedence over the ADBC block of `--license` |
| `FASTTRANSFER_ADBC_SSLMODE` | `adbc_pgsql`, `adbc_netezza`, source and target (1.1+) | driver default | TLS mode of the connections: `disable`, `prefer`, `require`, `verify-ca` or `verify-full`; any other value stops the run before it connects. An `sslmode` already in the connection string is kept |
| `FASTTRANSFER_INFER_DEFAULT_STRING_MAXSIZE` | `--loadmode Create` (1.1+) | `256` | Length of a text column with no declared length, in `fast` and `allvarchar`: from 1 to the largest bounded text length of the target, or `max` for the unbounded type |
| `FASTTRANSFER_INFER_STRING_MARGIN` | `--loadmode Create --inferdatatype best` (1.1+) | `0` | Margin added to a measured text length: a number of characters (`50`) or a factor from `2x` to `10x` |
| `FASTTRANSFER_INFER_SAMPLE_PERCENT` | `--loadmode Create --inferdatatype best` (1.1+) | `100` | Percentage of the source read by the profiling scan |
| `FASTTRANSFER_BACKUP_RESTORE_MODE` | `backup_mssql`, `backup_rman` (1.1+) | `strict` | `best_effort` reads the newest usable version instead of stopping on a backup that cannot be used |
| `FASTTRANSFER_BACKUP_RESTORE_POINT` | `backup_mssql`, `backup_rman` (1.1+) | `latest` | `full` reads the last full (or level 0) backup and ignores the differential and incremental ones. From 1.1.6: `set:<id>` (one backup set), `asof:<time>` (newest backup at or before), and for `backup_mssql` `lsn:<lsn>` / `ts:<time>` (a point in time, the log applied up to it) |
| `FASTTRANSFER_INDEX_DIR` | `backup_mssql`, `backup_rman` (1.1+) | user cache directory | Directory of the backup indexes (a fully qualified path) |
| `FASTTRANSFER_SOURCE_STRICT_SECURITY` / `FASTTRANSFER_TARGET_STRICT_SECURITY` | every `adbc_*` source / target (1.1.6+) | not set | TLS profile of that end: `default`, `pqc` (post-quantum ML-KEM), `cnsa2`, `cnsa1`. A `tls_profile` in the connection string wins; otherwise the host-wide `ARPEIO_ADBC_TLS_PROFILE` applies. Ignored with a warning on a native type |
| `FASTTRANSFER_SECRETS_STORE` | secret references (1.2+) | `wincred` on Windows, `file` on Linux | Store of `{secret:<path>}` written without a store: `env`, `wincred`, `keepass` or `file`; 1.3+: `keyring`, `bao` |
| `FASTTRANSFER_SECRETS_KEEPASS_FILE` | `keepass` store (1.2+) | – | The KeePass database (`.kdbx`) |
| `FASTTRANSFER_SECRETS_KEEPASS_KEY` | `keepass` store (1.2+) | `password` when a master password is given, else `useraccount` on Windows | `password`, `keyfile:<path>`, `useraccount` (Windows), or several joined by `+` |
| `FASTTRANSFER_SECRETS_KEEPASS_PASSWORD` | `keepass` store (1.2+) | – | The master password, or a reference to it in another store (`{secret:wincred:KeePassMaster}`). Never in a file |
| `FASTTRANSFER_SECRETS_FILE_DIR` | `file` store (1.2+) | `$CREDENTIALS_DIRECTORY`, else `/run/secrets` | Directory of the secret files |
| `FASTTRANSFER_SECRETS_BAO_ADDR` / `_TOKEN` / `_NAMESPACE` / `_CACERT` | `bao` store (1.3+) | `BAO_*`, else `VAULT_*`; token also from `~/.vault-token` | OpenBao / HashiCorp Vault address, token (or a reference to it), namespace, trusted authorities (secrets.md) |

Details: parameters.md for the `FASTTRANSFER_INFER_*` variables, connections.md for TLS, the TLS profiles
and the backup variables, secrets.md for the `FASTTRANSFER_SECRETS_*` variables (they win over the
`Secrets` section of the settings file). An invalid value of one of these 1.1 variables stops the run when it applies (the
`FASTTRANSFER_INFER_*` ones are ignored, with a warning, without `--loadmode Create`).

```bash
export FASTTRANSFER_LOADSTEPTIMEOUT_MINUTES=120
```

```powershell
$env:FASTTRANSFER_LOADSTEPTIMEOUT_MINUTES = "120"
```

(cmd.exe: `set FASTTRANSFER_LOADSTEPTIMEOUT_MINUTES=120`)

## Logging

- Console logging is always on. `--loglevel debug` gives detailed diagnostics; `verbose` is even more
  detailed.
- `FastTransfer_Settings.json` (Serilog) adds sinks. FastTransfer looks for it in the working directory,
  then next to the executable (1.4+: before, only the working directory), or at the path given by
  `--settingsfile`. If none is found, it logs to the
  console only. On Linux the name is case-sensitive.
  - **Console**, **File**, **Map**: file paths can use `{logdate}`, `{logtimestamp}`, `{sourcedatabase}`,
    `{sourceschema}`, `{sourcetable}`, `{filename}`, `{runid}`, `{traceid}`.
  - **Database**: SQL Server (connection string key `MS_FastTransferLogs`) or PostgreSQL
    (`PG_FastTransferLogs`). If the log database is unreachable, FastTransfer fails and refuses to continue.
- `MinimumLevel` in the settings file sets the level; `--loglevel` overrides it. `Fatal` is only available
  through the settings file.
- Passwords are masked in all sinks. A secret reference (1.2+) is logged by its name, never its value:
  `Target password : secret wincred:DWH_PROD_loader`.
- With `adbc_*` (1.0+), the drivers' warnings (licence about to expire, password sent without TLS…) go to
  the same sinks, labelled with the connection type (`WARN adbc_db2 driver: …`).
- Set `--runid` from the scheduler to correlate runs.

Full settings samples: https://fasttransfer-docs.arpe.io/latest/documentation/logging/examples
