# FastTransfer – Examples

These are adapted from the official docs and the README shipped with FastTransfer 1.1 to 1.3, with
canonical long flags. On 0.18 and older, replace `Physical` with the engine name given in each title.
Credentials such as `FastUser` / `FastPassword` are doc placeholders. In real commands use trusted auth or,
on 1.2, secret references (see SKILL.md, "Secrets", and the examples at the end).

## SQL Server → SQL Server, query, settings file (Linux)

```bash
./FastTransfer \
  --sourceconnectiontype "mssql" \
  --sourceserver "localhost" \
  --sourcedatabase "production" \
  --sourcetrusted \
  --targetconnectiontype "msbulk" \
  --targetserver "localhost" \
  --targetdatabase "warehouse" \
  --targettrusted \
  --targetschema "dbo" \
  --targettable "sales" \
  --query "select * from sales where order_date >= '2024-01-01'" \
  --runid "daily-sales-sync-2024-01-15" \
  --settingsfile "config/production-settings.json" \
  --loglevel information \
  --nobanner
```

## SQL Server → PostgreSQL, Random (PowerShell)

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "mssql" `
  --sourceserver "localhost" `
  --sourcedatabase "tpch_test" `
  --sourcetrusted `
  --targetconnectiontype "pgcopy" `
  --targetserver "localhost:5432" `
  --targetdatabase "tpch_import" `
  --targetuser "FastUser" `
  --targetpassword "FastPassword" `
  --targetschema "tpch_10" `
  --targettable "orders" `
  --query "select * from dbo.orders" `
  --parallelmethod "Random" `
  --distributekeycolumn "o_orderkey" `
  --degree 10 `
  --loadmode "Truncate"
```

## PostgreSQL → PostgreSQL, binary COPY with Physical (Ctid) (PowerShell)

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "pgcopy" `
  --sourceserver "localhost:5432" `
  --sourcedatabase "tpch" `
  --sourceuser "FastUser" `
  --sourcepassword "FastPassword" `
  --sourceschema "tpch_10" `
  --sourcetable "orders" `
  --targetconnectiontype "pgcopy" `
  --targetserver "localhost:15432" `
  --targetdatabase "tpch_import" `
  --targetuser "FastUser" `
  --targetpassword "FastPassword" `
  --targetschema "tpch_10" `
  --targettable "orders" `
  --parallelmethod "Physical" `
  --degree 10 `
  --loadmode "Truncate"
```

## PostgreSQL → SQL Server, DataDriven, license on a share (Linux)

```bash
./FastTransfer \
  --sourceconnectiontype "pgsql" \
  --sourceserver "localhost" \
  --sourcedatabase "production" \
  --sourceuser "FastUser" \
  --sourcepassword "FastPassword" \
  --targetconnectiontype "msbulk" \
  --targetserver "localhost" \
  --targetdatabase "warehouse" \
  --targettrusted \
  --targetschema "dbo" \
  --targettable "orders" \
  --query "SELECT * FROM orders WHERE order_date >= '2024-01-01'" \
  --parallelmethod DataDriven \
  --distributekeycolumn "EXTRACT(MONTH FROM order_date)" \
  --degree 4 \
  --license "//SharedUnc/licenses/FastTransfer/FastTransfer.lic"
```

## PostgreSQL → Oracle through ADBC, Physical (Ctid) (PowerShell, 1.0+)

The native pair (`pgsql` / `pgcopy` → `orabulk`) fails when the source table has a `date` column, as
`orders` does (troubleshooting.md, "Known limitations in 1.1"): this transfer uses `adbc_*` on both ends.
The Oracle names are in their stored case.

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "adbc_pgsql" `
  --sourceserver "localhost:5432" `
  --sourcedatabase "tpch" `
  --sourceuser "FastUser" `
  --sourcepassword "FastPassword" `
  --sourceschema "tpch_10" `
  --sourcetable "orders" `
  --targetconnectiontype "adbc_oracle" `
  --targetserver "localhost:1521/ORCLPDB" `
  --targetdatabase "ORCLPDB" `
  --targetuser "TPCH_IN" `
  --targetpassword "TPCH_IN" `
  --targetschema "TPCH_IN" `
  --targettable "ORDERS" `
  --parallelmethod "Physical" `
  --degree 4 `
  --loadmode "Truncate"
```

