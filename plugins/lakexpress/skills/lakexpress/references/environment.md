# LakeXpress – Install, license, FastBCP, LakeXpress DB, logging, exit codes

## Install

- Native binaries: `LakeXpress` (Linux x64, `chmod +x LakeXpress`) and `LakeXpress.exe` (Windows x64).
  One package per platform, `LakeXpress-Full-linux-x64.zip` / `LakeXpress-Full-win-x64.zip`, for the
  trial and for subscriptions (the license file makes the difference). Trial:
  https://arpe.io/get-trial?product=LakeXpress emails the download link and a 30-day license file.
  Unzip anywhere, then save the license (see License).
- `./LakeXpress --version` → e.g. `LakeXpress 0.6.4 (build 2026-11-11T08:27:18Z)`. `./LakeXpress --help`,
  `./LakeXpress config create --help`.
- Archive: the binary, `README.txt`, SBOM files (CycloneDX JSON/XML + SHA-256) and
  `engine/FastBCP[.exe]`.
- Install guide: https://lakexpress-docs.arpe.io/latest/installation

## FastBCP

- Bundled in `engine/` (FastBCP 1.8.1 since 0.7.1; 1.7.1 in 0.6.12 to 0.7.0; 1.6.8 in 0.6.5 to 0.6.11;
  1.4.0 in 0.6.0 to 0.6.4), found automatically. The LakeXpress license
  licenses it: LakeXpress passes FastBCP its license blocks with `--license` (masked in the log, private
  temporary file removed at the end of the run). No `FastBCP.lic` needed.
- Another FastBCP: `config create --fastbcp_dir_path <folder>` (saved in the configuration; `sync
  --fastbcp_dir_path` overrides it).
- Checked before each export (`sync`, `'sync[export]'`, `run`; not `'sync[publish]'`): not configured or no
  executable in the folder → exit 30 (`FastBCP directory path is required for export operations` /
  `FastBCP executable not found in …`); older than 1.4.0, or than 1.7.0 for a Db2 source → exit 34
  (0.30.4 before 0.6.2); another version than the bundled one, older or newer, or an unreadable one →
  warning only.
- FastBCP before 1.4.0 exported `Timepartition` tables incorrectly (rows with a NULL date skipped, some
  rows exported twice with `week`), hence the minimum.
- `--unbounded_number_type decimal_strict` needs FastBCP 1.6.8 or later.
- LakeXpress always sends `--method Physical`, never `Ctid` / `Rowid` / `Physloc` (0.6.16+), and
  `--parquetcompression Lz4Raw` for `--compression_type Lz4Raw`.
- `--parquet_row_group_size` reaches FastBCP as the `FASTBCP_RGSIZE` environment variable (0.7.0+).
- `--quiet_fbcp` keeps FastBCP output out of the LakeXpress log.

## License

Lookup order:

1. env `LAKEXPRESS_LICENSE` (license text; for CI/containers)
2. `--license "<text>"`
3. `--license_file <path>`
4. `~/.lakexpress/license.lic` (Linux), `%APPDATA%\LakeXpress\license.lic` (Windows), `./license.lic`

No license, or an invalid or expired one: exit 13 (`No LakeXpress licence found. Get a free 30-day trial
licence at https://arpe.io…`). `--help`, `--version` and command help work without one. There is no
build-date trial since 0.6.0: the free trial is a 30-day license file.

The license file also carries the FastBCP and ADBC driver blocks: keep it whole, as delivered.

- License issued before 2026-10-26 (no FastBCP block): warning, FastBCP uses its own `FastBCP.lic`.
- Source extracted through ADBC (the default for SQL Server, PostgreSQL, Teradata, Db2 and Netezza;
  Oracle with `"use_adbc": true`) and no ADBC block: exit 13 before the export. Db2 and Netezza need
  it in every case (LakeXpress reads their catalog through the ADBC drivers embedded in its binary). Without an updated license file,
  give the driver license with `ARPEIO_ADBC_LICENCE` (text) or `ARPEIO_ADBC_LICENCE_FILE` (path), or
  with `arpeio.adbc.license_file=<path>` in `info.fastbcp_connection_string` (SQL Server, PostgreSQL;
  not in `info.connection_string`); or set `"use_adbc": false`.
