# FastBCP – Examples

These are adapted from the official docs. Credentials such as `FastUser` / `FastPassword` are doc placeholders. In real
commands use `--trusted` or a secret reference (1.8.1+, [secrets.md](secrets.md)); up to 1.7, shell variables.

## SQL Server → CSV, integrated auth, filtered query (Linux)

```bash
./FastBCP \
  --connectiontype mssql \
  --server "localhost" \
  --database "AdventureWorks" \
  --trusted \
  --query "SELECT OrderID, OrderDate, CustomerName, TotalAmount, IsShipped FROM Sales.Orders WHERE OrderDate >= '2024-01-01'" \
  --directory "/exports/sales" \
  --fileoutput "orders_{startdate}.csv" \
  --delimiter "," \
  --quotes true \
  --dateformat "yyyy-MM-dd HH:mm:ss" \
  --decimalseparator "." \
  --boolformat "1/0" \
  --encoding "UTF-8"
```

## SQL Server → CSV, Ntile, custom logging settings (PowerShell)

```powershell
.\FastBCP.exe `
  --connectiontype mssql `
  --server localhost `
  --database "tpch10_collation_bin2" `
  --trusted `
  --query "SELECT * FROM dbo.orders" `
  --directory "D:\temp" `
  --fileoutput "mssql_orders.csv" `
  --parallelmethod Ntile `
  --distributekeycolumn "o_orderkey" `
  --paralleldegree 7 `
  --settingsfile "D:\logs\config\FastBCP_Settings.json"
```

## SQL Server → CSV, Timepartition by year/month (Linux)

```bash
./FastBCP \
  --connectiontype "mssql" \
  --server "localhost" \
  --database "tpch_copy" \
  --user "FastUser" \
  --password "FastPassword" \
  --sourceschema "tpch_10" \
  --sourcetable "orders_date_sorted" \
  --directory "/data/export/TestPartition" \
  --fileoutput "orders.csv" \
  --decimalseparator "," \
  --delimiter "|" \
  --dateformat "yyyy-MM-dd HH:mm:ss" \
  --encoding "UTF-8" \
  --parallelmethod "Timepartition" \
  --distributekeycolumn "(o_orderdate,year,month)" \
  --paralleldegree 16 \
  --merge false \
  --runid "mssql_to_csv_parallel8_timepartition"
```

## PostgreSQL → Parquet, DataDriven on an expression, license file (Linux)

```bash
./FastBCP \
  --connectiontype pgsql \
  --server "localhost:15432" \
  --database "tpch10" \
  --user "FastUser" \
  --password "FastPassword" \
  --query "SELECT * FROM dbo.orders" \
  --directory "/temp" \
  --fileoutput "pgsql_orders.parquet" \
  --parallelmethod DataDriven \
  --distributekeycolumn "YEAR(o_orderdate)" \
  --paralleldegree 7 \
  --merge false \
  --runid "pgsql_to_parquet_parallel_datadriven" \
  --license "//SharedUnc/licenses/fastbcp/fastbcp.lic"
```

## PostgreSQL partitioned table → Parquet, one folder per partition (Linux)

```bash
export FASTBCP_DBPARTITION_TARGET_MODE=HIVE

./FastBCP \
  --connectiontype "pgsql" \
  --server "localhost:5432" \
  --database "tpch" \
  --user "FastUser" \
  --password "FastPassword" \
  --sourceschema "tpch_10" \
  --sourcetable "orders_partitioned" \
  --parallelmethod "DBPartition" \
  --paralleldegree 8 \
  --directory "/data/export/orders" \
  --fileoutput "orders.parquet" \
  --merge false \
  --runid "pgsql_to_parquet_dbpartition"
```

## PostgreSQL → OneLake, Physical (Linux)

```bash
export AZURE_TENANT_ID="YOUR_TENANT_ID"
export AZURE_CLIENT_ID="APPLICATION_ENTRA_ID"
export AZURE_CLIENT_SECRET="Your_AZClient_Secret"

