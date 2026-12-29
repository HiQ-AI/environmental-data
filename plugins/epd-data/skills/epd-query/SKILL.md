---
name: epd-query
description: "Query Published EPD Data environmental data: clarify requirements, find candidates, match needs, compare applicability and retrieve authorized details with epd-data. Use for data queries, source/model choices, result interpretation, access problems and first-use setup."
---

# EPD Data Querying

Use `epd-data` for published declarations. Keep source, version, model, unit, geography and access decision with each result. Use exact returned keys for lookup; a search match does not establish suitability or numerical access.

Use `search` to find declarations and `lookup` to retrieve details by key.

Use the CLI, not raw HTTP or website factors. Do not switch sources or accounts to bypass restrictions.
Never fill missing or restricted values with literature or proxies. Do not certify results, edit models, purchase access or notify users.
Deliver a readable candidate table, a match conclusion, the original result links and remaining unknowns.


- [Installation and login](references/preparation.md): check the pinned command and resolve authentication before a protected query.
- [Requirements](references/professional-query.md): identify hard constraints and missing evidence.
- [Command parameters](references/cli.md): choose publishers and construct arguments.
- [Results](references/results.md): distinguish missing, restricted and zero values.
- [Benchmarks](references/benchmark.md): compare traceable declaration samples.
- [Examples and recovery](references/examples.md): resume the original query after resolving a failure.
