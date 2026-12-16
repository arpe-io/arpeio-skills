# FastBCP – Install, license, Docker, environment variables, logging

## Install

FastBCP is a self-contained .NET binary: `FastBCP.exe` on Windows, `FastBCP` on Linux. Download it after a
trial request at https://arpe.io/get-trial?product=FastBCP.

```powershell
Expand-Archive -Path .\FastBCP.zip -DestinationPath .\FastBCP
.\FastBCP.exe --version
```

```bash
unzip FastBCP.zip -d FastBCP && cd FastBCP
chmod +x FastBCP
./FastBCP --version
```

Supported OS:

- **Windows x64**: 10/11, Server 2012–2025 (including Core/Nano).
- **Linux x64 and ARM64**: RHEL 8–10, Debian 12, Ubuntu 20.04–24.10, Alpine, Amazon Linux 2023,
  SLES, and others.
- **macOS**: use Docker.

## License

- Default lookup (1.5+): `FastBCP.lic` in the **current directory**, then next to the executable
  (before 1.5: next to the executable only).
- Otherwise, `--license` accepts a file path, an HTTP(S) URL, or the license content:
  ```bash
  ./FastBCP ... --license "/opt/fastbcp/FastBCP.lic"
  ./FastBCP ... --license "$FASTBCP_LICENSE"        # content held in a shell variable
  ```
  ```powershell
  .\FastBCP.exe ... --license $env:FASTBCP_LICENSE
  ```
