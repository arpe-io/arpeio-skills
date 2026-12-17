---
name: lakexpress
description: Build, fix, explain or run LakeXpress commands and credentials files. LakeXpress (by arpe.io) exports database tables (Oracle, PostgreSQL, SQL Server, MySQL, MariaDB, SAP HANA, Teradata, IBM Db2, IBM Netezza) to Parquet files with FastBCP, on local disk or S3 / GCS / Azure / OneLake, and optionally publishes them as tables in Snowflake, Databricks, Microsoft Fabric, BigQuery, Amazon Redshift, MotherDuck, AWS Glue or DuckLake. Runs are stored as sync configurations in a LakeXpress DB, with incremental (watermark) syncs and resume. Use when the user mentions LakeXpress, or wants to export a database or schemas to Parquet / a data lake / a lakehouse, publish them to one of those platforms, set up incremental syncs (also one watermark per historian tag), resume a failed export, or troubleshoot a LakeXpress run.
---

# LakeXpress

LakeXpress exports **whole schemas** to Parquet, in parallel, then optionally **publishes** them to a
data platform. It works in two steps: `config create` stores a **sync configuration** (what to export,
where, where to publish) in the **LakeXpress DB**, then `sync` runs it, as often as needed.

Goal: produce a **credentials file** (if needed) and **correct, copy-pasteable commands** for the
user's OS and shell. Never invent hosts, credentials, schema, bucket or account names: ask.

Facts below reflect LakeXpress **0.7.1** (checked against its code). References (load only
what you need):

| Need | File |
|---|---|
| Credentials file: sources, LakeXpress DB, storage, publish targets, `$env{}` | [references/credentials.md](references/credentials.md) |
| Every command and flag, defaults | [references/commands.md](references/commands.md) |
| Publishing: per-platform setup, external / internal, naming patterns | [references/publishing.md](references/publishing.md) |
| Incremental syncs, watermarks, loading strategies, locks | [references/incremental.md](references/incremental.md) |
| One watermark per tag / partition value (historian tables, SQL Server → Snowflake, 0.7.1+) | [references/partition-sync.md](references/partition-sync.md) |
| Parallel export methods, per-table FastBCP config, output layout | [references/export.md](references/export.md) |
| Install, license, FastBCP, LakeXpress DB tables, logging, exit codes | [references/environment.md](references/environment.md) |
| Complete commands | [references/examples.md](references/examples.md) |
| Known behaviours, doc errors, common errors | [references/troubleshooting.md](references/troubleshooting.md) |

Official docs: https://lakexpress-docs.arpe.io/latest/

## The pieces (all in one credentials file)

| Role | Flag | Supported (`ds_type`) |
|---|---|---|
| LakeXpress DB (configs, runs, watermarks) | `--lxdb_auth_id` (every command) | `postgres` (recommended), `mssql`, `mysql`, `sqlite`, `duckdb` |
| Source | `--source_db_auth_id` | `oracle`, `postgres`, `mssql`, `mysql`, `mariadb`, `saphana`, `teradata`, `db2` (Db2 for LUW), `netezza` (never yet run against a real server) |
| Storage | `--output_dir PATH` (local) or `--target_storage_id` | `s3` (also MinIO, OVH…), `gcs`, `azure`, `onelake` |
| Publish target (optional) | `--publish_target` | `snowflake`, `databricks`, `fabric`, `bigquery`, `redshift`, `motherduck`, `aws_glue` / `glue`, DuckLake catalog (`sqlite`, `duckdb`, `postgres`, `mysql`) |

Each `*_id` is a top-level key of the JSON file passed with `--auth_file`. Any string can be
`$env{VAR}` (credentials.md).

## Check the installed version

When you can run commands, run `./LakeXpress --version` (Windows: `.\LakeXpress.exe --version`); it
prints e.g. `LakeXpress 0.6.4 (build 2026-11-11T08:27:18Z)`. Otherwise ask for the version when it
matters (a rejected option, an unexpected exit code).

- **0.7.1** → use this skill as is.
- **0.7.0** → no partition-level sync (partition-sync.md), bundles FastBCP 1.7.1, and an Oracle `ORA_ROWSCN` incremental table reads the whole table
  for its upper bound (incremental.md). The rest applies.
- **0.6.16** → no `--publish_n_jobs`, `--parquet_row_group_size` or `sync --resume --force` (a crashed run
  needs `cleanup`); Snowflake is published after the last export; after exit 40 `sync` publishes an
  **older** run; on Redshift, Databricks and Fabric Warehouse an incremental table holds its last run
  only. Details in troubleshooting.md. Suggest upgrading.
- **0.6.9 to 0.6.15** → also: no `Lz4Raw`; `-p 0` / negative degrees run on one stream; FastBCP gets
  `Ctid` / `Rowid` / `Physloc`, not `Physical`. 0.6.11 to 0.6.14: `DataDriven` / `Timepartition`
  exports fail. Before 0.6.14: no Db2 / Netezza, no exit 48, an invalid `--incremental_table` leaves a
  half-created configuration, timestamp watermarks are cut to whole seconds. Before 0.6.10 incremental
  run folders sit above `<schema>/<table>/`. Details by version in troubleshooting.md. Suggest upgrading.
