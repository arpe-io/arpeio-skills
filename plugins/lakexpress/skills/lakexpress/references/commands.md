# LakeXpress – Commands and flags (0.7.1)

```text
LakeXpress [--version] [--no_banner] COMMAND [SUBCOMMAND] [OPTIONS]
```

Options go **after** the command. `--version` prints e.g. `LakeXpress 0.6.4 (build 2026-11-11T08:27:18Z)`.

| Command | Purpose |
|---|---|
| `lxdb init` / `drop` / `truncate` / `locks` / `release-locks` | Manage the LakeXpress DB |
| `config create` / `list` / `delete` | Manage sync configurations |
| `sync`, `'sync[export]'`, `'sync[publish]'` | Run a sync configuration (both steps, or one) |
| `'sync[reset_partition]'` | Mark tags of a partition-level table for reload by the next `sync` (0.7.1+) |
| `status` | Runs and their status |
| `cleanup` | Remove stuck (`running`) or `failed` runs |
| `run` | Legacy: run a YAML configuration file |

## Common options (every command)

| Option | Description |
|---|---|
| `--auth_file PATH` (`-a`) | Credentials JSON. Required, except for `run` |
| `--lxdb_auth_id ID` | LakeXpress DB entry. Required, except for `run` |
| `--log_level` | `DEBUG`, `INFO` (default), `WARNING`, `ERROR`. `DEBUG` also runs FastBCP at Debug level (0.6.16+) |
| `--log_dir PATH` | Folder of the run log files, created if needed (default: current directory). Used by `sync`, `'sync[export]'`, `'sync[publish]'` and `run` (ignored before 0.6.2) |
| `--no_progress` | No progress bars (export and publish) |
| `--no_banner` | No startup banner |
| `--quiet_fbcp` | Don't copy FastBCP output into the LakeXpress log (statistics still recorded) |
| `--license TEXT` / `--license_file PATH` | License (see environment.md) |

## lxdb

`init`, `drop`, `truncate` and `release-locks` take only the common options plus:

| Command | Options |
|---|---|
| `lxdb init` | – Creates the tables, keeps existing ones (safe to rerun), checks the connection |
| `lxdb drop` | `--confirm` drops all LakeXpress tables and data. Without it: lists them |
| `lxdb truncate` | `--confirm` empties all tables (configurations, runs, watermarks). Without it: lists them. `--sync_id` is not implemented (nothing deleted): use `config delete` |
| `lxdb locks` | `--sync_id` filter. Lists tables locked by incremental syncs, with their table id |
| `lxdb release-locks` | `--max_age_hours N` (default 24), `--table_id ID` (one lock), `--confirm` (without it: dry run) |

## config create

Required: `--auth_file`, `--lxdb_auth_id`, `--source_db_auth_id`, and at `sync` time `--output_dir` or
`--target_storage_id` (not checked by `config create`). Prints the `sync_id` and the `sync` commands.
An invalid or duplicated `--incremental_table` exits 10 with nothing created (0.6.14+).

