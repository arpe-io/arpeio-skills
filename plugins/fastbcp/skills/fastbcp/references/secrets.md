# FastBCP – Secret references (1.8.1+)

A **secret reference** takes the place of a password: FastBCP reads the secret when the run starts, before it
connects. The command line, the scripts, the scheduler and the logs only hold its name.

```powershell
.\FastBCP.exe ... --user "reader" --password '{secret:wincred:DWH_PROD_reader}'
```

Docs: https://fastbcp-docs.arpe.io/latest/documentation/cli/secrets

## Syntax

`{secret:<store>:<path>}`, or `{secret:<path>}` for the default store (`wincred` on Windows, `file` on Linux,
changed by `FASTBCP_SECRETS_STORE`).

| Reference | Reads |
|---|---|
| `{secret:wincred:DWH_PROD_reader}` | The generic credential `DWH_PROD_reader` of the Windows Credential Manager (Windows only) |
| `{secret:keepass:Databases/ERP reader}` | The entry `ERP reader` of the group `Databases` in a KeePass 2 database (`.kdbx`); groups from the root group, whose name is not written |
| `{secret:keepass:uuid:<UUID>}` | The KeePass entry with that UUID (two entries with the same path, or a `/` in a name) |
| `{secret:file:erp_reader}` | The file `erp_reader` in the secret directory: systemd credentials, Docker or Kubernetes secrets, plain files |
| `{secret:env:DWH_PWD}` | The environment variable `DWH_PWD` of the FastBCP process |

## Where a reference is accepted

| Where | Example |
|---|---|
| The whole value of `--password` (alias `--sourcepassword`), the certificate password of `backup_mssql` included | `--password '{secret:keepass:Databases/ERP reader}'` |
| The whole value of any key of `--sourceconnectstring` | `"Server=dwhserver;Database=DWH;User ID=reader;Password={secret:wincred:DWH_PROD_reader}"` |
| The password of the user in a `uri=` (ADBC) | `uri=postgresql://reader:{secret:file:pg_reader}@pghost:5432/dwh` |
| `password` in a YAML `--config` | `password: '{secret:env:DWH_PWD}'` |

- FastBCP quotes or encodes the value it reads as each connection type needs it: a password holding `;`, `"`, `'`, `{`,
  `}`, `=` or spaces works as it is (exceptions in "Limits").
- **`--password` or a connection string, not both**: with `--sourceconnectstring`, a reference in `--password` is refused
  (`--password is not used with --sourceconnectstring: the secret would not be read. Put the reference in the
  connection string.`).
- **Not accepted**: cloud credentials (see outputs.md) and `--license`. Nor is a reference as only a part of a value.

## Quoting

- **PowerShell: single quotes**, always: `'{secret:wincred:DWH_PROD_reader}'`. Unquoted, `{...}` is a script block and
  FastBCP receives something else.
- bash: single quotes too. cmd.exe: double quotes. YAML: quotes, as `{` starts a mapping.

## The stores

| Store | Where the secret is | Platforms | Set up |
|---|---|---|---|
| `wincred` | Windows Credential Manager, generic credential | Windows | `cmdkey /generic:DWH_PROD_reader /user:reader /pass` (asks for the password), **logged on as the account that runs the jobs**: each Windows account reads its own credentials only. A scheduled task set to "Do not store password" cannot read them |
| `keepass` | A KeePass 2 / KeePassXC database (KDBX 3.1 and 4), read by FastBCP itself (KeePass need not be installed); never written | Windows, Linux | File and key in the settings or the env vars below. Only the current version of an entry is read; a `{REF:...}` field reference is not followed |
| `file` | One file per secret, holding the password only (one final line break ignored) | Windows, Linux | Directory: `FASTBCP_SECRETS_FILE_DIR`, else `$CREDENTIALS_DIRECTORY` (systemd), else `/run/secrets` (Docker, Kubernetes mount). FastBCP warns when other users can read a secret file: `chmod 600` |
| `env` | An environment variable of the FastBCP process | Windows, Linux | Set by the orchestrator for this process only. On Linux it must be exported |

## Settings

`Secrets` section of the settings file (`FastBCP_Settings.json`, or `--settingsfile`), or environment variables, which
win. No secret value is ever written there.