## Oracle → SQL Server, Physical (Rowid) (PowerShell)

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "oraodp" `
  --sourceserver "LOCALHOST:1521/ORCLPDB" `
  --sourcedatabase "ORCLPDB" `
  --sourceuser "TPCH_IN" `
  --sourcepassword "TPCH_IN" `
  --sourceschema "TPCH_IN" `
  --sourcetable "ORDERS_FLAT" `
  --targetconnectiontype "msbulk" `
  --targetserver "localhost" `
  --targetdatabase "tpch_test" `
  --targettrusted `
  --targetschema "dbo" `
  --targettable "orders" `
  --parallelmethod "Physical" `
  --loadmode "Truncate" `
  --degree 12
```

## SQL Server → MySQL (PowerShell)

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "mssql" `
  --sourceserver "localhost" `
  --sourcedatabase "tpch_test" `
  --sourcetrusted `
  --targetconnectiontype "mysqlbulk" `
  --targetserver "localhost" `
  --targetdatabase "tpch" `
  --targetuser "FastUser" `
  --targetpassword "FastPassword" `
  --targetschema "tpch" `
  --targettable "orders" `
  --query "select * from dbo.orders" `
  --parallelmethod "None" `
  --loadmode "Truncate"
```

## Read-only SQL Server source → SQL Server, Physical (Physloc), map by name (PowerShell)

`--sourceschema` and `--sourcetable` are required since 1.0; the `--query` filters that table.

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "mssql" `
  --sourceserver "localhost" `
  --sourcetrusted `
  --sourcedatabase "tpch_test" `
  --sourceschema "dbo" `
  --sourcetable "orders_15M" `
  --query "select * from dbo.orders_15M where o_orderdate >= '1995-01-01'" `
  --targetconnectiontype "msbulk" `
  --targetserver "localhost,11433" `
  --targettrusted `
  --targetdatabase "tpch_test" `
  --targetschema "dbo" `
  --targettable "orders_ccsi" `
  --loadmode "Truncate" `
  --batchsize 120000 `
  --parallelmethod "Physical" `
  --degree 10 `
  --mapmethod "Name"
```

## Partitioned SQL Server table → PostgreSQL, DBPartition (Linux, 0.18+)

One stream per partition of `lineitem_part` (partitioned by month), biggest first. No `--query` allowed.

```bash
./FastTransfer \
  --sourceconnectiontype "mssql" \
  --sourceserver "localhost" \
  --sourcedatabase "tpch" \
  --sourcetrusted \
  --sourceschema "dbo" \
  --sourcetable "lineitem_part" \
  --targetconnectiontype "pgcopy" \
  --targetserver "localhost:5432" \
  --targetdatabase "tpch" \
  --targetuser "postgres" \
  --targetpassword "mypassword" \
  --targetschema "public" \
  --targettable "lineitem" \
  --loadmode "Truncate" \
  --parallelmethod "DBPartition" \
  --degree 8
```

## SQL Server query → PostgreSQL, Timepartition by month (PowerShell, 0.18+)

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "mssql" `
  --sourceserver "localhost" `
  --sourcedatabase "tpch" `
  --sourcetrusted `
  --query "SELECT * FROM dbo.lineitem WHERE l_shipmode = 'AIR'" `
  --targetconnectiontype "pgcopy" `
  --targetserver "localhost:5432" `
  --targetdatabase "tpch" `
  --targetuser "postgres" `
  --targetpassword "mypassword" `
  --targetschema "public" `
  --targettable "lineitem_air" `
  --loadmode "Truncate" `
  --parallelmethod "Timepartition" `
  --distributekeycolumn "(l_shipdate,year,month)" `
  --degree 8
```

If the source needs compact date literals, set `$env:FASTTRANSFER_DATEFORMAT = "yyyyMMdd"` first
(bash: `export FASTTRANSFER_DATEFORMAT=yyyyMMdd`).

## Many CSV files → SQL Server, one file per thread (PowerShell)

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "duckdbstream" `
  --sourceserver ":memory:" `
  --query "SELECT * exclude filename FROM read_csv('D:\temp\FastBCP_lineitem_Extract\lineitem*.CSV', filename=true)" `
  --targetconnectiontype "msbulk" `
  --targetserver "localhost" `
  --targettrusted `
  --targetdatabase "tpch_test" `
  --targetschema "dbo" `
  --targettable "lineitem" `
  --parallelmethod "DataDriven" `
  --distributekeycolumn "filename" `
  --datadrivenquery "select file from glob('D:\temp\FastBCP_lineitem_Extract\*.CSV')" `
  --mapmethod "Name" `
  --loadmode "Truncate" `
  --degree 16
