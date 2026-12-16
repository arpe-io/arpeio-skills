# LakeXpress – Troubleshooting and known 0.7.1 behaviours

## Known behaviours to plan around

| Behaviour | What to do |
|---|---|
| `config create` accepts a configuration with no `--output_dir` / `--target_storage_id`; every `sync` then fails (exit 10, `No output destination specified`) | Always give one of them; otherwise `config delete --confirm` and recreate |
| Publish patterns are checked by `sync`, not by `config create` (exit 10, `Table pattern must include {table}` / `Invalid tokens … {table}`) | Table pattern contains `{table}`; schema pattern never does (all targets, not only Glue) |
| An invalid `--incremental_table` (e.g. type `timestamp`) exits 10: nothing is created (0.6.14+). Before 0.6.14 the configuration was saved without its incremental tables and ran full exports | Fix the spec and create again; before 0.6.14, `config delete --sync_id … --confirm` first |
| DuckDB LakeXpress DB before 0.6.2: `--incremental_table` entries are not saved (`Failed to create incremental table config: … 'lastrowid'`), `config create` still exits 0; the tables are then fully exported each run | Fixed in 0.6.2; before, use a PostgreSQL, SQL Server or SQLite LakeXpress DB for incremental syncs |
| After a run with failed tables (exit 40), before 0.7.0 `sync` published the **latest completed run**, i.e. an earlier run if there was one, or nothing | 0.7.0+ publishes the tables this run exported. `sync --resume` then exports and publishes the failed ones. `'sync[publish]'` without `--run_id` still takes the latest completed run |
| A run that crashed stays `running` and blocks the next ones (`… is already running`, exit 1) | Check that its process is gone, then `sync --sync_id … --resume --force` (0.7.0+): tables already exported are kept, interrupted ones are exported again. Before 0.7.0, or to drop the run: `cleanup --sync_id … --status running` (try `--dry-run` first) |
| `--resume` of a crashed run, before 0.7.0: refused while `running`; a table that was being exported when the process stopped could be skipped, with exit 0 | Upgrade; check that table in the target |
| Snowflake: tables appear in the target while the run is still exporting, and after a run that failed (exit 13, 43…) (0.7.0+) | Expected: `sync` publishes each table as soon as it is exported. To publish only after every export: `'sync[export]'` then `'sync[publish]'` |
| Snowflake: too many statements at once on the warehouse, or the publish lags behind the exports (0.7.0+) | `--publish_n_jobs` on `config create` (default: `--n_jobs`) |
| Snowflake `upsert` / `delete_insert` tables ignored the publish patterns before 0.7.0 | After the upgrade they are created under the pattern names with the next increment only: reset their watermark (incremental.md) and drop the old tables |
| Incremental tables on Redshift, Databricks and Fabric Warehouse held the rows of the last run only (before 0.7.0) | Upgrade, then reset the watermark once to reload them (incremental.md). Redshift `external`: delete the table's old run folders from S3 first. Databricks: `--publish_method internal`; an `external` table still holds the last run only |
| DuckDB LakeXpress DB with `--n_jobs` > 1: tables recorded with 0 rows in `status`, `export_jobs` and the watermark history (before 0.7.0) | The files were complete; upgrade |
| `cleanup --older-than` fails (exit 1, nothing deleted) with a SQL Server or MySQL LakeXpress DB, before 0.7.1 | Upgrade, or `cleanup` without `--older-than` |
| Incremental locks left by a crash block the tables | `sync --resume --force` if the run is still `running` (0.7.0+); then `lxdb locks`, then `lxdb release-locks --confirm` (`--max_age_hours`, `--table_id`) |
| `--error_action fail` (default) stops at the first failed table | `--error_action continue` to export the rest, then `--resume` |
| No table matches the schema / table filters: exit 44 and the run is recorded as `failed` (exit 0 before 0.6.2; in 0.6.0 the run also stayed `running` and blocked the next ones until `cleanup`) | Check `--source_schema_name` (case, patterns) and the source permissions |
| A configuration cannot be changed | `config delete --confirm` + `config create`; incremental watermarks start again |
| `--sub_path "daily/$(date +%Y%m%d)"` on `config create` is evaluated once and stored: every later sync writes to that same folder | For dated publish names use `{date}` / `{timestamp}` in the publish patterns; for a new storage folder per day, create a configuration per day |
| `--fastbcp_table_config` entries without a valid integer degree are silently ignored | Always end with `:<degree>` (`orders:Physical::4`) |
| `--fastbcp_table_config` with an empty method (`orders:::4`) exported the table sequentially before 0.6.2 | 0.6.2+ keeps the automatic method with the given degree; before, name the method |
| SQL Server, PostgreSQL and Teradata are extracted through ADBC since 0.6.3: some Parquet types change (timestamps with time zone become UTC timestamps, microseconds are kept, `jsonb` is text) | Expected (export.md); `"use_adbc": false` on the source keeps the native driver |
| Oracle → Snowflake column types changed in 0.6.5 (`DATE` → `TIMESTAMP_NTZ(0)`, `TIMESTAMP(n)` → `TIMESTAMP_NTZ(n)`, `NUMBER` without precision → `NUMBER(38,18)`…). A full publish recreates its tables; a table kept across runs (incremental or row-level strategies) keeps its old types | Drop the table, or publish to a new schema, before the first run with 0.6.5 |
| Oracle `NUMBER` without precision published to Snowflake: digits beyond the 18th decimal place are rounded, and values of 10^20 or more are rejected | `--unbounded_number_type varchar` or `decimal_strict` with `"use_adbc": true` (publishing.md) |
| Incremental sync with a publish target: a table that was not published keeps its watermark (0.6.8+), so the next run exports the same rows again; two `'sync[export]'` without a publish in between write overlapping folders | Expected: nothing is lost. Publish the latest run (`'sync[publish]'` default). Before 0.6.8 the watermark moved at export and the rows of an unpublished run were lost: upgrade, then reload the affected tables with a new baseline (incremental.md) |
| Empty table with an `int` / `bigint` / `auto` watermark: skipped for the run, exported once it has rows (0.6.8+). Before: `d_new must be set before getting folder name`, the tables after it in the same schema were not exported, and the run exited 0 | Upgrade to 0.6.8+ |
| Incremental tables published before 0.6.8: `upsert` / `delete_insert` stopped the publish with exit 46 (`requires primary key columns`) even when the table had a primary key (every target). On Snowflake, an `append` table held only the rows of the last run, and with `--publish_method internal` its load failed with `unexpected 'BINARY_AS_TEXT'` | Upgrade to 0.6.8+, then reload the affected tables with a new baseline (incremental.md, "Inspecting and resetting watermarks") |
| Snowflake before 0.6.6: values loaded with `COPY INTO` were shifted by the session time zone (Oracle `DATE` `1992-01-01 00:00:00` loaded as `1991-12-31 16:00:00` with `America/Los_Angeles`) | 0.6.6+ opens every session in UTC. Publish again to correct the values: a full publish recreates its tables; drop an incremental table and reload it with a new baseline (incremental.md, "Inspecting and resetting watermarks"). Before 0.6.6, `ALTER USER … SET TIMEZONE = 'UTC'` |
| With `--incremental_safety_lag`, before 0.6.2 the lag was only applied to empty tables: rows committed late with a value near `MAX(column)` could be lost | Upgrade to 0.6.2+ |
| SQL Server behind an Always On listener with read-only routing, before 0.6.2: the export read a secondary while the watermark came from the primary, and rows could be skipped | 0.6.2+: both use `application_intent` (default `ReadWrite` = primary) |
| `$env{VAR}` not set anywhere in the file stops every command (exit 10), even for unused entries | Set all referenced variables, or split the file |
| SQLite / DuckDB LakeXpress DB with a relative `filepath` | Use an absolute path; otherwise each working directory gets its own empty DB |
| SQL Server LakeXpress DB or source with a self-signed certificate: the ODBC connection fails and LakeXpress falls back to `pymssql` (`classic`, `ReadWrite` only), which ignores the TLS settings; a WARNING gives the ODBC error (0.7.0+). Before 0.7.0 each connection could lose 30 s without a message | Add `"trust_server_certificate": true` to `info`, and install ODBC Driver 18 if the WARNING names the legacy `SQL Server` driver |
| SQL Server entry with `"encrypt": "false"` or `"trust_server_certificate": "false"` as strings: read as true before 0.7.0, as false since | After an upgrade the connection can become unencrypted, or refuse a self-signed certificate: set the JSON booleans you want |
| Relative `--output_dir` before 0.4.9 was resolved from FastBCP's `engine/` folder | 0.4.9+ saves it as an absolute path; with older versions pass an absolute path |
| Fabric entry without `"fabric_target": "lakehouse"` uses the Fabric **Warehouse** publisher | Add it for the Lakehouse |
| Snowflake external tables don't see new files | `ALTER EXTERNAL TABLE … REFRESH;`. Not for an incremental `append` table (0.6.8+): LakeXpress registers the files of each published run, and a full refresh would also register runs that were exported but not published |
| Snowflake publishing stops before creating any table, with an error naming the stage URL and the storage `directory` (0.6.2+) | Make them the same folder (`DESC STAGE …`); a `directory` that is a parent of the stage URL is not accepted. `gcs://` / `azure://` on the Snowflake side match `gs://` / `abfss://` |
| `--generate_metadata` with OneLake storage wrote the CDM files to a local `onelake:` folder (before 0.6.10) | Upgrade |
| DuckLake publishes tables one at a time, whatever `--n_jobs` | Expected |
| Incremental (query) export of a large table with `--fastbcp_p` > 1, 0.5.0 to 0.6.8: the physical method is replaced by `None` with a warning, so the table is read by a single thread on every run (before 0.5.0 the export failed) | 0.6.9+ keeps the physical method; on Oracle the incremental table then needs `SELECT_CATALOG_ROLE` like a full export. Before, use a key-based method (`Ntile`, `RangeId`) |
| Oracle, large table (full or incremental, 0.6.9+): `Error in retrieving RowID Chunks. The user must have SELECT_CATALOG_ROLE` with `ORA-00942` on `SYS.DBA_EXTENTS`; the table fails (exit 40 / 41) | `Physical` on Oracle reads the table's extents from `DBA_EXTENTS`, `DBA_SEGMENTS` and `DBA_OBJECTS` to build its `ROWID` ranges. `GRANT SELECT_CATALOG_ROLE TO <user>` (or `SELECT` on these three views), or avoid it: `--fastbcp_table_config "SCHEMA.TABLE:None::1"`, a key-based method, or `--fastbcp_p 1` |
| Large MySQL, MariaDB, SAP HANA, Teradata or Db2 table exported by one stream whatever `--fastbcp_p` | No physical method on these sources: set a key-based method per table (`SALES.ORDERS:RangeId:ORDER_ID:8`) |
| `-p 0` / negative `--fastbcp_p` ran on one stream (before 0.6.16) | 0.6.16+ passes them to FastBCP (every core / cores ÷ N) |
| FastBCP deprecation warning for `Ctid` / `Rowid` / `Physloc` (before 0.6.16) | 0.6.16+ sends `Physical`; the old names in `--fastbcp_table_config` still work and are sent as `Physical` |
| `DataDriven` / `Timepartition` tables fail with `The files written for … are in N folders` (0.6.11 to 0.6.14, exit 41) | Upgrade to 0.6.15+ |
| MotherDuck view or table over a `DataDriven` / `Timepartition` export: *No files found* (before 0.6.16); on cloud storage a `DataDriven` table held one value only | Upgrade to 0.6.16+ |
| Rows sharing the second of `MAX(column)` exported late or never (timestamp watermarks, before 0.6.14) | 0.6.14+ keeps fractions of a second; existing watermarks keep working and the next run picks the rows up |
| Old Parquet files stay next to new ones when a table's number of files changes, and readers double the rows (before 0.6.11) | 0.6.11+ deletes them after the export; files in an already exported incremental run folder must be deleted by hand |
| Incremental run folder layout changed in 0.6.10 (`<schema>/<table>/<run folder>/`); files already exported stay in the old place | Expected. Snowflake `external` `append` tables of 0.6.8 / 0.6.9: reset the table's watermark and sync again (publishing.md) |
| `--n_jobs` > 1, before 0.6.10: a failed table kept the status `running` and `--resume` said `No jobs to resume` | Upgrade |
| `--n_jobs` > 1 and more than 100 tables, before 0.6.9: tables beyond 100 reported as failed (exit 40) though exported | Upgrade |
| `--n_jobs` > 1 with a DuckDB LakeXpress DB and cloud storage, before 0.6.10: Snowflake external tables created on the stage root (every file) | Upgrade, then publish again |