- **A license file is always required, including for the free trial** (the trial request at
  https://arpe.io/get-trial?product=FastBCP sends a 30-day license file). Since 1.5 the build-date trial
  and the trial token embedded for the ADBC drivers are gone. The only way to run without `--license`
  is a file named exactly `FastBCP.lic` in the current directory or the executable's directory.
  `--help` and `--version` run without a license.
- One license file can hold several blocks (FastBCP, ADBC drivers, other products), each followed by its
  signature, in any order (1.5+). FastBCP forwards every `ARPE ADBC DRIVER LICENCE` block to the ADBC
  drivers inline. A driver license of your own (`arpeio.adbc.license` / `LicenseFile` in
  `--sourceconnectstring`, or `ARPEIO_ADBC_LICENCE` / `ARPEIO_ADBC_LICENCE_FILE`) wins.
- `adbc_*`, `backup_mssql` and `backup_rman` need an ADBC driver block (or one of those variables) since 1.5:
  without it FastBCP stops with exit code 99, no more trial fallback.
- Exit codes (1.5+): **99** = no license, invalid signature, or missing ADBC block; **100** = license
  expired past its grace period. Otherwise check the file name and location (or the `--license` value)
  and the expiry date, then contact arpe.io.

## Docker

Image `arpeio/fastbcp`:

- Tags: `latest`, or `vX.Y.Z` (pin a version in production).
- Base image `debian:trixie-slim`; entrypoint `/usr/local/bin/FastBCP`.
- Volumes: `/config` (settings), `/data`, `/work`, `/logs`. Passwords (1.8.1+): mount the secret in `/run/secrets` and
  pass `--password '{secret:file:<name>}'` ([secrets.md](secrets.md)).
- Pass the **license content** with `--license`, not a host path (or mount the file, e.g. from a Kubernetes Secret,
  and give its path in the container).
- Runs as user `fastbcp` (uid / gid **10001**), working directory `/work`. The entrypoint is the binary, with no
  shell: environment variables in arguments are not expanded inside the container.

```bash
export licenseContent=$(cat ./FastBCP.lic)
docker run --rm \
  -e AWS_ACCESS_KEY_ID -e AWS_SECRET_ACCESS_KEY -e AWS_REGION \
  arpeio/fastbcp:latest \
  --connectiontype "mssql" \
  --server "host.docker.internal,1433" \
  --user "$FASTBCP_USER" --password "$FASTBCP_PASSWORD" \
  --database "tpch_test" \
  --query "SELECT * FROM dbo.orders WHERE year(o_orderdate)=1998" \
  --directory "s3://my-bucket/exports/" \
  --fileoutput "orders.parquet" \
  --parallelmethod "Ntile" --distributekeycolumn "o_orderkey" --paralleldegree 12 \
  --merge false \
  --license "$licenseContent"
```

- Inside a container, `localhost` is the container itself. Use `host.docker.internal` (Docker Desktop)
  or the host's IP to reach a database on the host.
- For local output, mount a volume and write to it: `-v /srv/exports:/data … --directory "/data"`.
- Prefer `--env-file`, Docker/Compose/Kubernetes secrets or managed identities over inline values,
  and keep the license out of shell history.
- `docker run --rm arpeio/fastbcp:latest` with no arguments prints the help.

### Backup sources in a container

For `backup_mssql` / `backup_rman`, mount the backups **read-only** and give the index of the backups a volume of its
own (`FASTBCP_INDEX_DIR`, 1.6.6+), so the next exports open them in milliseconds. The index directory must be
writable by uid 10001: a new Docker named volume is owned by root, so change its owner once, or every run warns
`Backup index not saved` and indexes the backups again.

```bash
docker volume create fastbcp-index
docker run --rm --user root --entrypoint chown \
  -v fastbcp-index:/index \
  arpeio/fastbcp:latest 10001:10001 /index
docker run --rm \
  -v /var/opt/mssql/backup:/backups:ro \
  -v fastbcp-index:/index \
  -v fastbcp-data:/data \
  -e FASTBCP_INDEX_DIR=/index \
  arpeio/fastbcp:latest \
  --connectiontype "backup_mssql" --server "/backups" --database "tpch_test_*.bak" \
  --sourceschema "dbo" --sourcetable "orders" --directory "/data/orders" \
  --fileoutput "orders.parquet" --parallelmethod "Physical" --paralleldegree 4 \
  --license "$licenseContent"
```

With log backups (1.7.5+), add them to `--database`: `"sales_full.bak;sales_log_*.trn"`.

**Kubernetes** (docs, "Kubernetes" page): run FastBCP as a `Job` (`backoffLimit: 0`, `restartPolicy: Never`) or a
`CronJob`. Mount the license from a Secret as a file (`--license /secrets/fastbcp/FastBCP.lic`); pass the
database credentials as environment variables from a Secret and write, in `args`, `$(DB_USER)` for the user (Kubernetes
expands it; there is no shell) and, since 1.8.1, `"{secret:env:DB_PASSWORD}"` for the password, which FastBCP reads
itself (before, `$(DB_PASSWORD)`, which shows the password in the process arguments); quote numbers and booleans in
`args`. Cloud credentials:
`envFrom` a Secret (`S3_ENDPOINT` for S3-compatible storage). Backup sources: the backup share as a read-only
`PersistentVolumeClaim` (`ReadOnlyMany`), the index on its own claim, `FASTBCP_INDEX_DIR=/index`, and
`securityContext.fsGroup: 10001` so that uid 10001 can write it. FastBCP reads mounted files and environment variables
(secrets.md), not Vault or a cloud secret manager:
External Secrets Operator (fills the Kubernetes Secret, the Job is unchanged), the Secrets Store CSI Driver (a
`csi` volume) or the Vault Agent Injector (a file in `/vault/secrets`, with `agent-pre-populate-only: "true"` so
the Job completes; the agent writes the file name in lowercase) bring the license, and the passwords, to the pod.

The same image is used by the Airflow (DockerOperator) and Kestra (Docker Run) integrations. A
PostgreSQL extension, `pg_fastbcp`, can also run FastBCP from SQL (PG 15–18).

## Environment variables read by FastBCP

| Variable | Default | Purpose |
|---|---|---|
| `FASTBCP_DBPARTITION_TARGET_MODE` | `CHUNK` | `CHUNK` / `HIVE` file layout for `DBPartition` (1.3+) |
| `FASTBCP_TTU_PATH` | not set | Linux, `adbc_teradata` legacy-port logon only (1.4+): Teradata Tools and Utilities client directory, e.g. `/opt/teradata/client/20.00`. Give the versioned client folder, not just `libcliv2.so` |
| `FASTBCP_RGSIZE` | `max(2^18/sqrt(degree), 64000)` | Parquet row group size (rows). Lower it to reduce memory |
| `FASTBCP_DATEFORMAT` | `yyyy-MM-dd` | How dates are written in the queries sent to the source by `DataDriven` and `Timepartition`: `yyyy-MM-dd` or `yyyyMMdd`, nothing else. Not the format of CSV dates: that is `--dateformat` |
| `FASTBCP_GEOPARQUET_VERSION` | `1.1` | `adbc_*` / `backup_mssql` Parquet (1.8.1+): `1.1` or `2.0` (native `GEOMETRY` / `GEOGRAPHY` types). Another value stops the run |
| `FASTBCP_SOURCE_STRICT_SECURITY` | `default` | `adbc_*` (1.8.1+): TLS profile of the source connection, `pqc`, `cnsa2` or `cnsa1` (connections.md, "TLS profiles") |
| `FASTBCP_SECRETS_STORE`, `FASTBCP_SECRETS_FILE_DIR`, `FASTBCP_SECRETS_KEEPASS_FILE`, `FASTBCP_SECRETS_KEEPASS_KEY`, `FASTBCP_SECRETS_KEEPASS_PASSWORD` | not set | Secret stores (1.8.1+): see [secrets.md](secrets.md) |
| `FASTBCP_CLOUD_ISBUFFERED` | `False` | Buffer cloud uploads through a temp file (recommended for ADLS/OneLake) |
| `FASTBCP_TMPPATH` | system temp | Temp dir for buffered uploads |
| `FASTBCP_CLOUD_MAXUPLOADTHREAD_PER_STREAM` | 8 (method None) / 2 | Upload threads per output stream |
| `FASTBCP_UID_STRING_CASING` | `lower` | Casing of GUID/UUID values written as strings (`lower` / `upper`) |
| `FASTBCP_INDEX_DIR` | driver default | `backup_mssql`, `backup_rman` (1.6.6+): directory of the backup index, for an account without a usable home. Must be fully qualified: on Windows, `C:index` and `\index` stop the run at startup. Need not exist. `index_dir` in `--sourceconnectstring` wins. Default: `%LOCALAPPDATA%\ArpeMSBackup\index` and `ArpeOraBackup\index` on Windows, `$XDG_CACHE_HOME/arpemsbackup/index` or `~/.cache/arpemsbackup/index` (same with `arpeorabackup`) on Linux |
| `FASTBCP_BACKUP_RESTORE_POINT` | `latest` | `backup_mssql` (1.6.7+) and `backup_rman` (1.6.8+). `latest`: `backup_mssql` reads the newest full backup and the newest differential taken from it; `backup_rman`, per datafile, the newest full or level 0 and the incremental backups on it. `full`: `backup_mssql`, the last full backup of one backup, differentials ignored and several backups refused, as up to 1.6.6; `backup_rman`, the most recent full or level 0 of each datafile, incrementals ignored. So possibly older rows. `backup_mssql` only: `ts:<time>` or `lsn:<lsn>`, the table at a point in time (1.8.1+, connections.md), `asof:<time>`, the newest backup finished at that time, `set:<uuid>`, one backup set. Another value stops the run at startup. `adbc.arpemsbackup.restore_point` / `adbc.arpeorabackup.restore_point` in `--sourceconnectstring` wins |
| `FASTBCP_BACKUP_RESTORE_MODE` | `strict` | `backup_mssql` (1.6.7+) and `backup_rman` (1.6.8+): `strict` fails the export on a backup that could be the newest and cannot be used, naming it; `best_effort` skips it and reads the newest usable version, however old (a warning at each export; what was skipped goes to the standard error output only). Another value stops the run at startup. `adbc.arpemsbackup.restore_mode` / `adbc.arpeorabackup.restore_mode` in `--sourceconnectstring` wins |
| `FASTBCP_APPLY_SOURCEDB_LOGS` | `false` | `backup_mssql` (1.7.5+): `true` applies the log the `.bak` files hold (written during the backup, or log backups written to the file): the table at the end of that log. `.trn` files in `--database` are applied whatever it says (`false` warns). `true` / `false` in any case; another value stops the run at startup. `adbc.arpemsbackup.restore_log` in `--sourceconnectstring` (1.7.4+) wins. Never with `adbc.arpemsbackup.read_mode` |
| `FASTBCP_ADBC_BATCHCELLS` | `500000` | ADBC fetch batch size, in cells |
| `FASTBCP_ADBC_ENCRYPTION`, `FASTBCP_ADBC_DATA_INTEGRITY` | negotiated | Oracle ADBC network encryption / integrity override |
| `ARPEIO_ADBC_LICENCE`, `ARPEIO_ADBC_LICENCE_FILE` | not set | ADBC driver license content / file; overrides the ADBC block of the FastBCP license file |
| `ARPEMSSQL_CONNECT_SPACING_MS` | `50` | `adbc_mssql` (1.5+): delay between parallel connections |
| `FASTBCP_SYSTEMINFO_COLLECT` | `False` | Collect system info during the run |
| `FASTBCP_PERFORMANCE_COLLECT` | `False` | Collect performance info during the run |
| `FASTBCP_ECOQOS` | not set | Windows (1.6.0+): `1` keeps FastBCP under Windows' power policy. By default FastBCP asks for full speed, so a run without a window (scheduled task, service, orchestrator) is not kept on the efficiency cores (about 3× faster on a hybrid CPU) |

Also read: the cloud provider variables (see [outputs.md](outputs.md)) and, for PostgreSQL,
`PGUSER`/`PGPASSWORD`/`PGPASSFILE`/`PGSSLROOTCERT`. For Oracle, `TNS_ADMIN`.

Set them with `export NAME=value` (bash) or `$env:NAME = "value"` (PowerShell) before running.

## Logging

- Console logging is always on. `--loglevel Debug` gives detailed diagnostics.
- `FastBCP_Settings.json` (Serilog; capital `S`, which matters on Linux) adds sinks. FastBCP looks for it in the
  working directory, then
  next to the executable, or at the path given by `--settingsfile`.
  - **Console**, **File** (rolling, JSON); file paths can use `{logdate}`, `{logtimestamp}`,
    `{sourcedatabase}`, `{sourceschema}`, `{sourcetable}`, `{filename}`, `{runid}`, `{traceid}`.
  - **Database**: SQL Server (`MSSqlServer`) or PostgreSQL. The log table is created automatically,
    with no indexes and no purge. If the log database is unreachable, the run fails.
  - **OpenTelemetry**: configured in the settings file or with `OTEL_EXPORTER_OTLP_ENDPOINT`.
    Use `--traceparent` to join an upstream trace.
- Level: `MinimumLevel` in the settings file; `--loglevel` on the command line overrides it.
- Passwords (from `--password` or `--sourceconnectstring`) are masked in every sink. Up to 1.7.5, a password inside a
  `uri=` was logged in clear: change it if those logs are shared. A secret reference is logged as its name.
- Always set `--runid` from the scheduler (Airflow run id, SQL Agent job id…) to correlate logs.

Minimal settings file (console + daily rolling JSON files):

```json
{
  "Serilog": {
    "Using": ["Serilog.Sinks.Console", "Serilog.Sinks.File"],
    "MinimumLevel": "Information",
    "WriteTo": [
      { "Name": "Console" },
      {
        "Name": "File",
        "Args": {
          "path": "Logs/FastBCP_.json",
          "formatter": "Serilog.Formatting.Compact.CompactJsonFormatter, Serilog.Formatting.Compact",
          "rollingInterval": "Day",
          "retainedFileCountLimit": 10
        }
      }
    ]
  }
}
```

The docs have full samples (Console + File + SQL Server/PostgreSQL sinks):
https://fastbcp-docs.arpe.io/latest/documentation/logging/examples