```

## Hive-partitioned Parquet → PostgreSQL (PowerShell)

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "duckdbstream" `
  --sourceserver ":memory:" `
  --query "SELECT * FROM read_parquet('D:\DATA\sales\year=*/month=*\*.parquet', hive_partitioning=true)" `
  --targetconnectiontype "pgcopy" `
  --targetserver "localhost:5432" `
  --targetuser "postgres" `
  --targetpassword "YourPassword" `
  --targetdatabase "sales" `
  --targetschema "public" `
  --targettable "sales_data" `
  --parallelmethod "DataDriven" `
  --distributekeycolumn "year || '-' || month" `
  --datadrivenquery "select distinct year || '-' || month as partition_key from read_parquet('D:\DATA\sales\year=*/month=*\*.parquet', hive_partitioning=true)" `
  --mapmethod "Name" `
  --loadmode "Truncate" `
  --degree 12
```

## ODBC DSN source → SQL Server (PowerShell)

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "odbc" `
  --sourcedsn "DSNMySQLTPCH" `
  --sourcedatabase "tpch" `
  --sourceuser "FastUser" `
  --sourcepassword "FastPassword" `
  --query "select * from tpch.orders_part LIMIT 10" `
  --targetconnectiontype "msbulk" `
  --targetserver "localhost" `
  --targetdatabase "tpch_test" `
  --targettrusted `
  --targetschema "dbo" `
  --targettable "orders_part" `
  --parallelmethod "None" `
  --loadmode "Append"
```

## Db2 → SQL Server through ADBC, usual flags (PowerShell, 1.0+)

`adbc_*` on both ends. The target names are written in their stored case; the `--license` file holds the
FastTransfer block and the ADBC driver block.

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "adbc_db2" `
  --sourceserver "dbhost:50000" `
  --sourcedatabase "TPCH" `
  --sourceuser "db2inst1" `
  --sourcepassword $env:DB2_PASSWORD `
  --sourceschema "TPCH_SF10" `
  --sourcetable "ORDERS" `
  --targetconnectiontype "adbc_mssql" `
  --targetserver "localhost\SS2025" `
  --targettrusted `
  --targetdatabase "tpch_test" `
  --targetschema "dbo" `
  --targettable "orders" `
  --parallelmethod "None" `
  --license "FastTransfer.lic"
```

## PostgreSQL → SQL Server through ADBC, RangeId (Linux, 1.0+)

```bash
./FastTransfer \
  --sourceconnectiontype "adbc_pgsql" \
  --sourceserver "pghost:5432" \
  --sourcedatabase "tpch" \
  --sourceuser "$FT_SOURCE_USER" \
  --sourcepassword "$FT_SOURCE_PASSWORD" \
  --sourceschema "public" \
  --sourcetable "lineitem" \
  --targetconnectiontype "adbc_mssql" \
  --targetserver "sqlhost:1433" \
  --targetdatabase "tpch" \
  --targetuser "$FT_TARGET_USER" \
  --targetpassword "$FT_TARGET_PASSWORD" \
  --targetschema "dbo" \
  --targettable "lineitem" \
  --loadmode "Truncate" \
  --parallelmethod "RangeId" \
  --distributekeycolumn "l_orderkey" \
  --degree 4 \
  --license "/opt/fasttransfer/FastTransfer.lic"
```

## Oracle → PostgreSQL through ADBC, connection strings (Linux, 1.0+)

The connection strings use the drivers' `uri=` form (not ADO.NET keywords); a password holding `@`, `:`
or `/` must be percent-encoded. `ORA_URI` and `PG_URI` are shell variables set beforehand, e.g.
`uri=oracle://user:password@orahost:1521/orclpdb1` and `uri=postgresql://user:password@pghost:5432/tpch`.

```bash
./FastTransfer \
  --sourceconnectiontype "adbc_oracle" \
  --sourceconnectstring "$ORA_URI" \
  --sourceschema "TPCH" \
  --sourcetable "ORDERS" \
  --targetconnectiontype "adbc_pgsql" \
  --targetconnectstring "$PG_URI" \
  --targetschema "public" \
  --targettable "orders" \
  --loadmode "Truncate" \
  --parallelmethod "Physical" \
  --degree 4
```

## Oracle → SQL Server, target table created by FastTransfer (PowerShell, 1.1+)

