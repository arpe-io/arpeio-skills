# FastTransfer – Secret references (1.2+)

A **secret reference** takes the place of a password: FastTransfer reads the secret when the run starts,
before it connects. The command line, the scripts, the scheduler and the logs only hold its name.

```powershell
.\FastTransfer.exe ... --targetuser "loader" --targetpassword '{secret:wincred:DWH_PROD_loader}'
```

Docs: https://fasttransfer-docs.arpe.io/latest/documentation/cli/secrets

## Syntax

`{secret:<store>:<path>}`, or `{secret:<path>}` for the default store (`wincred` on Windows, `file` on
Linux, changed by `FASTTRANSFER_SECRETS_STORE`).

| Reference | Reads |
|---|---|
| `{secret:wincred:DWH_PROD_loader}` | The generic credential `DWH_PROD_loader` of the Windows Credential Manager (Windows only) |
| `{secret:keepass:Databases/ERP reader}` | The entry `ERP reader` of the group `Databases` in a KeePass 2 database (`.kdbx`); groups from the root group, whose name is not written |
| `{secret:keepass:uuid:<UUID>}` | The KeePass entry with that UUID (two entries with the same path, or a `/` in a name) |
| `{secret:file:erp_reader}` | The file `erp_reader` in the secret directory: systemd credentials, Docker or Kubernetes secrets, plain files |
| `{secret:env:DWH_PWD}` | The environment variable `DWH_PWD` of the FastTransfer process |

## Where a reference is accepted

| Where | Example |
|---|---|
| The whole value of `--sourcepassword` / `--targetpassword` | `--sourcepassword '{secret:keepass:Databases/ERP reader}'` |
| The whole value of any key of `--sourceconnectstring` / `--targetconnectstring` | `"Server=sqldwh01;Database=DWH;User ID=loader;Password={secret:wincred:DWH_PROD_loader}"` |
| The password of the user in a `uri=` (ADBC) | `uri=postgresql://loader:{secret:file:pg_loader}@pghost:5432/dwh` |

- FastTransfer quotes or encodes the value it reads as each connection type needs it: a password holding
  `;`, `"`, `'`, `{`, `}`, `=` or spaces works as it is.
- **A password option or a connection string, not both**: when `--targetconnectstring` is given,
  `--targetpassword` is not used, so a reference there is refused (`--targetpassword is not used with
  --targetconnectstring: the secret would not be read. Put the reference in the connection string.`).
  Same rule for the source. Put the reference in the connection string.
- Not documented, so don't generate it: a reference as the whole `uri=` value, or as part of a value.

## Quoting

- **PowerShell: single quotes**, always: `'{secret:wincred:DWH_PROD_loader}'`. Unquoted, `{...}` is a
  script block and FastTransfer receives something else.
- bash: single quotes too. cmd.exe: double quotes work.

## The stores

| Store | Where the secret is | Platforms | Set up |
|---|---|---|---|
| `wincred` | Windows Credential Manager, generic credential | Windows | `cmdkey /generic:DWH_PROD_loader /user:loader /pass` (asks for the password), **logged on as the account that runs the jobs**: each Windows account reads its own credentials only. A scheduled task set to "Do not store password" cannot read them |
| `keepass` | A KeePass 2 / KeePassXC database (KDBX 3.1 and 4), read by FastTransfer itself (KeePass need not be installed); never written | Windows, Linux | File and key in the settings or the env vars below. Only the current version of an entry is read; a `{REF:...}` field reference is not followed |
| `file` | One file per secret, holding the password only (one final line break ignored) | Windows, Linux | Directory: `FASTTRANSFER_SECRETS_FILE_DIR`, else `$CREDENTIALS_DIRECTORY` (systemd), else `/run/secrets` (Docker, Kubernetes mount). FastTransfer warns when other users can read a secret file: `chmod 600` |
| `env` | An environment variable of the FastTransfer process | Windows, Linux | Set by the orchestrator for this process only. On Linux it must be exported |

## Settings

`Secrets` section of the settings file (`FastTransfer_Settings.json`, or `--settingsfile`), or environment
variables, which win. No secret value is ever written there.

```json
{
  "Secrets": {
    "DefaultStore": "keepass",
    "KeePass": { "File": "D:\\Vault\\fasttransfer.kdbx", "Key": "keyfile:D:\\Vault\\fasttransfer.keyx" },
    "File": { "Directory": "/etc/fasttransfer/secrets" }
  }
}
```

