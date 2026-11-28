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

1. `search` with the user's words, in English or Portuguese ("empresas abertas
   por estado", "median household income by county", "clínicas dermatologia").
2. `describe` the most promising table: what one row is, each column's
   meaning and code system, caveats (for example, filter one snapshot of a
   monthly registry before counting), the SQL name and dialect.
3. `lookup_values` turns names into codes and back (a municipality's or a
   county's code, an activity or occupation code).
4. `join_path` when the answer spans tables (a registry and municipal GDP;
   any table and population for rates).
5. `estimate`, then `query`. Queries are billed to the organization's budget;
   results come with signed CSV and Parquet links.
6. In the answer, name the table and its reference date.

If Evidence's tools aren't loaded yet in this session, look them up by name
(`search`, `describe`, `query`) in the Evidence connector.

Registries of people (health professionals, company partners) hold names. Use
them for what the user asked about, and don't compile profiles of private
individuals.
