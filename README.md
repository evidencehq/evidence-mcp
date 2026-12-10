# Evidence MCP server

<img src="assets/logo.png" alt="Evidence" width="96" align="right">

Bring the world's data to your business: official records and statistics on companies, health, education, the economy, jobs, public spending, elections and population, from Brazil, the United States and world sources. Every answer comes from the full table and names its source. Cost-guarded SQL, CSV and Parquet downloads.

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
| Claude Code | `/plugin install evidence@claude-community` (after `/plugin marketplace add anthropics/claude-plugins-community`), or `claude mcp add --transport http evidence https://mcp.evidence.so/mcp` |
| ChatGPT | Settings → Apps → search "Evidence" once it is published; in developer mode, add `https://mcp.evidence.so/mcp` |
| Cursor | Install this repo as a plugin, or add `https://mcp.evidence.so/mcp` under MCP servers |
| Gemini CLI | `gemini extensions install https://github.com/evidencehq/evidence-mcp` |
| VS Code, Codex, others | Add `https://mcp.evidence.so/mcp` as a remote (HTTP) MCP server |

Full setup for each client: [evidence.so/setup.md](https://evidence.so/setup.md).

## What it does

- Search official data on companies, health, jobs, the economy and more
- Explain tables, columns, units and codes
- Plan joins between tables
- Estimate and run read-only SQL queries
- Download results as CSV or Parquet

Try: "List every dental clinic in Campinas with its phone and tax ID" · "How many formal jobs did each municipality in Santa Catarina add in 2024?" · "What is the median household income in each county of Ohio?"

## What the plugin runs and sends

The Claude plugin holds two things: the connection to the remote MCP server at
`https://mcp.evidence.so/mcp`, and one skill (`skills/evidence-data/SKILL.md`), plain text that tells
Claude when Evidence is the right source. It has no hooks, scripts, commands or
local programs, and installs no packages.

When Claude calls an Evidence tool, the tool's arguments go to `https://mcp.evidence.so/mcp` over
HTTPS: your search terms, table names, SQL you or Claude wrote, and values you
ask it to look up. Nothing else from your machine or conversation is sent.
Evidence runs read-only queries on the source's engine (Google BigQuery, AWS
Athena or its own databases) and returns tables, previews and download links.
Sign-in uses Google (OAuth) or an Evidence API key. Each tool call is logged
with its arguments to bill, enforce limits and improve the catalog, and kept
until you ask for deletion. Evidence doesn't sell personal data. The full list
of processors and retention is in the [privacy policy](https://evidence.so/privacy).

## People in the data: sources, legal basis and removal

Some tables name people in a business role and the contact channels their
company registered: partners and legal representatives of Brazilian companies,
and the phone numbers and e-mail addresses registered for companies and health
establishments.

- **Where it comes from:** only official registers that the Brazilian
  government publishes as open data: the Receita Federal's CNPJ register of
  companies, establishments and partners (with CPF numbers already masked by
  the Receita), the Ministry of Health's CNES register of health
  establishments, the CGU's sanctions registers (CEIS and CNEP) and ANTT's
  register of road carriers (RNTRC). Evidence republishes these records as
  published and does not add data about people from other sources.
- **Legal basis:** Brazil's data protection law (LGPD, Lei 13.709/2018),
  art. 7 §3 and §4 (personal data made publicly accessible by the government,
  used for purposes compatible with its publication: identifying companies,
  who runs them and how to reach them) and art. 7 IX (legitimate interest).
- **Removal:** a person listed in these tables can ask to be removed from
  Evidence's results, or to see, correct or delete their data, by e-mail to
  contato@evidence.so with their name and the company's CNPJ. Evidence answers
  within 15 days. Removal from Evidence doesn't change the government's own
  register, which the person can correct with the Receita Federal.

## Files

| File | Read by |
|---|---|
| `server.json` | The [Official MCP Registry](https://registry.modelcontextprotocol.io) (`so.evidence/mcp`) and the directories that copy it |
| `plugin.json`, `mcp.json`, `assets/` | Agent plugin directories (ChatGPT package, Cursor) |
| `.cursor-plugin/plugin.json` | Cursor |
| `.claude-plugin/plugin.json`, `skills/evidence-data/` | Claude plugins: the skill says when Evidence is the right source |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extensions |
| `glama.json` | Glama |

Version 1.5.1. These files are generated from Evidence's main repository on each release; open an issue here for listing problems.

Licensed under the Apache License 2.0 (the files in this repository; the Evidence service has its own [terms](https://evidence.so/terms)).
