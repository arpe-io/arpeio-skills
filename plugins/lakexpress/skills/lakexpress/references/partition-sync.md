# LakeXpress – Partition-level incremental sync (0.7.1+)

One watermark per **value of a column** instead of one per table: for a table that holds many series added
over time, such as a historian `History` table (one series per `TagName`). A new tag gets its first load
while the others go on from where they were. "Partition" and "tag" mean one value of that column.

**SQL Server source only. Publish to Snowflake only**, or files only (no publish target). Another source or
target, or `--generate_metadata`: exit 10. Needs FastBCP 1.8.1+ (bundled; older: exit 34). For other sources,
use `--incremental_table` (incremental.md).

## Setup

```bash
./LakeXpress config create \
  --auth_file credentials.json --lxdb_auth_id lxdb_postgres --sync_id history_sync \
  --source_db_auth_id historian --source_db_name Runtime --source_schema_name dbo --include "History" \
  --incremental_partition_config "table=dbo.History;partition_column=TagName;partition_source=tags.csv;column=DateTime;type=datetime;start=2026-01-01" \
  --target_storage_id s3_lake --sub_path historian \
  --publish_target snowflake_prod --publish_method internal \
  --fastbcp_p 4

./LakeXpress sync --auth_file credentials.json --lxdb_auth_id lxdb_postgres --sync_id history_sync
```

| Key of `--incremental_partition_config` | Required | Value |
|---|---|---|
| `table` | yes | `schema.table`; one option per table, not also in `--incremental_table` |
| `partition_column` | yes | the tag column |
| `partition_source` | one of the two | `.csv` (header row, tags in the first column) or `.sql` (one `SELECT` / `WITH`) |
| `partition_source_table` | one of the two | `[database.]schema.table` on the source server; tags read from its column named like `partition_column` |
| `column` | yes | watermark column: `datetime`, `datetime2`, `smalldatetime`, `datetimeoffset` |
| `type` | yes | `datetime` (only value) |
| `start` | no | `YYYY-MM-DD[ HH:MM[:SS]]`, lower bound of a first load and of a reload |

| Option | Default | Meaning |
|---|---|---|
| `--incremental_partition_safety_lag` | 300 | seconds; upper bound = source clock, cut to the minute, minus the lag |
| `--incremental_partition_tz_value` | `UTC` | `UTC` or `LOCAL`: **must match the times in the watermark column** (ask the user); the wrong one skips rows |
| `--incremental_partition_tz_column` | `none` | time zone column to filter on that value (AVEVA: `wwTimeZone`) |

- The list of tags is read again at every sync. A tag no longer listed is not exported and keeps its watermark;
  listed again, it goes on from there.
- Advise an index that starts with the tag column, and a source login that can only read.
- **`--fastbcp_p`** exports several tags at once. To S3, 250 tags took 86 s with 1 (default), 32 s with 4, 26 s
  with 8. To a local disk with many small tags, keep 1 (10,000 tags: 224 s with 1, 522 s with 4).
- Each sync writes one file per tag, also without new rows: 2,000 tags took 10 to 12 minutes per sync to S3 with
  `--fastbcp_p 1`. Do not suggest a sync every few minutes for thousands of tags.

## Reload tags

For rows that arrived late, or were changed or deleted in the source:

```bash
./LakeXpress 'sync[reset_partition]' --auth_file credentials.json --lxdb_auth_id lxdb_postgres \
  --sync_id history_sync --table dbo.History --partition_values "Pump.1,Pump.2"
```

It only marks them; the next `sync` reloads them from `start`, replaces their rows in Snowflake and deletes
their old files. `--all_partitions` marks every tag. Values are compared exactly: one unknown value and nothing
is marked (exit 20). A tag with a comma, or that starts with a space, needs `--all_partitions`. If the reload
fails, the old rows stay and the next sync tries again. With separate `'sync[export]'` / `'sync[publish]'`,
mark after the publish.

## What happened → what to do

| Situation | Exit | Do |
|---|---|---|
| Some tags failed | 40 (41 if no table succeeded) | `sync --resume` (only what is missing) or a new `sync`. The other tags are published and moved |
| Publish failed | 46 | fix, then a new `sync`: it publishes these rows first, nothing twice |
| New source column | 46 | internal: `ALTER TABLE … ADD COLUMN`; external: `ALTER EXTERNAL TABLE … ADD COLUMN`; then `sync` |
| Snowflake table dropped | 46 | `'sync[reset_partition]' … --all_partitions`, then `sync` |
| Configuration deleted and created again | 46 | drop the table, new `--sub_path`, load everything again |
| Killed or crashed | – | check that no LakeXpress **or FastBCP** process is left (`kill -9` leaves FastBCP running), then `sync --resume --force --run_id <RUN_ID>`. The error of the next `sync` gives the run id |
| `cleanup` returns 1 | 1 | it kept a run with unfinished tags; its message gives the command that finishes it |
| Old files of a reload not deleted | 40 | give write, list and delete rights on the folder named in the error, then `sync` |

## Limits

- Late rows (after the lag), updates and deletes in the source: seen only by a reload, always of the whole tag.
- **One sync per Snowflake table and per `--sub_path`.** A reload deletes the files of the tag in every
  `partitions_to_*` folder of the table, those of another sync included. Not always detected.
- The first publish creates the table; refused on a table made by a normal sync or another tool.
- Internal table: do not change or drop the column `_lx_partition_folder`.
- External table: no space or quote in schema, table or `--sub_path` names, no source column spelled `VALUE`.
- Use the same Snowflake user for every sync. `run` does not support these tables. `{date}`, `{timestamp}`,
  `{uuid}` are refused in the publish patterns.
- Files: `<schema>/<table>/partitions_to_<upper bound>/lx_partition=<key>/`; read with `hive_partitioning = false`.
- Not tested: Windows, a real AVEVA historian, Azure / GCS / OneLake.

Docs: https://lakexpress-docs.arpe.io/latest/advanced/incremental/partitions
