---
name: environmental-data-query
description: "Query Environmental Data environmental data: clarify requirements, find candidates, match needs, compare applicability and retrieve authorized details with environmental-data. Also answers database coverage questions (how many datasets for a region, sector or activity type, shares, version differences) from the publisher's official catalog files. Use for data queries, source/model choices, result interpretation, access problems and first-use setup."
---

# Environmental Data Querying

Use `environmental-data` for background datasets. Keep source, version, model, unit, geography and access decision with each result. Use exact returned keys for lookup; a search match does not establish suitability or numerical access.

Use `search` to find datasets, `lookup` for details, `lci` for inventories, `methods` for available indicators, `lcia` for impacts and `trace` for the first supply layer. Queries cost no credits during the promotion; check the balance with `environmental-data usage --json`.

Use the CLI, not raw HTTP or website factors. Do not switch sources or accounts to bypass restrictions.
Never fill missing or restricted values with literature or proxies. Do not certify results, edit models, purchase access or notify users.
Deliver a readable candidate table, a match conclusion, the original result links and remaining unknowns.

- [Installation and login](references/preparation.md): check the pinned command and resolve authentication before a protected query.
- [Requirements](references/professional-query.md): identify hard constraints and missing evidence.
- [Command parameters](references/cli.md): choose source versions and system models and construct arguments.
- [Results](references/results.md): distinguish missing, restricted and zero values.
- [Catalog statistics](references/catalog-statistics.md): use the published catalog for coverage counts, not search pagination.
- [Examples and recovery](references/examples.md): resume the original query after resolving a failure.