`--loadmode Create` creates `stg.ORDERS` when it does not exist (the schema `stg` must exist), and
truncates it when it does. `--inferdatatype best` scans the Oracle table once to pick strict types
(`INT`, `DECIMAL(p,s)`, `DATE`) in place of floats and timestamps.

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "oraodp" `
  --sourceserver "orahost:1521/ORCLPDB1" `
  --sourceuser "SALES" `
  --sourcepassword "mypassword" `
  --sourceschema "SALES" `
  --sourcetable "ORDERS" `
  --targetconnectiontype "msbulk" `
  --targetserver "localhost" `
  --targettrusted `
  --targetdatabase "dwh" `
  --targetschema "stg" `
  --targettable "ORDERS" `
  --loadmode "Create" `
  --inferdatatype "best"
```

## SQL Server backup files → PostgreSQL, Physical (Linux, 1.1+)

The full backup and its differentials are read from `/backup/mssql`, without SQL Server; the latest
version of `dbo.orders` they hold is loaded. A backup source needs an `adbc_*` target, and `Physical`
gives each of the 8 streams one slice of the table.

```bash
./FastTransfer \
  --sourceconnectiontype "backup_mssql" \
  --sourceserver "/backup/mssql" \
  --sourcedatabase "tpch_full.bak;tpch_diff_*.bak" \
  --sourceschema "dbo" \
  --sourcetable "orders" \
  --targetconnectiontype "adbc_pgsql" \
  --targetserver "localhost:5432" \
  --targetdatabase "tpch" \
  --targetuser "postgres" \
  --targetpassword "mypassword" \
  --targetschema "public" \
  --targettable "orders" \
  --loadmode "Truncate" \
  --parallelmethod "Physical" \
  --degree 8
```

## Oracle RMAN backup sets → SQL Server, Physical (PowerShell, 1.1+)

`--sourcedatabase` names the level 0 directory and, with `**`, every file under the level 1 directory.

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "backup_rman" `
  --sourceserver "D:\RMAN" `
  --sourcedatabase "l0;l1/**" `
  --sourceschema "TPCH" `
  --sourcetable "ORDERS" `
  --targetconnectiontype "adbc_mssql" `
  --targetserver "localhost" `
  --targettrusted `
  --targetdatabase "tpch" `
  --targetschema "dbo" `
  --targettable "orders" `
  --loadmode "Truncate" `
  --parallelmethod "Physical" `
  --degree 8
```

## SQL Server → PostgreSQL, password from the Windows Credential Manager (PowerShell, 1.2+)

Create the credential once, logged on as the account that runs the job (`cmdkey` asks for the password):
`cmdkey /generic:DWH_PROD_loader /user:loader /pass`. The reference is single-quoted.

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "mssql" `
  --sourceserver "sqlprod01" `
  --sourcetrusted `
  --sourcedatabase "ERP" `
  --sourceschema "dbo" `
  --sourcetable "orders" `
  --targetconnectiontype "pgcopy" `
  --targetserver "pghost:5432" `
  --targetdatabase "dwh" `
  --targetuser "loader" `
  --targetpassword '{secret:wincred:DWH_PROD_loader}' `
  --targetschema "stg" `
  --targettable "orders" `
  --parallelmethod "Ntile" `
  --distributekeycolumn "order_id" `
  --degree 8 `
  --loadmode "Truncate"
```

## Connection strings with secret references (1.2+)

With a connection string, the reference goes **inside** it (a reference in `--targetpassword` is then
refused):

```powershell
# SQL Server, native bulk load
--targetconnectiontype "msbulk" `
--targetconnectstring "Server=sqldwh01;Database=DWH;User ID=loader;Password={secret:wincred:DWH_PROD_loader}"

# Arpe.io ADBC driver for SQL Server
--targetconnectiontype "adbc_mssql" `
--targetconnectstring "uri=sqlserver://sqldwh01:1433/?database=DWH;adbc.arpemssql.username=loader;adbc.arpemssql.password={secret:wincred:DWH_PROD_loader}"

# PostgreSQL URI: the password of the user
--sourceconnectiontype "adbc_pgsql" `
--sourceconnectstring "uri=postgresql://erp_reader:{secret:file:erp_reader}@pgprod:5432/erp?sslmode=verify-full"
```

## SQL Server backup → PostgreSQL, a table at a point in time (Linux, 1.1.6+)

The full backup and every log backup up to the point; the table is read as `RESTORE ... STOPAT` would
leave it at 10:15 (server local time). The database must be in the FULL recovery model.

