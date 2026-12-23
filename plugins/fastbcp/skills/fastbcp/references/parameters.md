# FastBCP – CLI parameter reference (1.8)

Always write **long flags** in generated commands. Short flags are listed only so you can read
existing scripts.

## Connection

| Long | Short | Value |
|---|---|---|
| `--connectiontype` | `-C` | `mssql` (default), `adbc_mssql`, `pgsql`, `pgcopy`, `adbc_pgsql`, `mysql`, `oraodp`, `adbc_oracle`, `hana`, `teradata`, `adbc_teradata`, `nzsql`, `adbc_netezza`, `adbc_db2` (1.7+), `adbc_informix` (1.9+), `clickhouse`, `odbc`, `oledb`, `backup_mssql` (1.5+), `backup_rman` (1.6.0+). `hanaexport` removed in 1.7: use `hana` |
| `--server` | `-S` | `host`, `host:port` (there is no `--port`), `host,port`, `host\instance`, `host:1521/service`, TNS alias. `adbc_db2`: `host[:port]`, port `50000` by default. `adbc_informix`: `host[:port]` of the DRDA listener, port `9089` by default. `backup_mssql`: the directory holding the backups. `backup_rman`: the directory of the backup pieces |
| `--database` | `-I` | database name; required with `adbc_db2` and `adbc_informix`. `backup_mssql`: the backup file, a pattern (`tpch_*.bak`) or a list separated by `;` (stripes; a full backup and its differential, 1.6.7+). `backup_rman`: the piece names, paths or patterns, `;` separated (`"full_*;ctl_*"`); 1.6.8+: relative to `--server` or absolute, `**` for any number of subdirectories (`"l0/*;l1/**"`), the whole incremental chain |
| `--trusted` | `-A` | switch: integrated auth. Refused by `adbc_teradata`, `adbc_db2` and `adbc_informix` |
| `--user` (alias `--sourceuser`) | `-U` | user name. With `backup_mssql` (1.6.6+): the file of the certificate's private key of an encrypted backup |
| `--password` (alias `--sourcepassword`) | `-X` | password. With `backup_mssql` (1.6.6+): the password of that key, if any. 1.8.1+: also a secret reference, `'{secret:<store>:<path>}'` ([secrets.md](secrets.md)) |
| `--sourceconnectstring` | `-g` | full connection string (overrides the above). 1.8.1+: the value of a key can be a secret reference |
| `--dsn` | `-N` | ODBC DSN |
| `--provider` | `-P` | OLE DB provider |
| `--applicationintent` | – | `ReadOnly` (default) / `ReadWrite` (SQL Server, OLE DB) |

Details: [connections.md](connections.md).

**Values (1.7+)**: the values of `--connectiontype`, `--parallelmethod`, `--parquetcompression`, `--boolformat`,
`--loglevel` and `--applicationintent` are case-insensitive, on the command line and in a YAML `--config`
(`--connectiontype MSSQL`, `parallelmethod: physical`, `--parquetcompression ZSTD`): FastBCP uses the canonical
spelling. Generate the canonical spelling anyway (older versions). An unknown value fails with
`Value … is not allowed for argument …`, e.g. `Value physycal is not allowed for argument m(parallelmethod)`.

## Source

| Long | Short | Value |
|---|---|---|
| `--query` | `-q` | `"SELECT …"`. `backup_mssql`: `SELECT … FROM [schema.]table`, then `ASOF(ts:…)` or `ASOF(lsn:…)` for a point in time (1.8.1+) |
| `--fileinput` | `-F` | path to a `.sql` file with one query, no trailing `;` |
| `--sourceschema` | `-s` | schema name |
| `--sourcetable` | `-T` | table name |

Use a query (`--query` / `--fileinput`) or a table (`--sourceschema` + `--sourcetable`). Combine both
when you need tokens, a parallel method, or a filtered export of a known table.

## Output

| Long | Short | Value |
|---|---|---|
| `--directory` | `-D` | local, UNC or cloud URI (`s3://`, `abs://`, `abfss://`, `gs://`, `onelake://`) |
| `--fileoutput` | `-o` | file name; **extension = format** |
| `--timestamped` | `-x` | switch: append `_yyyyMMddHHmm` |
| `--encoding` | `-e` | default `UTF-8` (text formats) |
| `--cloudprofile` | – | cloud credentials profile name |
| `--delimiter` | `-d` | CSV/TSV, default `\|`: always set it |
| `--quotes` | `-t` | CSV/TSV, `true` / `false` (default `false`): quote fields. A value is required: `--quotes true` |
| `--dateformat` | `-f` | default `yyyy-MM-dd HH:mm:sszzz` |
| `--decimalseparator` | `-n` | `.` or `,`, default `,`: always set it |
| `--noheader` | `-h` | switch: no header row |
| `--boolformat` | `-b` | `automatic` (default), `true/false`, `t/f`, `1/0` |
| `--parquetcompression` | – | `Zstd` (default), `Snappy`, `Gzip`, `Brotli`, `Lz4`, `Lz4Raw`, `None` |