```json
{
  "Secrets": {
    "DefaultStore": "keepass",
    "KeePass": { "File": "D:\\Vault\\fastbcp.kdbx", "Key": "keyfile:D:\\Vault\\fastbcp.keyx" },
    "File": { "Directory": "/etc/fastbcp/secrets" }
  }
}
```

| Setting | Environment variable | Value |
|---|---|---|
| `Secrets:DefaultStore` | `FASTBCP_SECRETS_STORE` | `env`, `wincred`, `keepass` or `file` |
| `Secrets:KeePass:File` | `FASTBCP_SECRETS_KEEPASS_FILE` | The `.kdbx` file |
| `Secrets:KeePass:Key` | `FASTBCP_SECRETS_KEEPASS_KEY` | `password`, `keyfile:<path>`, `useraccount` (Windows), or several joined by `+` (`password+keyfile:<path>`). Not set: `password` when a master password is given, otherwise `useraccount` on Windows |
| (never in a file) | `FASTBCP_SECRETS_KEEPASS_PASSWORD` | The master password, or a reference to it in another store: `{secret:wincred:KeePassMaster}`, `{secret:file:keepass_master}` |
| `Secrets:File:Directory` | `FASTBCP_SECRETS_FILE_DIR` | The directory of the secret files |

## Examples

Windows Credential Manager, SQL Server to Parquet:

```powershell
cmdkey /generic:DWH_PROD_reader /user:reader /pass

.\FastBCP.exe `
  --connectiontype "mssql" --server "dwhserver" --database "DWH" `
  --user "reader" --password '{secret:wincred:DWH_PROD_reader}' `
  --sourceschema "dbo" --sourcetable "orders" `
  --directory "D:\export\orders" --fileoutput "orders.parquet"
```

Linux, systemd credentials (default store `file`, directory `$CREDENTIALS_DIRECTORY`; systemd 250+):

```bash
# once, as root: encrypt the password for this host
# echo -n 'the DWH password' | systemd-creds encrypt --name=dwh_reader - /etc/fastbcp/dwh_reader.cred
systemd-run --wait --pipe \
  -p LoadCredentialEncrypted=dwh_reader:/etc/fastbcp/dwh_reader.cred \
  /opt/fastbcp/FastBCP ... --user "reader" --password '{secret:dwh_reader}' ...
```

Docker / Kubernetes: mount the secret under `/run/secrets` (Compose `secrets:`, a Kubernetes secret volume, or
`FASTBCP_SECRETS_FILE_DIR` for another mount path), readable by uid 10001, and pass `'{secret:file:<name>}'`.

A password already in an environment variable: `--password "$DWH_PWD"` puts it in the arguments of the process, visible
in the process list. Pass the reference and let FastBCP read it:

```bash
export DWH_PWD    # set by the job
./FastBCP ... --password '{secret:env:DWH_PWD}'
```

Certificate password of an encrypted SQL Server backup:

```bash
--sourceuser "/etc/fastbcp/backup_cert.pvk" --sourcepassword '{secret:file:backup_cert}'
```

## Logs and errors

- The log names the secret, never its value: `Password : secret wincred:DWH_PROD_reader`.
- A secret that cannot be read (missing credential, unknown entry, wrong KeePass key, unreadable file) **stops the run
  before any connection**, with exit code 1, naming the reference. The license is checked first (exit code 99).

## Limits

- `oraodp`: a secret holding both `'` and `"` cannot be written in the connection string; FastBCP stops and names the
  reference.
- Db2 through `odbc`: a password holding one of `; = ! @ { } ( ) , ? * [ ]` cannot be given by reference: use `adbc_db2`.
  The same holds for Informix through IBM's ODBC driver: use `adbc_informix` (1.9+).
- `adbc_*`: a password ending with a space fails in `Password=`: use a `uri=`.
- `wincred` and the KeePass `useraccount` key: Windows only.
- Before 1.8.1 there is no secret reference: `{secret:...}` is sent to the database **as the password itself** and the
  login fails. Use `--trusted`, or a shell variable expanded on the command line.
- A reference keeps passwords out of command lines, scripts, job definitions and logs; a program under the same account,
  or an administrator, can still read the same stores.