```bash
./FastTransfer \
  --sourceconnectiontype "backup_mssql" \
  --sourceserver "/backup/mssql" \
  --sourcedatabase "erp_full.bak;erp_log_*.trn" \
  --query "SELECT * FROM dbo.orders ASOF(ts:2026-12-07T10:15:00)" \
  --targetconnectiontype "adbc_pgsql" \
  --targetserver "pghost:5432" \
  --targetdatabase "dwh" \
  --targetuser "loader" \
  --targetpassword '{secret:file:dwh_loader}' \
  --targetschema "audit" \
  --targettable "orders_20261207_1015" \
  --loadmode "Create" \
  --parallelmethod "Physical" \
  --degree 8
```

## Informix → PostgreSQL, RangeId (Linux, 1.3+)

The server's DRDA listener (9089 by default). The target table is created when it does not exist.

```bash
./FastTransfer \
  --sourceconnectiontype "adbc_informix" \
  --sourceserver "ifxserver:9089" \
  --sourcedatabase "stores" \
  --sourceuser "FastUser" \
  --sourcepassword '{secret:env:IFX_PWD}' \
  --sourceschema "informix" \
  --sourcetable "orders" \
  --targetconnectiontype "adbc_pgsql" \
  --targetserver "pgserver:5432" \
  --targetdatabase "dwh" \
  --targetuser "FastUser" \
  --targetpassword '{secret:env:DWH_PWD}' \
  --targetschema "public" \
  --targettable "orders" \
  --loadmode "Create" \
  --parallelmethod "RangeId" \
  --distributekeycolumn "order_num" \
  --degree 4
```

## SQL Server backup → SQL Server, the net changes of a table (PowerShell, 1.3+)

The changes committed after an LSN, one row per key, with `__action` (`I`, `U`, `D`). The table needs a
primary key, and Change Data Capture for `net` on a rowstore table.

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "backup_mssql" `
  --sourceserver "D:\MSSQLBACKUP" `
  --sourcedatabase "erp_full.bak;erp_log_*.trn" `
  --query "SELECT * FROM dbo.orders CHANGES(FROMLSN:0000002E:00000191:0001, MODE:net)" `
  --targetconnectiontype "adbc_mssql" `
  --targetserver "sqldwh01" `
  --targettrusted `
  --targetdatabase "dwh" `
  --targetschema "stg" `
  --targettable "orders_changes" `
  --loadmode "Create" `
  --parallelmethod "Physical" `
  --degree 4
```

## PostgreSQL → SQL Server, only what changed, merged by key (PowerShell, 1.5+)

The rows updated since a date are updated in the target, the new ones inserted. The rows deleted in the source stay
in the target.

```powershell
.\FastTransfer.exe `
  --sourceconnectiontype "pgcopy" `
  --sourceserver "pghost:5432" `
  --sourceuser "app" `
  --sourcepassword '{secret:wincred:SALES_app}' `
  --sourcedatabase "sales" `
  --query "SELECT * FROM public.orders WHERE updated_at >= '2027-01-01'" `
  --targetconnectiontype "msbulk" `
  --targetserver "localhost" `
  --targettrusted `
  --targetdatabase "dwh" `
  --targetschema "dbo" `
  --targettable "orders" `
  --loadmode "Merge" `
  --keycolumns "order_id" `
  --mapmethod "Name"
```

## SQL Server log backups → PostgreSQL, a copy kept up to date, deletes included (Linux, 1.5+)

The lower bound is the upper bound of the previous run. Same prerequisites as the net changes above.

```bash
./FastTransfer \
  --sourceconnectiontype "backup_mssql" \
  --sourceserver "/backups/erp" \
  --sourcedatabase "erp_full.bak;erp_log_*.trn" \
  --query "SELECT * FROM dbo.orders CHANGES(FROMLSN:0000002E:00000191:0001, TOLSN:0000002F:00000038:0001, MODE:net)" \
  --targetconnectiontype "adbc_pgsql" \
  --targetserver "pghost:5432" \
  --targetuser "loader" \
  --targetpassword '{secret:file:dwh_loader}' \
  --targetdatabase "dwh" \
  --targetschema "public" \
  --targettable "orders" \
  --loadmode "Merge" \
  --keycolumns "order_id" \
  --mapmethod "Name"
```

## Docker: CSV files → SQL Server

See [environment.md](environment.md#docker).