## Doc errors (found in the 0.4 docs against the 0.4.10 code)

| Docs say | Actually |
|---|---|
| Resume recipe: `SELECT … FROM jobs WHERE status = 'failed'` (columns `status`, `error_message`, `finished_at`) | Table `export_jobs` (`job_status`, `completed_at`); errors are in `export_log.error_message` (environment.md) |
| `status`: `--sync_id` and `--run_id` both optional | One of them is required (exit 10) |
| `config create`: at least one of `--output_dir` / `--target_storage_id` "is required" | Only checked by `sync` (see above) |
| `--run_id` is the run to resume "with `--resume`" | Optional: without it, the latest incomplete run is resumed |
| Glue page: the `{table}` restriction on the schema pattern is Glue-specific | It applies to every target |
| Fabric: `fabric_target` "omitted or set to anything else" → Warehouse | Omitted or `"warehouse"` → Warehouse; use exactly `"lakehouse"` for the Lakehouse |
| Azure recipe: `"directory": "abfss://datalake.dfs.core.windows.net/exports"` | Needs the container: `abfss://<container>@<account>.dfs.core.windows.net/exports` |
| Daily snapshot recipes put `$(date +%Y%m%d)` in `--sub_path` of `config create` | The value is fixed when the configuration is created |
| 0.6 docs, `config create` page: `--pk_constraints` "not applied on BigQuery" | Applied since 0.6.2 (`PRIMARY KEY (...) NOT ENFORCED` on the native tables LakeXpress creates), as the BigQuery page says |