- **0.6.0 to 0.6.8** → also: before 0.6.8 the watermark moves at export (rows of an unpublished run are
  lost), `upsert` / `delete_insert` fail at publish, a Snowflake `append` table keeps only the last
  run; before 0.6.5 no `--unbounded_number_type`; before 0.6.3 no ADBC by default; before 0.6.2 exit
  codes 41 and 44–47 are not returned (troubleshooting.md). Suggest upgrading.
- **Older** → more behaviours differ: before 0.6.0 the binary always exited 0 whatever happened, ran
  30 days from its build date without a license, and came as a Trial (FastBCP bundled) and a Full
  package (FastBCP installed separately); before 0.5.0 FastBCP not found exited 10, and several export
  bugs were not fixed (troubleshooting.md). Check `./LakeXpress <command> --help`, or suggest upgrading.
- **Newer** → this skill may miss new options or changed behaviour: confirm anything you rely on in
  `--help` and https://lakexpress-docs.arpe.io/latest/llms-full.txt (whole documentation in one file),
  and say that you did.

## Workflow

1. **LakeXpress DB** – once: an empty database owned by its user (PostgreSQL, SQL Server, MySQL) or a
   file path (SQLite, DuckDB), then `lxdb init` (optional, checks the connection).
2. **Credentials file** – one entry per LakeXpress DB, source, storage and publish target.
3. **`config create`** – required: `--auth_file`, `--lxdb_auth_id`, `--source_db_auth_id`, and
   `--output_dir` or `--target_storage_id`. Scope: `--source_schema_name` (comma list, `LIKE` patterns,
   default all schemas), `--include` / `--exclude` (table `LIKE` patterns), `--min_rows` / `--max_rows`.
   Performance: `--n_jobs` (tables in parallel) × `--fastbcp_p` (processes per table ≥
   `--large_table_threshold` rows), `--publish_n_jobs` (Snowflake tables published in parallel).
   Publishing: `--publish_target`, `--publish_method`, naming patterns. Incremental:
   `--incremental_table` (repeat). Always name it with `--sync_id` (see the hard rules).
4. **`sync`** – `--auth_file`, `--lxdb_auth_id`, `--sync_id`: exports, then publishes if configured.
   On Snowflake each table is published as soon as its export completes (0.7.0+), on the other targets
   after the last export. `'sync[export]'` / `'sync[publish]'` run one step. A sync configuration
   cannot be edited: delete it (`config delete … --confirm`) and create it again (incremental watermarks
   restart from scratch).
5. **Output** – the credentials JSON (placeholders or `$env{}` for secrets), the `config create` command,
   the `sync` command with the same `--sync_id`, then a short summary with
   assumptions and what to check (exit code, `status`).

## Hard rules (0.7.1)