Details and tokens: [outputs.md](outputs.md).

## Parallelism

| Long | Short | Value |
|---|---|---|
| `--parallelmethod` | `-m` | `None` (default), `Physical`, `RangeId`, `Ntile`, `DBPartition`, `Timepartition`, `DataDriven`, `Random`; deprecated: `Ctid`, `Physloc`, `Rowid`, `NZDataSlice` |
| `--distributekeycolumn` | `-c` | column or expression; Timepartition: `"(col, year, month)"` |
| `--paralleldegree` | `-p` | default `-2` |
| `--datadrivenquery` | `-Q` | query listing the DataDriven values |
| `--merge` | `-M` | `true` / `false` (default `false`). `true` is refused for Parquet, JSON and XLSX (1.8.1+) |

Details: [parallelism.md](parallelism.md).

## Advanced (long form only)

| Flag | Purpose |
|---|---|
| `--runid "<id>"` | Run identifier for log correlation; generated if omitted. Pass the scheduler's run id |
| `--loglevel "Information\|Debug"` | Log verbosity (default `Information`) |
| `--settingsfile "<path.json>"` | Settings file: logging (Serilog JSON) and, since 1.8.1, the secret stores |
| `--config "<path.yaml>"` | YAML file holding the run parameters |
| `--traceparent "<w3c>"` | W3C trace context for OpenTelemetry correlation |
| `--license "<path\|url\|content>"` | License location or content (default: `FastBCP.lic` in the current directory, then next to the binary (1.5+; before, next to the binary only)) |
| `--nobanner` | Hide the banner (scripts / CI) |
| `--version` | Print version |
| `--help` (also `-?`) | Print the usage and exit with code 0 (1.4+; before, `--help` exited with code 1 after parameter errors). Runs without a license, like `--version` |

Some doc examples use the aliases `--method` (for `--parallelmethod`), `--degree` (for
`--paralleldegree`) and `--licence`. Generate the canonical names.

## YAML config file (`--config`)

Lets the whole run live in one version-controlled file:

```yaml
# Usage: ./FastBCP --config orders.yaml
connection:
  type: mssql
  server: localhost
  database: tpch10
  trusted: true

source:
  schema: dbo
  table: orders

output:
  file: "mssql_orders_{startdate}.csv"
  directory: 'D:\temp\{database}\{schema}\{table}\full\'
  delimiter: "|"
  decimal_separator: "."
  date_format: "yyyy-MM-dd HH:mm:ss"
  encoding: UTF-8

performance:
  method: RangeId
  degree: -2
  distribute_key_column: o_orderkey
  merge: false

logging:
  run_id: mssql_to_csv_parallel-2_rangeid
```

In YAML paths the tokens appear as `{database}`, `{schema}`, `{table}`. All the keys (case-sensitive):

| Section | Keys |
|---|---|
| `connection` | `type`, `server`, `database`, `trusted`, `user`, `password`, `connect_string`, `dsn`, `provider`, `application_intent` |
| `source` | `query`, `file_input`, `schema`, `table` |
| `output` | `file`, `directory`, `delimiter`, `use_quotes`, `date_format`, `decimal_separator`, `encoding`, `no_header`, `timestamped`, `bool_format`, `parquet_compression` |
| `performance` | `parallelmethod` (or `method`), `degree`, `distribute_key_column`, `data_driven_query`, `merge` |
| `logging` | `run_id`, `settings_file`, `log_level`, `no_banner`, `traceparent` |
| `cloud` | `profile` |
| `licensing` | `license` |

- Values given on the command line win over the file. `${NAME}` in the file is replaced by that environment variable.
- Password (1.8.1+): `password: '{secret:env:DWH_PWD}'`, in quotes ([secrets.md](secrets.md)), never in clear.
- **Since 1.8.1, an unknown or misplaced key stops the run** (exit code 2) before anything is exported:
  `unknown key 'datadrivenquery' at top level; did you mean 'performance.data_driven_query'?`. Before, it was silently
  ignored: after an upgrade, a file that "worked" can fail on a key that never had any effect. Once corrected, the key
  applies, so check what it changes.

Since 1.7, YAML values are checked like command-line values (and are case-insensitive): an unknown value
(`parallelmethod: physycal`) fails with `Value physycal is not allowed for argument m(parallelmethod)`. Up to 1.6
it was silently ignored and the export did nothing: check the values of a YAML file that "ran" without output.