| Group | Option | Default | Description |
|---|---|---|---|
| Identity | `--sync_id ID` | generated `sync-YYYYMMDD-xxxxxx` | 1–64 letters, digits, `_`, `-`. Error (exit 10) if it exists |
| | `--env_name NAME` | `default` | Groups configurations (dev/test/prod), filter for `config list` |
| Source | `--source_db_auth_id ID` | – | Source entry |
| | `--source_db_name NAME` | `info.database` of the source entry | Source database |
| | `--source_schema_name LIST` | all schemas | Comma list, SQL `LIKE` patterns (`public`, `prod_%`, `"sales%, marketing%"`) |
| Tables | `--include LIST` (`-i`) | all | Table `LIKE` patterns, comma list (`"fact_%, dim_%"`) |
| | `--exclude LIST` (`-e`) | none | Table `LIKE` patterns to skip (`"temp%, test%"`) |
| | `--min_rows N` / `--max_rows N` | – | Skip tables with fewer / more rows |
| Incremental | `--incremental_table SPEC` | – | Repeat per table: `schema.table:column:type[:i\|:e][@start][!strategy]` (incremental.md) |
| | `--incremental_safety_lag SECONDS` | `0` | Upper bound = now − lag (date/datetime watermarks) |
| | `--incremental_partition_config SPEC` | – | One watermark per tag, SQL Server; repeat per table (partition-sync.md, 0.7.1+). Also `--incremental_partition_safety_lag`, `--incremental_partition_tz_value`, `--incremental_partition_tz_column` |
| Output | `--output_dir PATH` | – | Local folder; relative paths are saved as absolute (0.4.9+) |
| | `--target_storage_id ID` | – | Cloud storage entry (S3, GCS, Azure, OneLake) |
| | `--sub_path PATH` | – | Folder between the storage base path and the schema folders; also the `{subpath}` token |
| Engine | `--fastbcp_dir_path PATH` | bundled `engine/` | Folder containing another FastBCP |
| | `--n_jobs N` | `1` | Tables exported at the same time (also the tables published at the same time, unless `--publish_n_jobs`) |
| | `--fastbcp_p N` (`-p`) | `1` | Parallel degree per table with ≥ `--large_table_threshold` rows: `1` one stream, `2`–`1023` fixed, `0` every core, `-N` cores / N (0 and negatives 0.6.16+); outside -1023..1023: exit 2 |
| | `--large_table_threshold N` | `100000` | Smaller tables are exported in one stream |
| | `--fastbcp_table_config CONFIG` | – | Per table: `[schema.]table:method:key_column:degree`, `;`-separated or repeated (export.md) |
| | `--parquet_row_group_size ROWS` | FastBCP default | Rows per Parquet row group, 1–100000000 (else exit 2). Given to every FastBCP process of the sync as `FASTBCP_RGSIZE`, `--resume` included (export.md). 0.7.0+ |
| | `--compression_type` | `Zstd` | `Zstd`, `Snappy`, `Gzip`, `Lz4Raw` (0.6.16+), `Lz4` (deprecated, refused by DuckDB), `None` |
| Publish | `--publish_target ID` | – | Platform entry (publishing.md) |
| | `--publish_method` | `external` | `external` (tables over the files) or `internal` (data loaded) |
| | `--publish_database_name NAME` | – | Glue database / BigQuery dataset, literal, replaces `--publish_schema_pattern` |
| | `--publish_schema_pattern P` | `EXT_{schema}` (external), `{schema}` (internal) | Target schema; tokens below, never `{table}` |
| | `--publish_table_pattern P` | `{table}` | Target table; must contain `{table}` |
| | `--publish_n_jobs N` | value of `--n_jobs` | Snowflake with `sync`: tables published at the same time, 1–256 (else exit 2), each on its own connection (publishing.md). 0.7.0+ |
| | `--no_views` | views created | Snowflake external: no `V_` views |
| | `--unbounded_number_type` | `decimal` | Oracle source published to Snowflake: type of a `NUMBER` declared without precision. `decimal`, `varchar` or `decimal_strict` (publishing.md). 0.6.5+ |
| | `--pk_constraints` | off | Source primary keys on internal tables (Snowflake, Databricks, Fabric, BigQuery, MotherDuck, Redshift) |
| Metadata | `--generate_metadata` | off | CDM `manifest.json` + `.cdm.json` in `<sub_path>/<schema>/`; incomplete metadata exits 48 |
| | `--manifest_name NAME` | schema or database name | CDM manifest name |
| Errors | `--error_action` | `fail` | `fail`: stop at the first failed table. `continue`: export the other tables |

Pattern tokens: `{schema}`, `{table}` (table pattern only), `{database}`, `{date}` (YYYYMMDD),
`{timestamp}` (YYYYMMDD_HHMMSS, local time), `{uuid}` (one per run), `{subpath}` (`--sub_path` value).
Patterns are validated when `sync` runs (exit 10).

A LakeXpress DB created before 0.7.0 has no column for `--parquet_row_group_size` and
`--publish_n_jobs`. It keeps working without them; using one makes `config create` exit 10 with the
`ALTER TABLE export_syncs ADD …` statement to run once (one per option).

## config list / config delete