## Common errors

| Symptom | Cause / fix |
|---|---|
| `the following arguments are required: -a/--auth_file, --lxdb_auth_id` (exit 2) | Every command needs both, placed after the command |
| `unrecognized arguments` (exit 2) | Option before the command, or a `config create` option given to `sync` (`sync` only takes `--sync_id`, `--resume`, `--force`, `--run_id`, `--fastbcp_dir_path` + common options) |
| `Connection 'x' not found in credentials file. Available connections: [...]` (exit 10) | Wrong id; the message lists the keys |
| `Missing required key 'server'` / `'database'` / `'filepath'` (exit 10) | LakeXpress DB entry incomplete (credentials.md) |
| `This LakeXpress database was created before 0.7.0 and cannot store --publish_n_jobs` / `--parquet_row_group_size` (exit 10) | Run once the `ALTER TABLE export_syncs ADD …` statement of the message in the LakeXpress DB, then `config create` again |
| `--force takes over an interrupted run: use it with --resume` (exit 10) | Add `--resume` |
| `Sync 'x' already exists` (exit 10) | Choose another `--sync_id` or delete the old configuration |
| `Invalid sync_id format` (exit 10) | 1–64 letters, digits, `_`, `-` |
| `Invalid incremental type 'timestamp'` (exit 10) | Use `datetime` (or `date`, `int`, `bigint`, `auto`) |
| `No LakeXpress licence found. Get a free 30-day trial licence at https://arpe.io…` (exit 13) | Save the emailed license as `~/.lakexpress/license.lic` / `%APPDATA%\LakeXpress\license.lic`, or pass `--license_file` (environment.md) |
| License expired (exit 13) | Trial over (30 days) or subscription ended: a new license file from arpe.io, same place; no reinstall |
| `FastBCP directory path is required for export operations` / `FastBCP executable not found in …` (exit 30; 10 before 0.5.0) | Keep `engine/` next to the binary, or pass `--fastbcp_dir_path` (or `sync --fastbcp_dir_path`) |
| Exit 34 | FastBCP older than 1.4.0 (`--fastbcp_dir_path` pointing to an old FastBCP): use the bundled one |
| Exit 13 during the export, FastBCP license error (FastBCP exit 99/100) | License issued before 2026-10-26 (no FastBCP block) and no `FastBCP.lic`: request an updated license, then `sync --resume` |
| A SQL Server, PostgreSQL, Teradata (or Oracle with `use_adbc: true`) source stops with exit 13 before the export | The license has no ADBC driver block: request an updated license, set `ARPEIO_ADBC_LICENCE_FILE`, or set `"use_adbc": false` on the source |
| `use_adbc` rejected (exit 10) | It must be the JSON boolean `true` or `false`, next to `ds_type` |
| `--unbounded_number_type … is only supported with a Snowflake publish target` (exit 10) | `varchar` and `decimal_strict` need `--publish_target` to be a Snowflake entry |
| `--unbounded_number_type decimal_strict needs the ADBC driver` (exit 10) | Set `"use_adbc": true` on the Oracle source |
| Oracle export fails naming a column and a value, with `decimal_strict` | The value does not fit `NUMBER(38,18)` (e.g. `1/3`, `1E-20`): use `varchar`, or `decimal` to let Snowflake round |
| SQL Server export fails on the server certificate after upgrading to 0.6.2+ | The export now uses the entry's TLS settings: `"trust_server_certificate": true` for a self-signed certificate |
| MotherDuck / DuckLake: *Unsupported compression codec "LZ4"* | Use `--compression_type Lz4Raw` (0.6.16+) or `Zstd`, not `Lz4` |
| Teradata export through ADBC cannot connect | No TLS on port 443 and no TTU client: install TTU (or set `ARPETERADATA_TTU_PATH`), or `"use_adbc": false` |
| Databricks `auth_mode: "oauth"` rejected | Use `"token"` (a service principal's token goes in `access_token`) |
| Redshift external table: publish fails with `… holds the folders of more than one baseline` (0.7.0+) | The watermark was reset: delete from S3 the folders of the earlier baseline and of its increments (the error names the baselines), then `'sync[publish]' --run_id <RUN_ID>` |
| Redshift external table: *Table already exists* on the second publish (exit 46, before 0.7.0) | Upgrade |
| DuckLake: *data_path is not set* with `--output_dir` and a new catalog (exit 46, before 0.7.0) | Upgrade |
| Snowflake: `Failed to create schema` though the schema exists (role without `CREATE SCHEMA`, before 0.7.0) | Upgrade, or `GRANT CREATE SCHEMA ON DATABASE`. 0.7.0+ only fails when the schema is missing |
| Redshift publishing stops: no `iam_role` | Add the role ARN to the Redshift entry (before 0.6.2 it created empty tables and reported success) |
| Exit 41 / 46 / 47 | Every table failed (nothing published) / publishing failed after a good export (`'sync[publish]'` again, before the next `sync`) / both had failures (`sync --resume`) |
| Exit 43 (0.6.8+) | The export job of at least one table could not be created (the log names it); the other tables were exported, the run is recorded as `failed` and nothing is published (Snowflake, 0.7.0+: the exported tables are). Fix the cause and run `sync` again, not `--resume`: incremental tables that were not published are exported again from their watermark |
| `cleanup` fails with `RUN_DELETE_FAILED`, and the run keeps blocking the next ones (before 0.6.7) | Upgrade to 0.6.7+ |
| Exit 45 | `--resume` with no incomplete run or an unknown `--run_id` (1 before 0.7.0); `'sync[publish]'` with no completed run |
| Every command exits 0 even on failure | LakeXpress before 0.6.0: read the log, or upgrade |
| `auth_mode: connection_string` source: FastBCP `Unknown argument found` (before 0.5.0), or the export rejects the string (before 0.6.2) | 0.6.2+ converts the string for FastBCP (`info.fastbcp_connection_string` to set it yourself); or use `classic` |
| `--log_dir` ignored, logs in the current directory (before 0.6.2) | Fixed in 0.6.2 |
| Publishing with a PostgreSQL LakeXpress DB logs `column "table_created" is of type boolean but expression is of type integer` (0.6.0) | Fixed in 0.6.1; the data was published |
| Teradata schema pattern (`SALES%`) matches nothing (before 0.5.0) | Fixed in 0.5.0; or list the databases |
| SQLite LakeXpress DB: every table exported single-threaded whatever `--fastbcp_p` (before 0.5.0) | Fixed in 0.5.0 |
| `Failed to connect to source database` (exit 12) | Host, port, `database` (Oracle: service name), firewall, credentials; `--log_level DEBUG` |
| PostgreSQL LakeXpress DB: `permission denied for schema public` | Make the user owner of the database (`ALTER DATABASE lakexpress_log OWNER TO …`) or `GRANT CREATE ON SCHEMA public` |
| SQL Server LakeXpress DB: `User does not have permission to perform this action. (15247)` | Add the user to `db_owner` in that database |
| MySQL LakeXpress DB: `Access denied … to database` (1044) | Database missing, wrong name, or missing `GRANT` |
| SQL Server `Incorrect syntax near '?'` (0.4.7 and earlier, `pymssql` path) | Fixed in 0.4.8; or set `trust_server_certificate` to use ODBC |
| Linux binary: `libcrypto.so.3: version 'OPENSSL_3.3.0' not found` (0.4.5–0.4.6) | Upgrade to 0.4.7+ |
| Oracle `ORA-12154` / `ORA-28000` / thick-mode library not found | Service name / account locked (`ALTER USER … ACCOUNT UNLOCK`) / `lib_dir` and `LD_LIBRARY_PATH`; 12.1+: remove `lib_dir` (thin mode) |
| SAP HANA export fails in FastBCP | Set `HDBDOTNETCORE` to the runtime folder |
| Snowflake: `no file of '<folder>' is registered in external table …`, or the publish stops saying the external table cannot take the run | An external `append` table created by an earlier version (before 0.6.10) cannot take a run of the current layout: reset the table's watermark (delete its `incremental_watermarks` row) and sync again; dropping the table alone is not enough |
| Oracle: WARNING `Could not read the current SCN of the Oracle source` (0.7.1+) | The run works, but reads each `ORA_ROWSCN` table once more. `GRANT SELECT ON SYS.V_$DATABASE` (or `EXECUTE ON SYS.DBMS_FLASHBACK`) to the source user |
| Oracle `ORA_ROWSCN` table: more rows exported than changed, duplicates with `append` | Oracle keeps one SCN per block unless the table has `ROWDEPENDENCIES`: use `!upsert` or `!delete_insert` |
| Incremental watermark does not advance | No new rows (`SELECT MAX(column)` equals the watermark), or, with a publish target (0.6.8+), the table was not published: check the publish step and its failed tables |
| An incremental table fails because its watermark lock is held (0.6.10+) | Another run is exporting it, or a crashed run left the lock: `lxdb locks`, then `lxdb release-locks --table_id <id> --confirm`, and run `sync` again (`--resume` does not retry this table) |
| A table fails with `Could not list the folder` / `Could not delete` (0.6.11+) | The storage credentials lack list / delete rights: S3 `s3:ListBucket` + `s3:DeleteObject`, GCS `Storage Object User`; then `sync --resume` |
| Exit 48 | `--generate_metadata` could not describe some exported tables (named in the summary: source catalog read, primary key, file write). The data is exported and published |
| Every export fails with `'ascii' codec can't decode byte …` on Linux (before 0.6.14) | No locale set (cron, systemd, `env -i`, minimal containers): set `LANG=C.UTF-8`, or upgrade |
| Db2 / Netezza source: exit 13 before any connection | The license has no ADBC driver block (needed even with Netezza `"use_adbc": false`) |
| Db2: exit 34 with `--fastbcp_dir_path` | That FastBCP is older than 1.7.0 (no `adbc_db2`): use the bundled one |
| Db2 / Netezza: exit 10 on the source entry | `auth_mode` not `classic`, missing `server` / `database` / `username` / `password`, unknown `sslmode`, Db2 `verify-ca` without `sslrootcert`, Db2 with `"use_adbc": false`, Netezza native with an `sslmode` other than `prefer` |
| Db2 / Netezza: no table found (exit 44) | Names are matched as the catalog stores them: upper case (`--source_schema_name SALES`). Db2 exports base tables only, Netezza user tables only |
| Db2 TLS cannot connect | Db2 serves TLS on a separate port: set it in `port` with `sslmode` |
| Db2 table with `TIME` column fails to publish to DuckLake | Known limit (32-bit milliseconds in Parquet); publish it elsewhere or exclude it |
| An incremental table fails before its export with `Failed to query MAX(…)` (0.6.8+; counted in exit 40 / 41) | The watermark column does not exist on that table or cannot be read: fix the `--incremental_table` spec (`config delete --confirm`, create again). Before 0.6.8 the table was treated as empty |
| Windows: every table export fails with `[WinError 2]` (before 0.6.6) | 0.6.6+ launches FastBCP through its absolute path; before, start LakeXpress from inside its `engine\` folder |
| Snowflake: files not found (before 0.6.2) | Storage `directory` ≠ stage URL; 0.6.2+ stops with an error instead |
| BigQuery `Dataset not found` | `location` of the entry vs bucket region |
| Databricks external tables fail | Missing storage credential / external location for the S3 path |
| MotherDuck `No files found that match the pattern` / `Missing or invalid credentials` | The storage entry used to create the `lakexpress_storage` secret is wrong (profile not resolvable…); test `SELECT count(*) FROM read_parquet('s3://…/*.parquet')` |
| Fabric `AADSTS7000215` | Client secret wrong or expired |
| `upsert` / `delete_insert` rejected at publish | Target not supported (Glue, Fabric Lakehouse), `--publish_method external` on Databricks / BigQuery, or no primary key on the source table. Before 0.6.8 it was also rejected (`requires primary key columns`, exit 46) when the table had a primary key: upgrade |
| Data added to the source shows up one or more syncs later | `--incremental_safety_lag` too large |
| Duplicates after re-running an incremental sync | `append` adds rows: use `!upsert` where supported, or deduplicate in queries |
