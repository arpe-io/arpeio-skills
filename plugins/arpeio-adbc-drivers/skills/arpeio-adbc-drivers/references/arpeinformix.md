# ArpeInformix – IBM Informix ADBC driver (0.2.10)

Load name `arpeinformix`. Native DRDA over TCP or TLS (no Informix Client SDK, no ODBC, no JDBC). Options
`adbc.arpeinformix.*`. ADBC 1.1.0. For Db2, which also speaks DRDA, use ArpeDb2: this driver refuses a
server that is not Informix.

## Targets

| Server | State |
|---|---|
| Informix 14.10 | Validated (main target) |
| Informix 15 | Validated; client information options kept only from the logon |
| Informix 12.10 | Validated, TLS not tested; the encrypted logon cannot be used there (plain logon, with a warning) |

What the server needs:

- **A DRDA listener** (`drsoctcp` in `sqlhosts`, its name in `DBSERVERALIASES`, then a restart), port
  **9089** by convention. Port 9088 (`onsoctcp`) speaks SQLI: the driver cannot use it.
- **A logged database** (`WITH LOG` or `WITH BUFFERED LOG`), name of at most 18 bytes.
- **A known code set**: UTF-8, or the Western / Central European and Cyrillic single-byte ones. Greek,
  Turkish and Baltic ones are not supported (text cannot be read).

Clients: Linux x64 (glibc 2.28+); a Windows x64 DLL is published but not yet validated against a server.
No macOS. OpenSSL linked in. Not supported: `ExecutePartitions` / `ReadPartition`, Substrait, Kerberos,
client certificates.

## Connecting

A discrete option always wins over the same field from a URI or connection string, whatever the order.
`server`, `database`, `username` and `password` are all required.

**URI** (`uri`): `informix://[user[:password]@]host[:port][/database][?key=value&…]` (also
`arpeinformix://`). The path is the **database name**. Percent-encode special characters in the password
(or leave it out and pass `adbc.arpeinformix.password`). IPv6 in brackets. Query parameters: `user`,
`password`, `database` / `dbname`, `sslmode`, `sslrootcert`, `sslhostname`, `tls_profile`,
`trusted_context`; anything else, or a repeated one, is refused.

```text
informix://etl:<pw>@ifx.example.com:9090/stores?sslmode=verify-full
```

**Connection string** (`adbc.arpeinformix.connection_string`, ADO.NET): case-insensitive keys, unknown or
repeated keys refused.

| Keys | Field |
|---|---|
| `Server`, `Hostname`, `Host`, `Data Source`, `Address`, `Addr`, `Network Address` | server (also `host,port`, `tcp:host,port`) |
| `Port` / `Database`, `Initial Catalog` | port / database |
| `User ID`, `UID`, `User` / `Password`, `PWD` | login |
| `sslmode`, `sslrootcert`, `sslhostname` / `HostNameInCertificate`, `tls_profile` | TLS |
| `trusted_context` | trusted connection |

Every other option is a discrete option.

## Options (database, `db_kwargs`)

Booleans: `true`/`false`, `1`/`0`, `yes`/`no`, `on`/`off`. A bad value → `INVALID_ARGUMENT`
`Invalid <key> '<value>' (expected ...)`; too long a value is refused, never cut.