| Setting | Environment variable | Value |
|---|---|---|
| `Secrets:DefaultStore` | `FASTTRANSFER_SECRETS_STORE` | `env`, `wincred`, `keepass` or `file` |
| `Secrets:KeePass:File` | `FASTTRANSFER_SECRETS_KEEPASS_FILE` | The `.kdbx` file |
| `Secrets:KeePass:Key` | `FASTTRANSFER_SECRETS_KEEPASS_KEY` | `password`, `keyfile:<path>`, `useraccount` (Windows), or several joined by `+` (`password+keyfile:<path>`). Not set: `password` when a master password is given, otherwise `useraccount` on Windows |
| (never in a file) | `FASTTRANSFER_SECRETS_KEEPASS_PASSWORD` | The master password, or a reference to it in another store: `{secret:wincred:KeePassMaster}`, `{secret:file:keepass_master}` |
| `Secrets:File:Directory` | `FASTTRANSFER_SECRETS_FILE_DIR` | The directory of the secret files |

`useraccount`: only the Windows account that set this KeePass key opens the database, and the key is
lost when that account is deleted or its password reset by an administrator.

## Examples

Windows Credential Manager, SQL Server to PostgreSQL:

```powershell
cmdkey /generic:DWH_PROD_loader /user:loader /pass

.\FastTransfer.exe `
  --sourceconnectiontype "mssql" --sourceserver "sqlprod01" --sourcetrusted --sourcedatabase "ERP" `
  --sourceschema "dbo" --sourcetable "orders" `
  --targetconnectiontype "pgcopy" --targetserver "pghost:5432" --targetdatabase "dwh" `
  --targetuser "loader" --targetpassword '{secret:wincred:DWH_PROD_loader}' `
  --targetschema "stg" --targettable "orders" `
  --loadmode "Truncate"
```

Linux, systemd credentials (default store `file`, directory `$CREDENTIALS_DIRECTORY`):

```bash
# once, as root: encrypt the password for this host
# echo -n 'the DWH password' | systemd-creds encrypt --name=dwh_loader - /etc/fasttransfer/dwh_loader.cred
systemd-run --wait --pipe \
  -p LoadCredentialEncrypted=dwh_loader:/etc/fasttransfer/dwh_loader.cred \
  ./FastTransfer ... --targetuser "loader" --targetpassword '{secret:dwh_loader}' ...
```

Docker / Kubernetes: mount the secret under `/run/secrets` (Compose `secrets:`, a Kubernetes secret
volume with `defaultMode: 0400`, or `FASTTRANSFER_SECRETS_FILE_DIR` for another mount path) and pass
`'{secret:file:<name>}'`.

A password already in an environment variable: before 1.2 the shell expanded it into the arguments
(visible in the process list); from 1.2 pass the reference and let FastTransfer read it.

```powershell
# before: --targetpassword $env:DWH_PWD      → the process starts with the password in its arguments
.\FastTransfer.exe ... --targetpassword '{secret:env:DWH_PWD}'
```

```bash
export DWH_PWD    # set by the job
./FastTransfer ... --targetpassword '{secret:env:DWH_PWD}'
```

ADBC URI and the certificate password of an encrypted SQL Server backup:

```bash
--sourceconnectstring "uri=postgresql://erp_reader:{secret:file:erp_reader}@pgprod:5432/erp?sslmode=verify-full"
--sourceuser "/etc/fasttransfer/backup_cert.pvk" --sourcepassword '{secret:file:backup_cert}'
```

## Logs and errors

- The log names the secret, never its value: `Target password : secret wincred:DWH_PROD_loader`. A
  connection string is logged as written, with its references.
- A secret that cannot be read (missing credential, unknown entry, wrong KeePass key, unreadable file)
  **stops the run before any connection**, naming the reference.

## Limits

- Oracle native types (`oraodp`, `orabulk`, `oradirect`): a secret holding both `'` and `"` cannot be
  written in their connection string; FastTransfer stops and names the reference.
- `wincred` and the KeePass `useraccount` key: Windows only.
- Before 1.2 there is no secret reference: `{secret:...}` is sent to the database **as the password
  itself** and the login fails. On 1.1 and older, use trusted authentication, or a shell variable
  expanded on the command line (it then shows in the process list).
- A reference keeps passwords out of command lines, scripts, job definitions and logs; a program under
  the same account, or an administrator, can still read the same stores.
