# EPD声明查询

Find published environmental product declarations and inspect their declared units and boundaries.

## Install 0.9.7

```sh
curl -fsSL https://download.hiq.earth/cli/environmental-data/releases/v0.9.7/epd-data/install.sh | sh
```

[Windows installer](https://download.hiq.earth/cli/environmental-data/releases/v0.9.7/epd-data/install.ps1) · [Checksums and platform archives](skills/epd-query/references/installation.json)

## First query

Search is public. Run `epd-data login` before an authenticated lookup.

```sh
epd-data search 'concrete' --limit 3 --json
```

Use the exact returned key for lookup. See [command options](skills/epd-query/references/cli.md), [login and troubleshooting](skills/epd-query/references/preparation.md) and [EPD Data Querying](skills/epd-query/SKILL.md).
