# Environmental Data

Search life cycle assessment (LCA) background datasets and published environmental product declarations (EPDs) with links back to the source.

[简体中文](README.zh-CN.md)

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![CI](https://github.com/HiQ-AI/environmental-data/actions/workflows/validate.yml/badge.svg)](https://github.com/HiQ-AI/environmental-data/actions/workflows/validate.yml)

## When to Use

- **Grounded carbon footprint, LCA, and CBAM / EPD work.** Give AI agents and analysts verifiable LCI, LCIA, and GWP100 factors tied to database version, system model, geography, and source URL — not hallucinated numbers.
- **Comparing candidates and tracing suppliers.** Inspect reference products, units, geographies, and upstream supply processes before picking a background factor.

**Environmental Data vs Tinker:** use Environmental Data for read-only background dataset and published EPD lookup; use [Tinker](https://github.com/HiQ-AI/tinker) when authoring, validating, and submitting your own drafts in HiQ Editor.

## Highlights

- Filter datasets by source, version, system model and location.
- Retrieve inventories (LCI), impact results (LCIA) and GWP100 where authorized.
- Trace suppliers and check the reference product, unit and geography before comparing results.

## Quick Start

Published EPDs are public. Background data requires a HiQ account. In Claude Code, add the marketplace and install the database plugin:

```text
/plugin marketplace add HiQ-AI/environmental-data
/plugin install environmental-data@environmental-data
```

For declarations, install `epd-data@environmental-data` instead. The agent installs the pinned CLI and guides you through browser login when required. See [installation for Claude Code and Codex](docs/INSTALLATION.md).

## Use with AI Agents

Try: “Find low-voltage electricity for the East China grid. Report GWP100 per kWh with the database version, system model and source link.” Follow the [aluminium example](docs/primary-aluminium-china.md) or explore the [source inventory](plugins/environmental-data/SOURCES.md).

<!-- catalog:start -->
| Plugin | Description |
| --- | --- |
| [Environmental Data](plugins/environmental-data/README.md) | Find and match Environmental Data data to user requirements, compare applicability and retrieve authorized details while preserving provenance and access limits. |
| [EPD声明查询](plugins/epd-data/README.md) | Find and match Published EPD Data data to user requirements, compare applicability and retrieve authorized details while preserving provenance and access limits. |
<!-- catalog:end -->

## HiQ Tool Suite

Standalone tools linked by the [Command Contract v1](https://github.com/HiQ-AI/cortex-cli/blob/main/command-contract-v1.md). Each tool can be installed and used independently.

| Tool | Role | Account |
| --- | --- | --- |
| [Fixer](https://github.com/HiQ-AI/fixer) | Shared task ledger and handoffs for people and AI agents | Self-hosted |
| [Merc](https://github.com/HiQ-AI/merc) | Local multi-worker CLI session pool and message board | Local only |
| [Comms](https://github.com/HiQ-AI/comms) | Resident IM watcher daemon and CLI for AI agents | Local only (`dws`) |
| [Handler](https://github.com/HiQ-AI/handler) | Read-only database query, temp grants and change approvals | Self-hosted |
| [Cortex CLI](https://github.com/HiQ-AI/cortex-cli) | Manifest-driven installer, upgrader and identity doctor | Local only |
| [Tinker](https://github.com/HiQ-AI/tinker) | LCA dataset editor CLI and stdio MCP client | HiQ Editor account |
| **[Environmental Data](https://github.com/HiQ-AI/environmental-data)** | Traceable LCA background data and published EPD search CLI | HiQ account (EPDs public) |

Full overview and architecture: [github.com/HiQ-AI](https://github.com/HiQ-AI)

## Security & License

Queries are read-only. Installing a plugin grants no credentials or data license. Commercial values require administrator enablement, a new login and a license for the database. `GRANT_REQUIRED` indicates restricted access, not a missing or zero value.

This repository contains [distribution metadata](docs/DISTRIBUTION.md) and instructions, not credentials, databases or CLI binaries. [MIT](LICENSE) covers repository-authored content. Software, data and services retain their own terms. See [third-party notices](THIRD_PARTY_NOTICES.md).
