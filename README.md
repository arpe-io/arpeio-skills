# arpe.io agent skills

Agent skills for using [arpe.io](https://www.arpe.io)'s high-performance data tools with Claude Code,
Codex, Cursor, GitHub Copilot and other AI agents.

A skill is a folder with a `SKILL.md` file (plus optional reference files) that teaches an agent how to
use a product correctly: which parameters exist, which options fit together, and which mistakes to avoid.

## Skills

| Product | Skill | What it does | Status |
|---|---|---|---|
| [FastBCP](https://fastbcp-docs.arpe.io) | [`fastbcp`](plugins/fastbcp/skills/fastbcp/SKILL.md) | Builds, explains and troubleshoots FastBCP commands: parallel bulk export from SQL Server, PostgreSQL, Oracle, MySQL, IBM Db2, IBM Informix and more, or straight from SQL Server backups (`.bak` and `.trn`: full, differential and log backups, encrypted ones included, a table at a point in time) and Oracle RMAN backup sets (full and incremental) without restoring them, to CSV / Parquet / JSON / Excel, locally or to S3, Azure, GCS, OneLake, with passwords as secret references | Available |
| [FastTransfer](https://fasttransfer-docs.arpe.io) | [`fasttransfer`](plugins/fasttransfer/skills/fasttransfer/SKILL.md) | Builds, explains and troubleshoots FastTransfer commands: parallel bulk transfer between SQL Server, PostgreSQL, Oracle, MySQL, ClickHouse, SAP HANA, Teradata, Netezza, IBM Db2, IBM Informix, DuckDB, natively or through the bundled arpe.io ADBC drivers, SQL Server and Oracle RMAN backups read without restoring them (a table at a point in time, or only its changes), CSV / Parquet / JSON file imports, target table creation, and passwords as secret references (OpenBao / Vault included) | Available |
| [MigratorXpress](https://migratorxpress-docs.arpe.io) | [`migratorxpress`](plugins/migratorxpress/skills/migratorxpress/SKILL.md) | Builds, explains and troubleshoots MigratorXpress migrations: credentials file, task lists, resume, schema and table selection, Oracle / PostgreSQL / SQL Server / Netezza → SQL Server or PostgreSQL | Available |
| [LakeXpress](https://lakexpress-docs.arpe.io) | [`lakexpress`](plugins/lakexpress/skills/lakexpress/SKILL.md) | Builds, explains and troubleshoots LakeXpress pipelines: credentials file, sync configurations, incremental syncs, resume; Oracle / PostgreSQL / SQL Server / MySQL / MariaDB / SAP HANA / Teradata / Db2 / Netezza → Parquet on local disk, S3, GCS, Azure, OneLake → Snowflake, Databricks, Fabric, BigQuery, Redshift, MotherDuck, Glue, DuckLake | Available |
| [arpe.io ADBC drivers](https://adbc-drivers-docs.arpe.io) | [`arpeio-adbc-drivers`](plugins/arpeio-adbc-drivers/skills/arpeio-adbc-drivers/SKILL.md) | Installs, configures and troubleshoots the ArpeMSSQL, ArpePGSQL, ArpeOracle, ArpeNetezza, ArpeTeradata, ArpeDb2 and ArpeInformix ADBC drivers: installer, licence, URIs and connection strings, authentication, TLS, Arrow type mappings, bulk ingest, from Python, C, C#, Go, Java, R or Rust | Available |

## Install

### Claude Code

```
/plugin install fastbcp --marketplace arpe-io/arpeio-skills
/plugin install fasttransfer --marketplace arpe-io/arpeio-skills
/plugin install migratorxpress --marketplace arpe-io/arpeio-skills
/plugin install lakexpress --marketplace arpe-io/arpeio-skills
/plugin install arpeio-adbc-drivers --marketplace arpe-io/arpeio-skills
```

Or in two steps:

```
/plugin marketplace add arpe-io/arpeio-skills
/plugin install fastbcp@arpe-io
/plugin install fasttransfer@arpe-io
/plugin install migratorxpress@arpe-io
/plugin install lakexpress@arpe-io
/plugin install arpeio-adbc-drivers@arpe-io
```

Then just ask, e.g. *"Export dbo.Orders from SQL Server to Parquet on S3 with FastBCP, in parallel"* or
*"Copy the PostgreSQL table public.orders to SQL Server with FastTransfer"*.

### Updating

Plugins do not update on their own: auto-update is off by default for third-party marketplaces such
as `arpe-io`. To turn it on, open `/plugin`, go to **Marketplaces**, select `arpe-io` and enable
auto-update; Claude Code then checks for new versions at startup.

To update manually, refresh the marketplace, then update each installed plugin:

```
/plugin marketplace update arpe-io
/plugin update fastbcp@arpe-io
```

(From a shell: `claude plugin marketplace update arpe-io` and `claude plugin update fastbcp@arpe-io`.)

### Other agents (Codex, Cursor, Copilot, Gemini CLI…)

Copy the skill folder into the directory your agent reads skills from:

```bash
git clone https://github.com/arpe-io/arpeio-skills.git
cp -r arpeio-skills/plugins/fastbcp/skills/fastbcp <your-agent-skills-dir>/
cp -r arpeio-skills/plugins/fasttransfer/skills/fasttransfer <your-agent-skills-dir>/
cp -r arpeio-skills/plugins/migratorxpress/skills/migratorxpress <your-agent-skills-dir>/
cp -r arpeio-skills/plugins/lakexpress/skills/lakexpress <your-agent-skills-dir>/
cp -r arpeio-skills/plugins/arpeio-adbc-drivers/skills/arpeio-adbc-drivers <your-agent-skills-dir>/
```

For agents without skill support, paste the content of `SKILL.md` as custom instructions. The files in
`references/` can be attached or pasted when needed.

## Data and privacy

The plugins in this repository contain only Markdown instructions. They ship no code: no scripts,
binaries, hooks or MCP servers. Nothing runs on your machine when you install or use them.

- **No data is sent anywhere by the plugins.** They have no telemetry and make no network calls.
- The agent reads the skill files locally and uses them to write commands, credentials files and
  code for you. You decide whether to run what it produces, against your own databases and storage.
- A skill may ask the agent to check the installed product version, or to open the public
  documentation sites (`*-docs.arpe.io`) when your version is newer than the one the skill covers.
  Any such fetch is made by your agent with its own tools and permissions, and sends no data about you.
- The `arpeio-adbc-drivers` skill gives the official installer command
  (`curl -fsSL https://raw.githubusercontent.com/arpe-io/adbc-drivers/main/install.sh | sh …`), which
  downloads the drivers from GitHub. It runs only if you or your agent run it, under your agent's
  usual permission prompts.
- The arpe.io products themselves (FastBCP, FastTransfer, MigratorXpress, LakeXpress, ADBC drivers)
  are separate software, installed and licensed separately.

arpe.io privacy policy: https://www.arpe.io/privacy

## Product versions

Each skill states the product version its facts were checked against. Before building a command, the
skill asks the agent to check the installed version (`--version`, or the ADBC installer's `--installed`)
and to confirm against the official docs when the installed product is newer.

| Skill | Product version |
|---|---|
| `fastbcp` | FastBCP 1.9.0 |
| `fasttransfer` | FastTransfer 1.3.0 |
| `migratorxpress` | MigratorXpress 0.8.0 |
| `lakexpress` | LakeXpress 0.7.1 |
| `arpeio-adbc-drivers` | ArpeMSSQL 0.8.0, ArpePGSQL 0.5.2, ArpeOracle 0.4.5, ArpeNetezza 0.3.9, ArpeTeradata 0.3.6, ArpeDb2 0.4.0, ArpeInformix 0.2.10 |

## Platform support

The skills are plain Markdown and work with any agent that reads skills. The commands they produce
target the platforms the products ship for:

- native binaries for Linux and Windows (bash and PowerShell commands; also `cmd.exe` for FastBCP and
  FastTransfer);
- FastBCP and FastTransfer also run in Docker, which is the way to use them on macOS;
- the ADBC drivers ship for Linux x64 and Windows x64 only.

## Repository layout

```
.claude-plugin/marketplace.json     # Claude Code marketplace listing every plugin
plugins/
  <product>/
    .claude-plugin/plugin.json      # one plugin per product
    skills/<skill>/
      SKILL.md                      # concise workflow + rules (always loaded)
      references/*.md               # detailed reference, loaded on demand
```

Each skill is self-contained, so it can be installed on its own.

## Local development

Load a plugin straight from a clone, for the current session only; edits to `SKILL.md` and
`references/` take effect in a new session:

```bash
git clone https://github.com/arpe-io/arpeio-skills.git
cd arpeio-skills
claude --plugin-dir ./plugins/fastbcp
```

Validate the manifests before opening a pull request:

```bash
claude plugin validate .
claude plugin validate plugins/fastbcp
```

## Reporting issues

Open an issue at https://github.com/arpe-io/arpeio-skills/issues. To make it reproducible, include:

- the skill and the product version (`./FastBCP --version`, `./LakeXpress --version`…, or the ADBC
  driver version);
- the prompt you gave the agent;
- the command or code it produced, with passwords and licence text removed;
- the error message or the wrong behaviour you saw.

For bugs in the products themselves (not in the skills), contact arpe.io support.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Issues and pull requests are welcome, especially reports of
commands an agent got wrong.

## License

[MIT](LICENSE). The skills describe arpe.io products. The products themselves are commercial
software and need a license from arpe.io (free trial available).