./FastBCP \
  --connectiontype "pgsql" \
  --server "localhost:5432" \
  --database "ecommerce" \
  --user "postgres" \
  --password "postgres" \
  --sourceschema "sales" \
  --sourcetable "orders" \
  --query "SELECT * FROM orders WHERE order_date between '2024-01-01' and '2024-12-31'" \
  --directory "onelake://myworkspace/mylakehouse/{sourcedatabase}/{sourceschema}/{sourcetable}/year=2024/" \
  --fileoutput "orders_2024.parquet" \
  --parallelmethod "Physical" \
  --paralleldegree 8
```

## MySQL → CSV, DataDriven on a status column (PowerShell)

```powershell
.\FastBCP.exe `
  --connectiontype "mysql" `
  --server "localhost:3306" `
  --database "test" `
  --user "root" `
  --password "password" `
  --sourceschema "test" `
  --sourcetable "orders" `
  --directory "C:\temp" `
  --fileoutput "mysql_orders_dd.csv" `
  --decimalseparator "." `
  --delimiter "|" `
  --dateformat "yyyy-MM-dd HH:mm:ss" `
  --encoding "UTF-8" `
  --parallelmethod "DataDriven" `
  --distributekeycolumn "status" `
  --paralleldegree 10 `
  --merge false `
  --runid "mysql_to_csv_parallel10_datadriven"
```

## Oracle → Excel, Physical, debug logging (PowerShell)

```powershell
.\FastBCP.exe `
  --connectiontype "oraodp" `
  --server "localhost:1521/OraService" `
  --database "tpch" `
  --user "FastUser" `
  --password "FastPassword" `
  --sourceschema "TPCH" `
  --sourcetable "ORDERS" `
  --directory "D:\temp" `
  --fileoutput "orders.xlsx" `
  --encoding "UTF-8" `
  --parallelmethod Physical `
  --paralleldegree 7 `
  --merge false `
  --loglevel "Debug" `
  --runid "oracle_to_excel_parallel_physical" `
  --settingsfile "C:\config\oracle-export.json" `
  --nobanner
```

## Oracle → Google Cloud Storage, Physical (Linux)

```bash
./FastBCP \
  --connectiontype "oraodp" \
  --server "localhost:1521/ORCLPDB1" \
  --user "FastUser" \
  --password "FastPassword" \
  --sourceschema "SALES" \
  --sourcetable "ORDERS" \
  --directory "gs://warehouse-bucket/oracle-export/orders" \
  --fileoutput "orders.parquet" \
  --parallelmethod "Physical" \
  --paralleldegree 8 \
  --merge false
```

(The docs' version of this example sets `--merge "True"`, but merge is documented as not available
for cloud targets, so `false` is used here.)

## Netezza via ADBC → Parquet, Physical (PowerShell)

```powershell
.\FastBCP.exe `
  --connectiontype adbc_netezza `
  --sourceconnectstring "Server=nps-host;Port=5480;Database=SALES;User ID=admin;Password=FastPassword" `
  --sourceschema "ADMIN" `
  --sourcetable "ORDERS" `
  --directory "D:\export\orders" `
  --fileoutput "orders.parquet" `
  --parallelmethod Physical `
  --paralleldegree 8
```

`Physical` resolves to `Ctid` on PostgreSQL, `Rowid` on Oracle and `NZDataSlice` on Netezza. On
FastBCP 1.3 or older, write those names instead.

## SQL Server backup file → Parquet, no restore, Physical (PowerShell, 1.5+)

```powershell
.\FastBCP.exe `
  --connectiontype "backup_mssql" `
  --server "D:\Backups\MSSQL" `
  --database "tpch_full.bak" `
  --sourceschema "dbo" `
  --sourcetable "orders" `
  --directory "D:\export\{sourcetable}" `
  --fileoutput "{sourcetable}.parquet" `
  --parallelmethod "Physical" `
  --paralleldegree 8