| Key | Default | Notes |
|---|---|---|
| `adbc.arpeinformix.server` / `.port` / `.database` | – / `9089` / – | Target; the port of the DRDA listener |
| `adbc.arpeinformix.username` / `.password` | – | Also the standard `username` / `password` |
| `adbc.arpeinformix.auth.mechanism` | unset (negotiate) | `password`, `encrypted_password`; an explicit value is never switched |
| `adbc.arpeinformix.auth.encryption` | `auto` | `des`, or `aes` (no Informix version does AES: the connection fails) |
| `adbc.arpeinformix.auth.require_encryption` | `false` | Never send the password in clear |
| `adbc.arpeinformix.trusted_context` | `false` | Ask for a trusted connection, below |
| `adbc.arpeinformix.sslmode` | `disable` | `require`, `verify-ca`, `verify-full` |
| `adbc.arpeinformix.sslrootcert` / `.sslhostname` | – | CA PEM (or the self-signed certificate) / name `verify-full` checks |
| `adbc.arpeinformix.tls_profile` | `default` | `pqc`, `cnsa2`, `cnsa1`; env `ARPEIO_ADBC_TLS_PROFILE` |
| `adbc.arpeinformix.login_timeout` | `30` | Whole logon, seconds, `0` = none |
| `adbc.arpeinformix.query_timeout` | `0` | Per wait; on expiry `TIMEOUT` and **the connection is closed** |
| `adbc.arpeinformix.keepalive` / `_idle` / `_interval` / `_count` | `true` / 60 / 10 / 6 | TCP keepalive |
| `adbc.arpeinformix.alternate_servers` | – | `host[:port],…` (max 16), tried in order at connect only |
| `adbc.arpeinformix.connect_retry_count` / `_delay` | 0 / 3 | Extra rounds / seconds between rounds |
| `adbc.arpeinformix.client.application_name` / `.workstation` / `.user` / `.accounting` | – | Session labels in `sysmaster:syssesappinfo`; also connection options |
| `adbc.arpeinformix.buffer_size` | `32000` | Rows per Arrow batch (also statement) |
| `adbc.arpeinformix.batch_max_bytes` | `0` | Byte cap per batch (also statement) |
| `adbc.arpeinformix.qryblksz` | `0` (1 MiB) | DRDA query block bytes, `512..10485760` |
| `adbc.arpeinformix.max_lob_bytes` | 64 MiB | Larger large-object value → error naming the column |
| `adbc.arpeinformix.defer_prepare` | `true` | Prepare travels with the first execute (SQL errors reported there) |
| `adbc.arpeinformix.defer_select_commit` | `false` | `true`: a short autocommit `SELECT` costs one round trip instead of two |
| `adbc.arpeinformix.ingest.commit_interval_rows` | `0` | Commit every N rows (autocommit on) |
| `adbc.arpeinformix.ingest.max_rejected_rows` | `0` | `-1` / N: set bad rows aside instead of failing |
| `adbc.arpeinformix.trace` / `_file` / `_sql` | `off` / stderr / `true` | DRDA trace (`summary`, `hex`); env `ARPEINFORMIX_TRACE*` too |

Read-only connection options: `adbc.arpeinformix.auth.negotiated_mechanism`,
`.auth.negotiated_encryption`, `.tls.version`, `.tls.group`, `.tls.cipher`, `.tls.profile`,
`.connected_server`. Standard: `adbc.connection.autocommit`,
`adbc.connection.transaction.isolation_level`. `adbc.connection.db_schema` takes only the connected
user's name: a schema is the **owner** of a table, so write `owner.table`.

Statement options: `buffer_size`, `batch_max_bytes`, `defer_prepare`, `date_int_columns`,
`bulk.chunk_rows` (1048576), `ingest.varchar_length` (4000), `ingest.create_table_suffix` (e.g.
`LOCK MODE ROW`), `ingest.rejected_rows` (read-only JSON), `call.out_params`; standard
`adbc.ingest.temporary`.

## Authentication

| Mode | Set | Notes |
|---|---|---|
| Password (default) | `username` + `password` | Without TLS: encrypted logon (DES) first, plain only if the server does not offer it, with a stderr warning. Inside TLS: plain |
| Encrypted password only | `auth.mechanism=encrypted_password` or `auth.require_encryption=true` | 14.10 and 15. Protects against passive listening only; fails on 12.10 |
| PAM (LDAP / Active Directory set up on the server) | `username` + `password`, port of the PAM listener | `pamauth=(password)` only; challenge mode does not exist over DRDA |
| Trusted connection | `trusted_context=true` | Needs a `CREATE TRUSTED CONTEXT` on the server |

- **No Kerberos**: Informix does not offer it over DRDA; the Kerberos options are refused
  (`NOT_IMPLEMENTED`). No token logon, no password change at logon.
- Real protection is TLS `verify-full`.
- **Switching user** on a trusted connection: set `adbc.arpeinformix.trusted_context.password` (when the
  context asks for one), then `adbc.arpeinformix.trusted_context.user`, with
  `conn.adbc_connection.set_options(...)`. Finish or close open results and commit first; temporary
  tables are dropped, and a switch the server refuses closes the connection.

## TLS

**On a listener of its own** (`drsocssl`): `port` must be that listener's port.

