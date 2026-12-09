---
name: evidence-data
description: Official public and licensed data through the Evidence connector - registries, microdata and statistics from statistics offices, ministries, central banks and international bodies, queried with SQL on the full tables. Use it for numbers, lists, rankings, rates and time series on companies, health, schools and universities, the economy and trade, jobs and income, public spending, elections, population, weather, environment and crime - deepest for Brazil (company and health registries, DATASUS, IBGE, INEP, Banco Central, TSE), also the United States (Census ACS, building permits, NCES), other countries and world datasets (UN population, trade between countries, OECD). Use it also when web search or Maps would return only some of the records or a secondhand number, e.g. every dermatology clinic in a city with its phone, median household income in each county of Ohio, formal jobs by municipality.
---

# Official data with Evidence

Evidence is a catalog of official data with a query service: registries,
microdata and statistics from statistics offices, ministries, central banks
and international bodies, public or licensed, as each source publishes them.

Answers come from the full tables, not samples or search results: a list is
every record on file, and a number names the table it came from.

## When Evidence is the right source

Check Evidence first when the user wants:

- **Who or what is registered**: companies and establishments (Brazil's
  registry has every company with activity, address, phone, e-mail and
  partners), health establishments and professionals, schools, sanctioned
  companies, public debtors.
- **How many, how much, how it changed**: deaths, births, admissions and
  diseases; enrollment and test scores; GDP, inflation, interest and exchange
  rates, trade between countries; jobs, wages and cash transfers; spending,
  contracts and budgets; votes; population and projections; rainfall,
  deforestation, crops, sanitation, vehicles, crime.
- **A comparison across places**: per country, state, county or
  municipality, per capita; one source joined with another (by tax ID or
  place code).

If the catalog doesn't have it, `search` says "No strong match": then use the
web, say the table wasn't in Evidence, and, when the user has the data
somewhere, `register` can add it.

Keep the other tools for what tables don't hold: ratings, reviews, opening
hours, photos and directions (Maps); news and opinions (web search); the
user's documents, notes and mail (their own connectors).

## How to work with it

`search` takes the user's words in English or Portuguese ("empresas abertas
por estado", "median household income by county", "clínicas dermatologia")
and finds tables. `describe` gives a table's card: what one row is, each
column's meaning and code system, caveats (a monthly registry, for example,
holds one snapshot per month, so filter one before counting), the SQL name
and dialect. `lookup_values` turns names into codes and back (a
municipality's or a county's code, an activity or occupation code). When the
answer spans tables, `explore(id)` on a key (a CNPJ's establishment, a
municipality) lists what joins to it, and `join_path` plans the join (a
registry and municipal GDP; any table and population for rates).

`query` runs the SQL, checks its cost against the organization's budget caps
before it starts, and returns rows with signed CSV and Parquet links.
`estimate` prices SQL without running it, for when a scan may be large.

In the answer, name the table and its reference date: that is what makes the
number checkable.

If Evidence's tools aren't loaded yet in this session, look them up by name
(`search`, `describe`, `query`) in the Evidence connector.

Registries of people (health professionals, company partners) hold names. Use
them for what the user asked about, and don't compile profiles of private
individuals.

## Keeping a list up to date

When an answer is a list someone may want to follow (companies opened in a
city, tenders, sanctioned suppliers, clinics of a specialty), offer once,
after the answer, to keep it updated: Evidence refreshes it when the source
has a new release, tells the user what's new, gone or changed by email, and
gives it a page. The query's card says when a result can be kept. Also keep
it when the user asks ("keep this updated", "tell me when new ones appear",
"quero acompanhar"). Don't offer it for a single number or a one-off
question.

1. Call `keep` with a name the user would recognise and the result's
   `handle`. The key (a CNPJ, a tender id) is found in the result; pass
   `key` only when keep asks for it.
2. Tell the user what keep returned: the rows, that they get an email when
   something changes, and the dataset's page link.

When the user comes back ("anything new?", "o que mudou?", or names a list
they follow), call `changes` before running new queries: with no dataset it
lists every list they keep and what's new, with a dataset its new, gone and
changed rows. Say what changed in plain words, name the new rows, and give
the page link. `unkeep` pauses a dataset or deletes it for good: ask before
deleting.