```

No credentials: `--server` is the backup directory and `--database` the backup file. `Physical`
resolves to `Pages`.

## Encrypted SQL Server backup → Parquet, no restore (1.6.6+)

`WITH ENCRYPTION`, a TDE database, or both. The key file and its password stand for the user's own.

```powershell
.\FastBCP.exe `
  --connectiontype "backup_mssql" `
  --server "D:\Backups\MSSQL" `
  --database "sales_encrypted.bak" `
  --sourceuser "D:\Secure\Keys\MyCert.pvk" `
  --sourcepassword $env:KEY_PASSWORD `
  --sourceschema "dbo" `
  --sourcetable "orders" `
  --directory "D:\export\orders" `
  --fileoutput "orders.parquet" `
  --parallelmethod "Physical" `
  --paralleldegree 8
```

```bash
./FastBCP \
  --connectiontype "backup_mssql" \
  --server "/var/opt/mssql/backup" \
  --database "sales_encrypted.bak" \
  --sourceuser "/secure/keys/MyCert.pvk" \
  --sourcepassword "$KEY_PASSWORD" \
  --sourceschema "dbo" \
  --sourcetable "orders" \
  --directory "/export/orders" \
  --fileoutput "orders.parquet" \
  --parallelmethod "Physical" \
  --paralleldegree 8
```

A key without a password takes no `--sourcepassword`. Two certificates (a backup `WITH ENCRYPTION` of a TDE
database): `--sourceuser "backup_cert.pvk;tde_cert.pvk"`, with one password for both.

## Full backup and its differential → Parquet, no restore (1.6.7+)

PowerShell, the two files named:

```powershell
.\FastBCP.exe `
  --connectiontype "backup_mssql" `
  --server "D:\Backups\MSSQL" `
  --database "sales_full.bak;sales_diff.bak" `
  --sourceschema "dbo" `
  --sourcetable "orders" `
  --directory "D:\export\orders" `
  --fileoutput "orders.parquet" `
  --parallelmethod "Physical" `
  --paralleldegree 8
```

Linux, a pattern over a directory of backups of one database:

```bash
./FastBCP \
  --connectiontype "backup_mssql" \
  --server "/var/opt/mssql/backup" \
  --database "sales_*.bak" \
  --sourceschema "dbo" \
  --sourcetable "orders" \
  --directory "/export/orders" \
  --fileoutput "orders.parquet" \
  --parallelmethod "Physical" \
  --paralleldegree 8
```

The whole table comes out, in its latest version: the newest full backup and the newest differential taken from it, in
any order and whatever the files are called. Older backups can match the pattern. A file `WITH NOINIT` holding both needs
only its name. An encrypted differential adds `--sourceuser` and `--sourcepassword`, as above. If a backup that could be
the newest cannot be used, the export fails and names it (see connections.md).

## Full backup + log backups → Parquet, the table at the end of the log (1.7.5+)

```bash
./FastBCP \
  --connectiontype "backup_mssql" \
  --server "/var/opt/mssql/backup" \
  --database "sales_full.bak;sales_diff.bak;sales_log_*.trn" \
  --sourceschema "dbo" \
  --sourcetable "orders" \
  --directory "/export/orders" \
  --fileoutput "orders.parquet" \
  --parallelmethod "Physical" \
  --paralleldegree 8
```

```powershell
.\FastBCP.exe `
  --connectiontype "backup_mssql" `
  --server "D:\Backups\MSSQL" `
  --database "sales_full.bak;sales_log_*.trn" `
  --sourceschema "dbo" `
  --sourcetable "orders" `
  --directory "D:\export\orders" `
  --fileoutput "orders.parquet" `
  --parallelmethod "Physical" `
  --paralleldegree 8
```

The table comes out as it is at the end of the last log backup, in any order of the files. Without a differential, the
log backups follow the full backup. To read the log the `.bak` file holds without `.trn` files, set
`FASTBCP_APPLY_SOURCEDB_LOGS=true` (bash `export FASTBCP_APPLY_SOURCEDB_LOGS=true`, PowerShell
`$env:FASTBCP_APPLY_SOURCEDB_LOGS = "true"`) before the run.