- FastBCP rejects its license (FastBCP exit 99/100): exit 13; the run stops at the first job that
  fails this way, the incremental watermarks do not move, and `sync --resume` exports the remaining
  tables once the license is fixed. On Snowflake, `sync` has published the tables exported before that
  job and moved their watermarks (0.7.0+). Ask for an updated license.

## LakeXpress DB

Created by `lxdb init` or on first use, in `public` (PostgreSQL) / `dbo` (SQL Server). Tables:

| Table | Content |
|---|---|
| `export_syncs` | Sync configurations (`config create`) |
| `export_runs` | One row per run: `run_id`, `sync_id`, status (`running`, `completed`, `failed`), totals |
| `export_jobs` | One row per table and run: `source_schema`, `source_table`, `job_status`, `num_rows_exported`, `num_files`, FastBCP method / degree / key, `d_old` / `d_new`, `started_at`, `completed_at` |
| `export_files` | Each Parquet file: path, size, rows |
| `export_columns` | Column metadata per job (source type, precision, Parquet name) |
| `export_log` | Events: `log_level`, `event_message`, `error_code`, `error_message`, source table |
| `export_steps` | Workflow steps |
| `partition_columns` | Persistent per-table FastBCP settings (export.md) |
| `incremental_tables`, `incremental_watermarks`, `incremental_export_history` | Incremental configuration and watermarks (incremental.md) |
| `publish_runs`, `publish_jobs` | Publishing history |

A LakeXpress DB created by an earlier version keeps working; two options of 0.7.0 need a new column
(commands.md). With a DuckDB LakeXpress DB and `--n_jobs` > 1, `num_rows_exported` was 0 before 0.7.0
(the files were complete).

Failed tables of a run:

```sql
SELECT j.source_schema, j.source_table, j.job_status, l.error_message
FROM export_jobs j
LEFT JOIN export_log l ON l.job_id = j.job_id AND l.log_level = 'ERROR'
WHERE j.run_id = '<RUN_ID>' AND j.job_status = 'failed';
```

## Logging

- Console + file `lx_YYYYMMDD_HHMMSS_<run_id>.log` in `--log_dir` (default: current directory), and
  `lx_YYYYMMDD_HHMMSS_<run_id>.yml` (copy of the configuration, usable with `run`). `'sync[publish]'`
  writes a log file for the publish too (0.6.2+).
- Format: `[YYYY-MM-DD HH:MM:SS.fff+TZ :: LEVEL :: PID :: process] message`.
- `--log_level DEBUG` adds SQL queries, file operations, watermark bounds; since 0.6.16 it also runs
  FastBCP with `--loglevel Debug` (the queries FastBCP sends to the source), in worker processes too.
- Linux: before 0.6.14, with no locale set (`LANG` / `LC_ALL` unset: `env -i`, often cron, systemd,
  minimal containers) every export failed with `'ascii' codec can't decode byte` when FastBCP printed a
  non-ASCII character (exit 41); set `LANG=C.UTF-8` or upgrade.
- LakeXpress names its database sessions `LakeXpress <version>` (0.7.0+), to find them in
  `sys.dm_exec_sessions`, `pg_stat_activity`, `v$session`…; `application_name` changes it (credentials.md).
- The run id is printed at start (`Created export run: <run_id>`); the end shows `RUN SUMMARY` (or
  `RESUME SUMMARY`) `Export: n/m tables succeeded`, the failed tables and their errors.

## Exit codes (0.7.1)

Before 0.6.0 the binary always exited 0: check the log with older versions. Codes 41 and 44–47 are
returned since 0.6.2 (45 for `--resume` since 0.7.0), 48 since 0.6.14 (before: 40, 0, 10 or 1 in those
situations).