| Command | Options |
|---|---|
| `config list` | `--env_name NAME` filter |
| `config delete` | `--sync_id ID` (required), `--confirm` (without it: shows the counts that would be deleted). Deletes the configuration, its runs, table metadata, incremental tables and watermarks. Files and published tables are kept |

There is no command to modify a configuration: delete it and create it again.

## sync, sync[export], sync[publish]

| Command | Options | Does |
|---|---|---|
| `sync` | `--sync_id` (required), `--resume`, `--force`, `--run_id`, `--fastbcp_dir_path` | Export, then publish the tables **this run** exported, if the configuration has a publish target and the export exited 0, 40 or 48 (0.7.0+; before, the latest completed run). Snowflake: each table is published as soon as it is exported |
| `'sync[export]'` | `--sync_id`, `--fastbcp_dir_path` | Export only (no `--resume`) |
| `'sync[publish]'` | `--sync_id`, `--run_id` (default: latest completed run) | Publish files already exported, after a failed publish for example. An increment that an earlier publish of the run delivered to the same target is left out (0.7.0+); full exports and baselines are published again. No publish target: exit 0. No completed run: exit 45. Publishing failed: exit 46 |
| `'sync[reset_partition]'` | `--sync_id`, `--table schema.table`, and `--partition_values A,B` or `--all_partitions` | Mark tags for reload (partition-sync.md, 0.7.1+) |

- `--resume` resumes the latest incomplete run of the configuration, or the `--run_id` given: pending,
  failed and interrupted tables are exported again, completed ones are skipped. It then publishes the
  run, leaving out the tables that an earlier publish of it delivered to the same target. No run to
  resume, or a `--run_id` that does not exist: exit 45 (1 before 0.7.0). A run of another sync: exit 1.
- `--resume --force` takes over a run left `running` by a process that no longer runs (killed, crash,
  machine restarted; 0.7.0+). Make sure that process is gone: two processes would export the same
  tables. `--force` without `--resume`: exit 10.
- `--fastbcp_dir_path` on `sync` overrides the folder saved in the configuration (0.6.2+; ignored before).
- `sync` publishes after an export that exited 0, 40 or 48, not after 41 (every table failed), 43 (a
  table's export job could not be created) or 13. On Snowflake the tables exported before such an error
  are already published, and their watermarks moved; the code is returned unchanged (0.7.0+).
- Incremental tables with a publish target: the watermark moves when the table is published
  (0.6.8+), so each `'sync[export]'` starts from the last published point (incremental.md).
- Only one run of a configuration at a time: a run left `running` by a crash blocks the next ones
  (`… is already running …`, exit 1): `--resume --force`, or `cleanup` before 0.7.0.

## status

`--sync_id ID` (runs of a configuration: summary of the last 10, `--verbose` / `-v` lists the last 20)
or `--run_id ID` (one run, jobs by status). One of the two is required (exit 10 otherwise).

## cleanup

Removes runs of a configuration stuck in `running` or `failed` from the LakeXpress DB, with their jobs
and publish records: they cannot be resumed any more. Completed runs and exported files are kept. After
a crash, prefer `sync --resume --force` (0.7.0+), which keeps what was exported. `cleanup` also releases
the watermark locks the run held on incremental tables (0.6.7+). Before 0.6.7 it failed with
`RUN_DELETE_FAILED` on any run that had exported at least one file, and the run kept blocking the next
ones.

| Option | Description |
|---|---|
| `--sync_id ID` | Required |
| `--older-than DURATION` | `7d`, `24h`, `30m`, `60s` |
| `--status` | `running` or `failed` (default: both) |
| `--dry-run` | Show only |

Note the hyphens in `--older-than` and `--dry-run` (the only hyphenated options).

## run (legacy)

`run --config FILE.yml [--auth_file …] [--lxdb_auth_id …]` (`-c`). Each `sync` writes a copy of its
configuration as `lx_<date>_<run_id>.yml` next to its log; `run` creates a **new** configuration from
such a file and exports it (no publishing). An invalid `fastbcp_p`, `compression_type`,
`parquet_row_group_size` or `publish_n_jobs` in the file: exit 10. Prefer `config create` + `sync`.