## Table at a point in time from backups → Parquet (1.8.1+)

```powershell
.\FastBCP.exe `
  --connectiontype "backup_mssql" `
  --server "D:\Backups\MSSQL" `
  --database "sales_full.bak;sales_log_*.trn" `
  --query "SELECT * FROM dbo.orders ASOF(ts:2026-12-07T10:15:00)" `
  --directory "D:\export\orders_1015" `
  --fileoutput "orders.parquet" `
  --parallelmethod "Physical" `
  --paralleldegree 8
```

The `orders` table as it was at 10:15, local time of the database server. Rules: connections.md, "Point in time".

## Changes of a table from log backups → Parquet, incremental load (Linux, 1.7.3+)

```bash
./FastBCP \
  --connectiontype "backup_mssql" \
  --sourceconnectstring "adbc.arpemsbackup.path=/var/opt/mssql/backup;adbc.arpemsbackup.file=\"sales_full.bak;sales_log_1.trn;sales_log_2.trn\";adbc.arpemsbackup.read_mode=changes" \
  --sourceschema "dbo" \
  --sourcetable "orders" \
  --directory "/export/orders_changes" \
  --fileoutput "orders_changes.parquet" \
  --parallelmethod "None"
```

`net_changes` gives one row per key as it is at the end, `deletes` the keys deleted. Keep the highest `__commit_lsn` for
the next run. Rules: connections.md, "Changes of a table".

## Oracle RMAN backup → Parquet, no restore, Physical (Linux, 1.6.0+)

```bash
./FastBCP \
  --connectiontype "backup_rman" \
  --server "/backup/rman/orcl" \
  --database "full_*" \
  --sourceschema "SALES" \
  --sourcetable "ORDERS" \
  --directory "/export/{sourcetable}" \
  --fileoutput "{sourcetable}.parquet" \
  --parallelmethod "Physical" \
  --paralleldegree 8
```

No credentials: `--server` is the directory of the backup pieces and `--database` their names or patterns.
Several patterns: `--database "db_*;ctl_*"` (quoted). A table of another PDB, a column subset (a LOB column
left out): `--query "SELECT EMPLOYEE_ID, LAST_NAME FROM HRPDB.HR.EMPLOYEES"`. `Physical` resolves to `Pages`.

## Oracle RMAN level 0 + incremental backups → Parquet (Windows, 1.6.8+)

```powershell
.\FastBCP.exe `
  --connectiontype "backup_rman" `
  --server "D:\Backups\RMAN\ORCL" `
  --database "l0\*;l1\**" `
  --sourceschema "SALES" `
  --sourcetable "ORDERS" `
  --directory "D:\export\{sourcetable}" `
  --fileoutput "{sourcetable}.parquet" `
  --parallelmethod "Physical" `
  --paralleldegree 8
```

The whole table comes out, in its latest version: the level 0 in `l0`, the level 1 to 4 backups in a directory per
day below `l1` (`**`: any number of subdirectories). Names and order do not matter, older backups can match. All in
one directory: `--database "ORCL_*"`; everything below `--server`: `--database "**"`. Each entry must match a file.
An incremental backup without its level 0, or a chain with a hole, fails the export and names the backup needed
(see connections.md). The level 0 only: `$env:FASTBCP_BACKUP_RESTORE_POINT = "full"` (older rows).

## Striped SQL Server backup → Parquet (Linux, 1.5+)

```bash
./FastBCP \
  --connectiontype "backup_mssql" \
  --server "/var/opt/mssql/backup" \
  --database "tpch_*.bak" \
  --sourceschema "dbo" \
  --sourcetable "lineitem" \
  --directory "/export/lineitem" \
  --fileoutput "lineitem.parquet" \
  --parallelmethod "Physical" \
  --paralleldegree 8
