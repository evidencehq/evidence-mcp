---
name: evidence-data
description: Data for work through the Evidence connector - the tables the user's organization connected or registered in Evidence (its own BigQuery, Postgres or Athena tables, files and spreadsheets) and a shared catalog of official public and licensed data, queried with SQL on the full tables. Use it for numbers, lists, rankings, rates and time series from the team's own tables, and for official data on companies, health, schools and universities, the economy and trade, jobs and income, public spending, elections, population, weather, environment and crime - deepest for Brazil (company and health registries, DATASUS, IBGE, INEP, TSE), also the United States, other countries and world datasets. Use it also when web search or Maps would return only some of the records or a secondhand number, e.g. revenue by region from the team's sales table, every dermatology clinic in a city with its phone, median household income in each county of Ohio.
---

# Data for work with Evidence

Evidence is a data catalog and query service for work. It holds two kinds of
tables, and the same tools reach both:

- **The organization's own tables**: what the team connected (its BigQuery,
  Postgres or Athena) or registered (a file, a spreadsheet, an API), read with
  the organization's own access and private to it.
- **A shared catalog of official data**: registries, microdata and
  statistics from statistics offices, ministries, central banks and
  international bodies, public or licensed.

Answers come from the full tables, not samples or search results: a list is
every record on file, and a number names the table it came from.

## When Evidence is the right source

Check Evidence first when the user wants:

- **Something from the team's data**: "our sales table", "the customers
  base", a spreadsheet they registered. `search` finds the organization's
  tables by name and content.
- **Who or what is registered**: companies and establishments (Brazil's
  registry has every company with activity, address, phone, e-mail and
  partners), health establishments and professionals, schools, sanctioned
  companies, public debtors.
- **How many, how much, how it changed**: deaths, births, admissions and
  diseases; enrollment and test scores; GDP, inflation, interest and exchange
  rates, trade between countries; jobs, wages and cash transfers; spending,
  contracts and budgets; votes; population and projections; rainfall,
  deforestation, crops, sanitation, vehicles, crime.
- **A comparison across places or a join with the team's data**: per country,
  state, county or municipality, per capita; the team's customers enriched
  with a public registry (by tax ID or place code).

If the catalog doesn't have it, `search` says "No strong match": then use the
web, say the table wasn't in Evidence, and, when the user has the data
somewhere, `register` can add it.

Keep the other tools for what tables don't hold: ratings, reviews, opening
hours, photos and directions (Maps); news and opinions (web search); the
user's documents, notes and mail (their own connectors).

## How to work with it

1. `search` with the user's words, in English or Portuguese ("vendas por
   região", "median household income by county", "clínicas dermatologia").
2. `describe` the most promising table: what one row is, each column's
   meaning and code system, caveats (for example, filter one snapshot of a
   monthly registry before counting), the SQL name and dialect.
3. `lookup_values` turns names into codes and back (a municipality's or a
   county's code, an activity or occupation code).
4. `join_path` when the answer spans tables (the team's table and a public
   registry; any table and population for rates).
5. `estimate`, then `query`. Queries are billed to the organization's budget;
   results come with signed CSV and Parquet links.
6. `register` adds a table the organization has elsewhere: a file URL, a
   database table or an API.
7. In the answer, name the table and its reference date.

If Evidence's tools aren't loaded yet in this session, look them up by name
(`search`, `describe`, `query`) in the Evidence connector.

Registries of people (health professionals, company partners) hold names. Use
them for what the user asked about, and don't compile profiles of private
individuals.
