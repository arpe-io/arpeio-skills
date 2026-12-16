# LakeXpress – Incremental syncs

A table listed with `--incremental_table` exports only the rows past its **watermark**; every other table
of the configuration is fully exported on each sync. Watermarks live in the LakeXpress DB.

One watermark per tag instead of one per table (SQL Server, 0.7.1+): partition-sync.md.

## Spec

```text
--incremental_table "schema.table:column:type[:i|:e][@start_value][!strategy]"
```

Repeat the flag for each table (`config create` only).

| Part | Values |
|---|---|
| `schema.table` | Source table |
| `column` | Watermark column (index it; ideally set on insert and never updated) |
| `type` | `date`, `datetime` (also for timestamp columns), `int`, `bigint`, `auto` (resolved at each run from `MAX(column)`: timestamp → `datetime`, date → `date`, number → numeric; 0.6.10+, before numeric only). **Not** `timestamp` or `integer` |
| `:e` / `:i` | Lower bound `column > watermark` (`:e`, default) or `column >= watermark` (`:i`). Not an include/exclude switch |
| `@start_value` | Initial watermark instead of a full first export, e.g. `@2025-01-01` |
| `!strategy` | `append` (default), `upsert`, `delete_insert` |

Examples:

```bash
--incremental_table "sales.orders:o_orderdate:date"
--incremental_table "sales.orders:created_date:date:i@2025-01-01!upsert"
--incremental_table "events.pageviews:event_time:datetime!append"
--incremental_table "sales.orders:order_id:bigint"
--incremental_safety_lag 3600
```

An invalid spec (`Invalid incremental type …`) or the same table given twice makes `config create` exit
10 with nothing created (0.6.14+). Before 0.6.14 the configuration was saved without its incremental
tables and then ran full exports: `config delete --sync_id … --confirm` and create it again.

## How the bounds are computed

Each export has a lower bound `d_old` (the previous watermark, none on the first run) and an upper
bound `d_new`, read from the source at the start of the run:

| Case | Upper bound `d_new` |
|---|---|
| Any type, no safety lag | `MAX(column)` |
| `date`, `datetime` with `--incremental_safety_lag` | `min(MAX(column), now − lag)` |
| Empty table, `date` / `datetime` | `now − lag` |
| Oracle `ORA_ROWSCN` (`int`, `bigint`, `auto`), 0.7.1+ | the current SCN of the database, also for an empty table (see below) |
| Empty table, `int` / `bigint` / `auto` | none: the table is skipped for the run (watermark unchanged) and exported once it has rows. The run is not failed by it (exit 0 if the rest succeeds) and the other tables are exported and published; the target table is created by the first run that has rows |

- `now` is the **source's** clock (`CURRENT_TIMESTAMP`), since the column holds its values; UTC with a
  warning if it cannot be read.
- First run (no watermark): `WHERE column <= d_new` (all existing rows).
- Next runs: `WHERE column > d_old AND column <= d_new` (`>=` with `:i`); `d_old` is the previous `d_new`.
- Without a lag, a row committed later with a value lower than or equal to the watermark is never
  exported (long transactions, timestamp set before the commit). Set `--incremental_safety_lag` to the
  longest delay between a row's timestamp and its commit: rows newer than `now − lag` wait for the
  next run. For `int` / `bigint` columns, choose one that only grows as rows are written.
- The upper bound never goes below the stored watermark (e.g. after raising the lag): the table then
  exports no rows and its watermark stays.
- A `MAX(column)` query that fails (unknown column, missing privilege) is an error of that table,
  counted as a failed table (exit 40 or 41); it is not treated as an empty table.
- One table whose export job cannot be created does not drop the others; the run then exits 43.
- Timestamp watermarks keep the fraction of a second (`2026-07-01 08:00:00.75`, 0.6.14+). On SQL Server
  `datetime2(7)`, Oracle `TIMESTAMP(7..9)`, Db2 `TIMESTAMP(7..12)` and SAP HANA `TIMESTAMP`, `MAX(column)`
  is also read as text to keep every digit. Before 0.6.14 the watermark was cut to whole seconds and
  rows in the same second as the maximum waited for a later row; existing watermarks keep working.
- Oracle bounds are written with `TO_DATE` / `TO_TIMESTAMP` and an explicit format (0.6.10+; before,
  `DATE` / `TIMESTAMP` watermarks failed with `ORA-01861`). SQL Server `datetimeoffset` watermark
  columns are not supported.
- SQL Server behind an Always On listener: `MAX(column)` and the export use the same
  `application_intent`. With `"ReadOnly"` and several secondaries, add a lag larger than the replica
  lag, or point `server` at one secondary.
