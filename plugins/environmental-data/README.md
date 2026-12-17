# Environmental Data

Search LCA background databases and compare candidates by location, technology and system model.

## Install 0.9.6

```sh
curl -fsSL https://download.hiq.earth/cli/environmental-data/releases/v0.9.6/environmental-data/install.sh | sh
```

[Windows installer](https://download.hiq.earth/cli/environmental-data/releases/v0.9.6/environmental-data/install.ps1) · [Checksums and platform archives](skills/environmental-data-query/references/installation.json)

## First query

Run `environmental-data login`, confirm the device and organization in your browser, then check `environmental-data whoami --json`.

```sh
environmental-data search 'electricity' --limit 3 --json
```

Use the exact returned key for lookup. See [command options](skills/environmental-data-query/references/cli.md), [login and troubleshooting](skills/environmental-data-query/references/preparation.md) and [Environmental Data Querying](skills/environmental-data-query/SKILL.md).
