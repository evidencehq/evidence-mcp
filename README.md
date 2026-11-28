# Evidence MCP server

<img src="assets/logo.png" alt="Evidence" width="96" align="right">

Your team's data catalog and SQL for work: the tables your organization connects or registers (BigQuery, Postgres, Athena, files), private to it, plus a shared catalog of official public and licensed data on companies, health, education, the economy, jobs, public spending, elections and population, deepest for Brazil, with the United States, other countries and world datasets. Join plans and cost-guarded SQL.

**Server URL:** `https://mcp.evidence.so/mcp` (Streamable HTTP). Sign in with Google (OAuth) or an
Evidence API key; searching and reading the catalog needs no paid plan.
Website: [evidence.so](https://evidence.so) · Docs: [evidence.so/docs](https://evidence.so/docs) ·
Privacy: [evidence.so/privacy](https://evidence.so/privacy) · Support: joao@evidence.so

This repository holds the listing files that directories and AI apps read. The
server itself is hosted at `https://mcp.evidence.so/mcp`; its code is not here.

## Connect

| Client | How |
|---|---|
| Claude (claude.ai, Desktop, Cowork) | Settings → Connectors → Add custom connector → `https://mcp.evidence.so/mcp` |
| Claude Code | `claude mcp add --transport http evidence https://mcp.evidence.so/mcp`, or install this repo as a plugin |
| ChatGPT | Settings → Apps → search "Evidence" once it is published; in developer mode, add `https://mcp.evidence.so/mcp` |
| Cursor | Install this repo as a plugin, or add `https://mcp.evidence.so/mcp` under MCP servers |
| Gemini CLI | `gemini extensions install https://github.com/evidencehq/evidence-mcp` |
| VS Code, Codex, others | Add `https://mcp.evidence.so/mcp` as a remote (HTTP) MCP server |

Full setup for each client: [evidence.so/setup.md](https://evidence.so/setup.md).

## What it does

- Search a catalog of Brazilian datasets, companies included
- Explain tables, columns, units and codes
- Plan joins between tables
- Estimate and run read-only SQL queries
- Download results as CSV or Parquet

Try: "What was the infant mortality rate in each Brazilian state capital in 2022?" · "Which datasets have dengue cases by municipality, and since when?" · "What is the median household income in each county of Ohio?"

## Files

| File | Read by |
|---|---|
| `server.json` | The [Official MCP Registry](https://registry.modelcontextprotocol.io) (`so.evidence/mcp`) and the directories that copy it |
| `plugin.json`, `mcp.json`, `assets/` | Agent plugin directories (ChatGPT package, Cursor) |
| `.cursor-plugin/plugin.json` | Cursor |
| `.claude-plugin/plugin.json`, `skills/evidence-data/` | Claude plugins: the skill says when Evidence is the right source |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extensions |
| `glama.json` | Glama |

Version 1.1.1. These files are generated from Evidence's main repository on each release; open an issue here for listing problems.

Licensed under the Apache License 2.0 (the files in this repository; the Evidence service has its own [terms](https://evidence.so/terms)).