- Before 0.6.2 the lag was applied to empty tables only.
- Before 0.6.8 an empty table with an `int` / `bigint` / `auto` column stopped job creation
  (`d_new must be set before getting folder name`): the tables after it in the same schema were not
  exported and the run still exited 0.

## Oracle `ORA_ROWSCN`

`ORA_ROWSCN`, the SCN of the last change, serves a table without a usable date or key column:

```bash
--incremental_table "SALES.ORDERS:ORA_ROWSCN:bigint!upsert"
```

- Since 0.7.1 the upper bound is the current SCN, read once per run for all such tables: no row is
  skipped, no safety lag is needed, and the watermark moves on every run, even when no row changed.
- The source user needs `GRANT SELECT ON SYS.V_$DATABASE` (or `SELECT_CATALOG_ROLE`), or `EXECUTE` on
  `SYS.DBMS_FLASHBACK`. Without either, the run logs one WARNING naming the grants and uses
  `MAX(ORA_ROWSCN)`, which reads the whole table once more on every run (the only way before 0.7.1).
- Use `!upsert` or `!delete_insert`: unless the table was created with `ROWDEPENDENCIES`, Oracle keeps
  one SCN per data block, so one updated row exports its whole block again. With `append` the other
  rows of the block are loaded twice.

## When the watermark moves

| Configuration | The watermark of a table moves… |
|---|---|
| No publish target | when the table is exported |
| With a publish target | when the table is **published**: on Snowflake `sync`, during the run, right after each table (0.7.0+); otherwise at the end of the publish step |

- With a publish target, a run that was exported but not delivered (publish error, publish skipped
  after an export error, interrupted run) leaves the watermark where it was: the next run reads the
  same rows again from the source. Nothing is lost and no reset is needed.
- After exit 40, the tables that were exported are published and move their watermark; the failed ones
  keep theirs (0.7.0+; before, `sync` published an older run and no table of this one moved).
- After a publish with failed tables, the published tables move their watermark and only the failed ones
  are read again: always with `sync` on Snowflake (0.7.0+); on DuckLake (0.6.10+), Redshift, Databricks
  and Fabric Warehouse (0.7.0+), and with `'sync[publish]'` on Snowflake, provided
  `--publish_table_pattern` is `{table}`. On the other targets, or with another table pattern, no
  watermark moves and the next `sync` reads every incremental table of the run again: with `append`,
  rows already published can then be loaded twice (`upsert` and `delete_insert` are not affected). To
  avoid it, before the next `sync` run `'sync[publish]'` after exit 46, or `sync --resume` after exit 47
  (the run is then `failed`, and `'sync[publish]'` alone would take an older one). Both leave out the
  increments already delivered (0.7.0+), and the watermarks move once nothing fails.
- A resumed run (`--resume`) moves the watermarks like a normal run and exports into its run folder
  (0.6.10+; before, the resumed table was exported in full and, without a publish target, its rows
  were exported again by the next sync).
- `'sync[export]'` then `'sync[publish]'`: each `'sync[export]'` starts from the last **published**
  point, so two exports without a publish in between write folders that overlap
  (`incremental_from_<d_old>_to_<d_new>` with the same `<d_old>` and a larger `<d_new>`). Publish the
  latest completed run, which `'sync[publish]'` does by default: it holds every row since the last
  publish. The folders of the runs that were not published stay in storage and are not used, except by
  a Redshift `external` table, which reads them too (publishing.md).
- A watermark that does not advance: no new rows (`SELECT MAX(column)`; except `ORA_ROWSCN`), or the
  table was not published (check the publish step and its failed tables).
- Before 0.6.8 the watermark moved at export: the rows of a run that was never published (publish
  error, two exports before one publish, crash) were lost until a new baseline.

## Loading strategies (what the publish step does with the new rows)

| Strategy | Does | Primary key |
|---|---|---|
| `append` | inserts the new rows | not needed |
| `upsert` | `MERGE`: updates matching rows, inserts the others (MotherDuck, DuckLake: delete by key + insert) | required |
| `delete_insert` | deletes target rows whose key is in the batch, inserts the batch | required |

- `append`: what the target table holds depends on the target:

| Target and method | `append` table |
|---|---|
| Snowflake `internal` / `external` (0.6.8+), DuckLake (0.6.10+) | baseline replaces the table, each later run adds its rows |
| Redshift `internal` / `external`, Databricks `internal`, Fabric Warehouse (0.7.0+; before, last run only, or exit 46 for Redshift `external`) | same. Redshift `external` reads every run folder of the table: see publishing.md before a watermark reset |
| BigQuery `internal` | each run adds its rows, a new baseline too: drop the table before one |
| Databricks `external` (warning in the log), BigQuery `external`, MotherDuck, Glue, Fabric Lakehouse `internal` | the **last run only**: use `internal` (Databricks, BigQuery) or `!upsert` where supported |