| `sslmode` | Encrypts | Verifies |
|---|---|---|
| `disable` (default) | no | – |
| `require` | yes | chain only if `sslrootcert` is set |
| `verify-ca` | yes | chain against `sslrootcert` (required) |
| `verify-full` | yes | chain + host name |

- Trust: `sslrootcert`, else the system CA store (`verify-full`). Connecting by IP / alias / tunnel →
  `sslhostname`. TLS 1.2+.
- A strict `tls_profile` never connects outside TLS (unset `sslmode` then means `require`); the server's
  listener must support its algorithms.

## Transactions, isolation, locks

- Autocommit on (default): each statement commits when it ends, a query at end of data or when its
  stream is released. Autocommit off: DDL rolls back too; closing rolls back.
- Isolation is set with the ADBC option; `SET ISOLATION` in SQL has no effect. The default is committed
  read. `repeatable_read` and `serializable` fetch **one row per round trip**: avoid them on large reads.
- **Informix does not wait for a lock**: a statement that meets one fails at once. Run
  `SET LOCK MODE TO WAIT 30` on the connection to wait.
- Cancel (`adbc_cancel`) closes the connection: reconnect.

## Types

Read: `SMALLINT`/`INTEGER`/`BIGINT` (and `SERIAL`, `INT8`, …) → int16/32/64; `SMALLFLOAT`/`FLOAT` →
float32/64; `DECIMAL(p,s)`, `MONEY` → decimal128(p,s) (31 digits at most); `DECIMAL(p)` without a scale →
**float64** (cast to `DECIMAL(20,0)` for exact digits); `BOOLEAN` → bool; char types, `LVARCHAR`, `TEXT`,
`CLOB`, `JSON` → utf8; `BYTE`, `BLOB`, `BSON` → binary; `DATE` → date32; `DATETIME YEAR TO DAY` → date32,
`YEAR TO MINUTE…FRACTION` → timestamp[us], `HOUR TO SECOND` → time32[s], `HOUR TO FRACTION` → time64[us];
`INTERVAL DAY…` → duration[us], `INTERVAL YEAR…` → utf8. Values **computed by the query** keep a plainer
type (`BOOLEAN` → int16, `INTERVAL` → utf8, `HOUR TO FRACTION` → timestamp). Field metadata
`ARPEINFORMIX:type` = Informix type (`MONEY(12,2)`, `DATETIME HOUR TO FRACTION(5)`).

- **Not sent over DRDA** (SQLCODE -999): `DISTINCT` types (cast to the source type, `col::INTEGER`),
  `SET` / `LIST` / `MULTISET` / `ROW` and opaque types (`col::LVARCHAR`), spatial types
  (`ST_AsText(col)::LVARCHAR`). `SELECT *` on such a table fails.
- **`JSON` / `BSON` documents that may pass 32 KB**: read them as `col::JSON::LVARCHAR::CLOB`. Read
  directly, a document above 32,739 bytes can **stop the Informix server**, and one above 65,535 bytes can
  come back cut without an error (server defects).
- **Faster dates on large reads**: `col::DATETIME YEAR TO DAY AS col` gives the same date32 about twice as
  fast; or select `col::INT AS col` and name it in the statement option `date_int_columns`.

Ingest `create` DDL: int8/uint8/int16 → SMALLINT; uint16/int32 → INTEGER; uint32/int64 → BIGINT; uint64 →
DECIMAL(20,0); float32/64 → SMALLFLOAT/FLOAT; decimal → DECIMAL(p,s) (p capped at 31); bool → BOOLEAN;
utf8 → `LVARCHAR(ingest.varchar_length)` (`VARCHAR` up to 255); large_utf8 → CLOB (needs an sbspace);
binary → BYTE; date → DATE; time32[s] → DATETIME HOUR TO SECOND; time64 → HOUR TO FRACTION(5); timestamp[us]
→ DATETIME YEAR TO FRACTION(5) (a zoned timestamp is stored as UTC); duration → INTERVAL DAY(9) TO ….

Limits to know:

- **A string longer than its column is stored cut, without an error** (Informix, database not in ANSI
  mode): size the columns, or raise `ingest.varchar_length`.
- The smallest int16 / int32 / int64 value is Informix's null marker and is refused. `''` into a number or
  date column is refused: bind a null.
- Emoji and other 4-byte characters are refused in `VARCHAR` (SQLCODE -202); a `CLOB` takes them.
- `DATETIME` keeps 5 fraction digits: the sixth is cut.