```

The pattern must match every stripe of the backup. A list works too:
`--database "tpch_1.bak;tpch_2.bak;tpch_3.bak"`. A column subset uses a `--query` with no filter, e.g.
`--query "SELECT OrderID, CustomerID, OrderDate FROM Sales.Orders"`.

## Teradata via ADBC → Parquet, Ntile (Linux)

```bash
export FASTBCP_TTU_PATH=/opt/teradata/client/20.00   # only needed for the legacy-port logon

./FastBCP \
  --connectiontype adbc_teradata \
  --server "td-host" \
  --database "TPCH" \
  --user "FastUser" \
  --password "FastPassword" \
  --sourceschema "TPCH" \
  --sourcetable "ORDERS" \
  --directory "/data/export/orders" \
  --fileoutput "orders.parquet" \
  --parallelmethod Ntile \
  --distributekeycolumn "o_orderkey" \
  --paralleldegree 8
```

## Db2 via ADBC → Parquet, Ntile, no IBM client (1.7+)

Linux:

```bash
./FastBCP \
  --connectiontype adbc_db2 \
  --server "db2server.company.corp:50000" \
  --database "SAMPLE" \
  --user "$FASTBCP_USER" \
  --password "$FASTBCP_PASSWORD" \
  --sourceschema "DB2ADMIN" \
  --sourcetable "ORDERS" \
  --directory "/data/export" \
  --fileoutput "orders.parquet" \
  --parallelmethod Ntile \
  --distributekeycolumn "ORDER_ID" \
  --paralleldegree 8
```

Windows (PowerShell):

```powershell
.\FastBCP.exe `
  --connectiontype adbc_db2 `
  --server "db2server.company.corp:50000" `
  --database "SAMPLE" `
  --user $env:FASTBCP_USER `
  --password $env:FASTBCP_PASSWORD `
  --sourceschema "DB2ADMIN" `
  --sourcetable "ORDERS" `
  --directory "C:\temp" `
  --fileoutput "orders.parquet" `
  --parallelmethod Ntile `
  --distributekeycolumn "ORDER_ID" `
  --paralleldegree 8
```

`--database` is required; the port defaults to `50000`. No `--trusted`. Parquet only: for CSV, use `odbc` (below).
TLS: a `--sourceconnectstring` on the SSL port instead of `--server` / `--database` / `--user` / `--password`
(see connections.md). A Db2 `--query` can use `CURRENT DATE - 30 DAYS` (1.7+).

## Db2 range-partitioned table → Parquet, one export per data partition (Linux, 1.7+)

```bash
./FastBCP \
  --connectiontype adbc_db2 \
  --server "db2server.company.corp:50000" \
  --database "SAMPLE" \
  --user "$FASTBCP_USER" \
  --password "$FASTBCP_PASSWORD" \
  --sourceschema "DB2ADMIN" \
  --sourcetable "SALES_HISTORY" \
  --directory "/data/export/sales_history" \
  --fileoutput "sales_history.parquet" \
  --parallelmethod DBPartition \
  --paralleldegree 4
```

Each thread reads one data partition (Db2 for LUW). A table that is not range partitioned, or Db2 for i, falls back
to `None` with a warning. PowerShell: same arguments, `.\FastBCP.exe` and `` ` `` continuations,
`$env:FASTBCP_USER` / `$env:FASTBCP_PASSWORD`.

## DB2 via ODBC → CSV, Ntile (PowerShell)

For Parquet, prefer `adbc_db2` (1.7+, above). Keep `odbc` and IBM's driver for other formats or Db2 for z/OS. With
IBM's driver on a Windows with a decimal comma, `DECIMAL` values came out multiplied by 10^scale up to 1.6: fixed
in 1.7 (FastBCP adds `Patch2=15`).

```powershell
.\FastBCP.exe `
  --connectiontype "odbc" `
  --sourceconnectstring "Driver={IBM DB2 ODBC DRIVER};Database=SAMPLE;Hostname=db2server.company.corp;Port=25010;Protocol=TCPIP;Uid=db2user;Pwd=password;CurrentSchema=DB2ADMIN" `
  --query "SELECT * FROM DB2ADMIN.ORDERS" `
  --directory "C:\temp" `
  --fileoutput "db2_orders.csv" `
  --decimalseparator "." `
  --delimiter "|" `
  --dateformat "yyyy-MM-dd HH:mm:ss" `
  --encoding "UTF-8" `
  --parallelmethod "Ntile" `
  --distributekeycolumn "ORDER_ID" `
  --paralleldegree -2 `
  --merge false