- **A license file is required**, also for the free trial (it is a 30-day license file emailed by
  https://arpe.io/get-trial?product=LakeXpress). Without one every command except `--help` / `--version`
  exits 13. Default place: `~/.lakexpress/license.lic` (Linux), `%APPDATA%\LakeXpress\license.lic`
  (Windows); other ways in environment.md.

- **Options go after the command** (`LakeXpress sync --log_level DEBUG …`); only `--version` and
  `--no_banner` may come before it. Quote `'sync[export]'` and `'sync[publish]'`.
- **Every command needs `--auth_file` and `--lxdb_auth_id`** (except legacy `run`). `sync` takes no
  source, storage or publish flags: they live in the configuration.
- **Without `--output_dir` / `--target_storage_id`, `config create` succeeds but every `sync` fails**
  (exit 10). Invalid publish patterns are also only caught by `sync` (exit 10).
- **Publish naming**: `--publish_table_pattern` must contain `{table}`; `--publish_schema_pattern` must
  not. Defaults: schema `EXT_{schema}` for `external` (the default method), `{schema}` for `internal`;
  table `{table}`. Glue uses the schema pattern as database name; BigQuery as dataset name.
- **External vs internal**: Glue and DuckLake are external only. Fabric needs `"fabric_target":
  "lakehouse"` in its entry for the Lakehouse; without it the Fabric **Warehouse** publisher is used.
- **Snowflake**: the storage `directory` must equal the Snowflake stage URL (checked before publishing).
  `upsert` / `delete_insert` tables follow the publish patterns like the others (0.7.0+).
  **Oracle → Snowflake**: set `"use_adbc": true` on the source, and choose `--unbounded_number_type`
  for `NUMBER` columns without precision (publishing.md).
- **ADBC extraction** is the default for SQL Server, PostgreSQL, Teradata, Db2 and Netezza;
  `"use_adbc": false`, next to `ds_type`, selects FastBCP's native driver (refused for Db2). Oracle
  uses ADBC only with `"use_adbc": true`. The Parquet types differ between the two (export.md), and
  ADBC needs the ADBC block of the license (always for Db2 and Netezza: discovery uses it too).
- **Databricks**: `auth_mode` `token` only (`oauth` is rejected).
- **Incremental**: types `date`, `datetime`, `int`, `bigint`, `auto` only (not `timestamp`). An invalid
  spec makes `config create` exit 10 with nothing created. `upsert` / `delete_insert` need a source
  primary key and are not supported on Glue or Fabric Lakehouse. `append` accumulates the runs only on
  some targets and methods (incremental.md). With a publish target, a table's watermark moves when the
  table is **published**, not when it is exported: rows that were not delivered are exported again.
- **Partition-level sync** (`--incremental_partition_config`, one watermark per tag): SQL Server source, publish
  to Snowflake only (partition-sync.md, 0.7.1+). Quote `'sync[reset_partition]'`.
- **Oracle `ORA_ROWSCN`** as incremental column: type `bigint`, with `!upsert` or `!delete_insert`, and
  `SELECT` on `SYS.V_$DATABASE` for the source user (0.7.1+, incremental.md).
- **SQL Server TLS**: write `encrypt` and `trust_server_certificate` as JSON booleans. The `pymssql`
  fallback ignores both: install Microsoft ODBC Driver 18 (credentials.md).
- **SQLite / DuckDB LakeXpress DB**: absolute `filepath`, one machine, one sync at a time.
- **`--error_action fail`** (default) stops at the first failed table; `continue` exports the others.
- **Parallel methods**: LakeXpress sends `Physical` (FastBCP picks Ctid, Rowid, Physloc or the Netezza
  data slices) for large PostgreSQL, Oracle, SQL Server and Netezza tables; other sources stay on one
  stream unless `--fastbcp_table_config` names a key-based method. Oracle `Physical` needs
  `SELECT_CATALOG_ROLE`. `--fastbcp_p` is -1023 to 1023: `0` = every core, `-N` = cores / N.
- Use **long flags** in generated commands (`--auth_file`, `--include`, `--exclude`, `--fastbcp_p`), not
  `-a`, `-i`, `-e`, `-p`.
- Every generated `config create` passes **`--sync_id`** right after `--lxdb_auth_id`, a snake_case
  name of source and target (`pg_to_s3`, `mssql_to_snowflake_incremental`), reused by `sync` and
  `status`. Without it the ID is generated (`sync-YYYYMMDD-xxxxxx`) and must be copied from the output.
- Never put real secrets in what you show; prefer `$env{VAR}` and tell the user to `chmod 600` the file.

## Shell conventions

| OS / shell | Executable | Line continuation |
|---|---|---|
| Linux (bash, zsh) | `./LakeXpress` | `\` |
| Windows PowerShell | `.\LakeXpress.exe` | `` ` `` |

The package bundles FastBCP in `engine/`, found automatically, and the LakeXpress license also
licenses it: don't add `--fastbcp_dir_path` or a `FastBCP.lic` unless the user wants another FastBCP.

## Example

PostgreSQL schema `sales` to S3, published as Snowflake internal tables, 4 tables in parallel:

```bash
./LakeXpress config create \
  --auth_file credentials.json \
  --lxdb_auth_id lxdb_postgres \
  --sync_id pg_sales_to_snowflake \
  --source_db_auth_id source_postgres \
  --source_schema_name sales \
  --target_storage_id s3_01 \
  --publish_target snowflake_prod \
  --publish_method internal \
  --n_jobs 4 \
  --fastbcp_p 2

./LakeXpress sync \
  --auth_file credentials.json \
  --lxdb_auth_id lxdb_postgres \
  --sync_id pg_sales_to_snowflake
```

## After a run

- **Exit code**: `0` success, `40` some tables failed to export (the others are published; resume), `41`
  every table failed (nothing published), `43` the export job of a table could not be created (nothing
  published, except on Snowflake: the tables already exported are), `44` no table matched, `45` no run
  to resume or to publish, `46` export fine but publishing failed, `47` both had failures, `48` CDM
  metadata incomplete (published anyway), `10` configuration error, `12` connection error, `13` license,
  `30` / `34` FastBCP not found / too old (environment.md).
- `status --sync_id <SYNC_ID>` (add `--verbose` for every run); the log `lx_YYYYMMDD_HHMMSS_<run_id>.log`
  ends with `RUN SUMMARY` / `Export: n/m tables succeeded` and the failed tables.
- To retry failed tables: `sync --sync_id <SYNC_ID> --resume` (latest incomplete run, or add
  `--run_id <RUN_ID>`). It then publishes the tables the first attempt did not deliver.
- A run that ends with exit 40 publishes the tables it exported and moves their watermarks; the failed
  ones keep theirs (0.7.0+; before, `sync` published the latest **completed** run, an older one).
- A killed or crashed run stays `running` and blocks the next ones (`already running`, exit 1). Once its
  process is gone: `sync --sync_id <SYNC_ID> --resume --force` (0.7.0+). It keeps the tables already
  exported. `cleanup --sync_id <SYNC_ID>` removes the run instead, and everything is exported again. For
  incremental locks left behind, `lxdb locks` then `lxdb release-locks --confirm`.