## Ingest

`cur.adbc_ingest(table, data, mode=…, db_schema_name=…, temporary=…)`: multi-row parameterised `INSERT`.
Modes `create` (default), `append`, `replace`, `create_append`. One transaction by default: for a large
load into a logged table set `adbc.arpeinformix.ingest.commit_interval_rows` (e.g. `50000`) with autocommit
on, or the logical log can fill (SQLCODE -458). After a failure the rows already committed stay: clear the
target before retrying.

## SQL and stored routines

- `SELECT FIRST n …` or `… LIMIT n`; there is no `FETCH FIRST`. Single quotes for strings: double quotes
  are always identifiers. Unquoted names fold to **lower case**. On 12.10 a `SELECT` needs a `FROM`
  (`FROM sysmaster:sysdual`).
- `EXECUTE PROCEDURE p(?)`, `CALL p(?)`, `EXECUTE FUNCTION f(?)` (its values come back as rows). `OUT`
  parameters: statement option `adbc.arpeinformix.call.out_params` (e.g. `"2"`), bind `None` at those
  positions; they come back as a one-row result.

## Example

```python
import os
import adbc_driver_manager.dbapi as dbapi

db_kwargs = {
    "adbc.arpeinformix.server": "ifx.example.com", "adbc.arpeinformix.port": "9090",
    "adbc.arpeinformix.database": "stores", "adbc.arpeinformix.username": "etl",
    "adbc.arpeinformix.password": os.environ["IFX_PASSWORD"],
    "adbc.arpeinformix.sslmode": "verify-full", "adbc.arpeinformix.sslrootcert": "/etc/ssl/ifx-ca.pem",
}
with dbapi.connect(driver="arpeinformix", db_kwargs=db_kwargs, autocommit=True) as conn:
    with conn.cursor() as cur:
        cur.execute("SELECT * FROM orders WHERE order_date >= ?", ["2026-01-01"])
        orders = cur.fetch_arrow_table()
    with conn.cursor() as cur:
        cur.adbc_statement.set_options(**{"adbc.arpeinformix.ingest.commit_interval_rows": "50000"})
        cur.adbc_ingest("orders_copy", orders, mode="create")
```

## Troubleshooting

| Error | Fix |
|---|---|
| `connection closed by peer (read 0 of 6)` at connect | `port` is the SQLI listener (9088): use the `drsoctcp` one |
| `login timed out after N s` with `sslmode` set | `port` is a listener without TLS |
| `the server answered with TLS: this port expects an encrypted connection` | Set `sslmode` |
| `certificate verify failed` | Set `sslrootcert`; for a name mismatch, `sslhostname` |
| `sslmode=verify-ca needs adbc.arpeinformix.sslrootcert` | Set the CA, or use `verify-full` |
| `database not found (RDBNFNRM)` | Wrong database name, **or** the server has reached its connection limit (25 on Developer Edition) |
| `the database has no transaction logging … -256` | Use a logged database |
| `the server is not IBM Informix (it identifies as product SQL…)` | It is a Db2 server: use ArpeDb2 |
| `security check failed (SECCHKCD 0x16)` | Wrong password or unknown user |
| `AES encrypted password logon needs …` | Leave `auth.encryption` unset |
| `SQLCODE -999` | Type not sent over DRDA: cast (Types, above) |
| `ISAM error -107` / `-113` / `-154` | Lock held by another session: `SET LOCK MODE TO WAIT n`, retry |
| `SQLCODE -458` (long transaction aborted) | `ingest.commit_interval_rows` |
| `SQLCODE -310` / `-206` / `-217` | Table exists (`append` / `replace`) / table not found (`owner.table`) / column not found |
| `has CCSID N, which this driver cannot decode` | The database's code set is not supported |
| `… timed out … (query_timeout)` / `an earlier operation was cancelled; reconnect` | The connection is closed: open a new one |

Errors carry the Informix SQLCODE as vendor code (`finderr <code>` on the server explains it); most have
the generic SQLSTATE `IX000`. For anything else: `ARPEINFORMIX_TRACE=hex` and
`ARPEINFORMIX_TRACE_FILE=<path>` (SQL text and data are written unless `ARPEINFORMIX_TRACE_SQL=false`).