| Code | Meaning |
|---|---|
| 0 | Success. Also: `'sync[publish]'` with no publish target, `lxdb drop` / `truncate` / `release-locks` / `config delete` without `--confirm` (dry run) |
| 1 | Unexpected error; a run of the configuration is already `running` (or was left so by a crash); `--resume --run_id` of a run of another sync; `cleanup` kept a run with unfinished tags, or `lxdb locks` / `release-locks` cannot read the LakeXpress DB (0.7.1+) |
| 2 | Command-line error (unknown option, invalid choice, missing required flag, `--fastbcp_p` outside -1023..1023, `--parquet_row_group_size` outside 1..100000000, `--publish_n_jobs` outside 1..256) |
| 10 | Configuration error: credentials file missing or invalid for `sync`, unknown id, unset `$env{}`, sync not found or already existing, invalid `sync_id`, invalid incremental spec (nothing created, 0.6.14+), Db2 / Netezza entry invalid (`auth_mode`, missing key, `sslmode`), Db2 with `"use_adbc": false`, Netezza native with an `sslmode` other than `prefer`, `fastbcp_p`, `compression_type`, `parquet_row_group_size` or `publish_n_jobs` invalid in a YAML config, LakeXpress DB without the column of a 0.7.0 option, `--force` without `--resume`, no output destination, invalid publish pattern, `use_adbc` not a boolean, `--unbounded_number_type` that does not fit the source or target, `status` without `--sync_id` / `--run_id`, `cleanup` duration invalid |
| 11 | Authentication or authorization failure |
| 12 | Connection failed: source (`sync`), or LakeXpress DB (`lxdb`, `config create`; with `sync` a LakeXpress DB connection failure exits 10) |
| 13 | License missing, invalid or expired; source extracted through ADBC without an ADBC license block; FastBCP rejected its license during the export |
| 20 | Partition-level sync: a partition source that breaks a rule, or an unknown value in `'sync[reset_partition]'` (0.7.1+) |
| 21 | Credentials file not found (`lxdb`, `config`, `status`, `cleanup`; `sync` reports 10) |
| 30 | FastBCP not configured, or no executable in the configured folder (10 before 0.5.0) |
| 31 | `lxdb init` / `drop` / `truncate` failed |
| 34 | FastBCP older than 1.4.0 (1.7.0 for a Db2 source, 1.8.1 for a partition-level table) |
| 40 | Some tables failed to export, others succeeded: fix, then `sync --resume`. With a publish target, the exported tables are published and move their watermark (0.7.0+; before, an older run was published). An incremental table whose `MAX(column)` query failed (0.6.8+) or whose watermark lock is held (0.6.10+) counts as a failed table, and so does a table whose folder cannot be listed or cleaned (`Could not list the folder` / `Could not delete`, 0.6.11+). The first two have no export job: run `sync` again for them, `--resume` does not retry them |
| 41 | Every table failed to export; `sync` does not publish |
| 43 | The export job of at least one table could not be created, and the jobs that were created succeeded (40 / 41 take precedence when an export also failed). The run is recorded as `failed` and `sync` does not publish (0.6.8+; exit 0 before), except on Snowflake, where the exported tables are already published (0.7.0+) |
| 44 | No table matched the source schemas and patterns (the run is recorded as `failed`) |
| 45 | `--resume` found no run to resume or the `--run_id` does not exist (0.7.0+; 1 before); `'sync[publish]'` found no completed export run |
| 46 | Export succeeded but publishing had failures, or could not be set up (`sync`), or publishing failed (`'sync[publish]'`) |
| 47 | Some tables failed to export and publishing had failures; or exit 48's case and publishing failed |
| 48 | Every table exported but the CDM metadata (`--generate_metadata`) is incomplete: the run summary names the tables (0.6.14+; exit 0 before). The run is completed and `sync` still publishes |
| 50 | Interrupted with Ctrl+C |

Codes 22, 32, 33 and 42 are reserved and not returned yet
(https://lakexpress-docs.arpe.io/latest/reference/exit-codes). Schedulers: 10–39 need a fix of the
configuration or the environment; 40 and 47 can be retried with `--resume`; 48: fix the source catalog
access (data already published); after 43, fix the cause and run
`sync` again (not `--resume`: the table has no job); after 46, publish again with `'sync[publish]'` before
the next `sync` (which exports again the incremental tables whose watermark did not move:
incremental.md). On Snowflake a failed run can have delivered part of its tables (0.7.0+).

## Scheduling

Run `sync` from cron, Task Scheduler, Airflow… with the same command every time; check the exit code. Do not
put `--resume --force` in a schedule: it must only follow a check that no process runs the run any more.
Only one run of a configuration can run at a time. With SQLite / DuckDB LakeXpress DB, run all syncs on
the same machine, one at a time.