```

## Informix via ADBC → Parquet, RangeId, no Informix client (1.9+)

Linux:

```bash
./FastBCP \
  --connectiontype adbc_informix \
  --server "ifxserver.company.corp:9089" \
  --database "stores" \
  --user "informix" \
  --password '{secret:file:ifx_reader}' \
  --sourceschema "informix" \
  --sourcetable "orders" \
  --directory "/data/export/orders" \
  --fileoutput "orders.parquet" \
  --parallelmethod RangeId \
  --distributekeycolumn "order_num" \
  --paralleldegree 8
```

Windows (PowerShell), a query with an Informix row limit:

```powershell
.\FastBCP.exe `
  --connectiontype adbc_informix `
  --server "ifxserver.company.corp:9089" `
  --database "stores" `
  --user "informix" `
  --password '{secret:wincred:IFX_stores_reader}' `
  --query "SELECT FIRST 100000 order_num, customer_num, order_date, ship_charge FROM orders ORDER BY order_date DESC" `
  --directory "C:\temp" `
  --fileoutput "last_orders.parquet" `
  --parallelmethod None
```

`--server` is the **DRDA** listener (`drsoctcp`, port `9089` by default), not the SQLI port. `--database` is required,
logged or not. No `--trusted`. Parquet only: for CSV, use `odbc` (below). Keep `None` with `FIRST n`: with a parallel
method the limit applies to each chunk. TLS: the `drsocssl` port and `SSL Mode=verify-full;SSL Root Cert=<ca.pem>` in
`--sourceconnectstring` (connections.md).

## Informix via ODBC → CSV (PowerShell, 1.9+)

IBM's Db2 ODBC / CLI driver over DRDA. Since 1.9 FastBCP sees the Informix server: it adds `Patch2=15` (on 1.8.x and
older, add it yourself, or `DECIMAL` values are multiplied by 10^scale on a decimal-comma Windows) and writes Informix
SQL for the parallel methods. `DATE` columns come out as timestamps.

```powershell
.\FastBCP.exe `
  --connectiontype "odbc" `
  --sourceconnectstring "Driver={IBM DB2 ODBC DRIVER};Hostname=ifxserver.company.corp;Port=9089;Protocol=TCPIP;Database=stores;Uid=informix;Pwd={secret:wincred:IFX_stores_reader};Authentication=SERVER" `
  --query "SELECT order_num, customer_num, order_date, ship_charge FROM orders" `
  --directory "C:\temp" `
  --fileoutput "ifx_orders.csv" `
  --decimalseparator "." `
  --delimiter "|" `
  --parallelmethod "Ntile" `
  --distributekeycolumn "order_num" `
  --paralleldegree 4 `
  --merge false
```

## SQL Server backup: who deleted what (log events, 1.9+)

```bash
./FastBCP \
  --connectiontype backup_mssql \
  --server "/var/opt/mssql/backup" \
  --database "sales_full.bak;sales_log_*.trn" \
  --query "SELECT * FROM arpemsbackup.log_events WHERE commit_time >= '2026-12-07 08:00:00' AND action IN ('DELETE', 'TRUNCATE')" \
  --directory "/export/sales_events" \
  --fileoutput "events.parquet" \
  --parallelmethod None
```

One row per delete, truncate or drop, with the table, the row count, the commit time and LSN, the transaction name and
the login SID. `arpemsbackup.log_events_summary` gives counts per minute instead. The `WHERE` takes only `commit_time`,
`action`, `schema_name`, `table_name` and `object_id`, joined by `AND` (connections.md, "Log events").

## Docker: SQL Server → S3

See [environment.md](environment.md#docker).