- An increment that an earlier publish of the same run delivered is not published again (0.7.0+).
- `upsert` / `delete_insert`: the key is the primary key found on the source table at schema
  discovery. Before 0.6.8 the publish stopped with exit 46 (`requires primary key columns`) even when
  the table had one.

Support: `upsert` / `delete_insert` on Snowflake, Redshift, MotherDuck, DuckLake (as persistent internal
tables whatever `--publish_method`), Databricks and BigQuery (with `--publish_method internal`), Fabric
Warehouse. Not on Fabric Lakehouse or AWS Glue. A pre-flight check fails the publish with the table name
when a strategy is unsupported or the table has no primary key. Without publishing, the strategy has no
effect: each run writes the new rows' files.

| Scenario | Strategy |
|---|---|
| Append-only events, logs, metrics, transactions | `append` |
| Master data, order status, CDC on `updated_at` | `upsert` |
| Rows rewritten as a whole by the source | `delete_insert` |

## Locks

Incremental syncs lock their tables in the LakeXpress DB so that two runs don't move the same watermark.
After a crash, first finish the run with `sync --resume --force` (0.7.0+): it releases the locks of the
tables it exports again and, since 0.7.1, of those already exported, whose watermark it moves. In 0.7.0, check
`lxdb locks` after it: such a table can stay locked with its old watermark; once released, the next run exports
those rows again.
A crashed or killed sync leaves locks that block the next runs: a table whose lock is held is a failed
table of the run (exit 40 / 41, the error names the lock; 0.6.10+; before, the table was silently
exported in full as a non-incremental table). Release it:

```bash
./LakeXpress lxdb locks --auth_file credentials.json --lxdb_auth_id lxdb_postgres
./LakeXpress lxdb release-locks --auth_file credentials.json --lxdb_auth_id lxdb_postgres --max_age_hours 2 --confirm
./LakeXpress lxdb release-locks --auth_file credentials.json --lxdb_auth_id lxdb_postgres --table_id 42 --confirm
```

## Inspecting and resetting watermarks

Tables in the LakeXpress DB: `incremental_tables` (one row per configured table), `incremental_watermarks`
(current `last_exported_value` = next `d_old`, `d_new`, `last_export_at`, `rows_exported`),
`incremental_export_history` (one row per run: `d_old`, `d_new`, `export_mode` `baseline` /
`incremental`, `status`).

```sql
SELECT t.source_schema, t.source_table, t.incremental_column, t.incremental_type, t.strategy,
       w.last_exported_value, w.d_new, w.last_export_at, w.rows_exported
FROM incremental_tables t
LEFT JOIN incremental_watermarks w ON w.incremental_table_id = t.incremental_table_id
WHERE t.sync_id = 'YOUR_SYNC_ID';
```

No `--reset-watermarks` flag. To reload everything: `config delete --confirm` and recreate the
configuration (new watermarks). For one table (manual): delete its row from `incremental_watermarks`; the
next sync exports it as a new baseline. Before that, delete the old run folders of a Redshift `external`
table, and drop a BigQuery `internal` `append` table.

After upgrading to 0.7.0+, reset these tables once, since they miss rows: incremental tables on Redshift
`internal` (`append`), Databricks `internal` and Fabric Warehouse, which held their last run only; and
Snowflake `upsert` / `delete_insert` tables when the sync has publish patterns, since they are now created
under the pattern names (drop the old ones, named after the source). For a Redshift `external` table,
whose increments could not be published before (exit 46) and can overlap in S3, delete the old run folders
and reset it too.

Run folders are inside the table folder since 0.6.10 (`<schema>/<table>/<run folder>/`, export.md).
Files exported before stay where they were. A Snowflake `external` `append` table created by 0.6.8 or
0.6.9 cannot take a run of the new layout (the publish stops with an error, or exit 46 for a run
exported before the upgrade): reset the watermark of the table and run the sync again; the new baseline
replaces the external table. Dropping the table is not enough.

## Tips

- Every LakeXpress DB backend works since 0.6.2; before, use PostgreSQL, SQL Server or SQLite (DuckDB
  did not save the incremental tables).
- Duplicates after re-running: use `!upsert` (where supported) or deduplicate at query time.
- To track both inserts and updates on different columns, use two configurations.
- `--log_level DEBUG` on `sync` shows the bounds used per table.
