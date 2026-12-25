# Catalog and data evidence

Discover live schemas and taxonomies rather than memorizing fixed lists.

## Screener search semantics

`criteria` is the exact screen: it accepts JSON expressions with `all`, `any`, `not`, `eq`, `in`, `gt`, `gte`, `lt`, `lte` and `text`. Industry criteria match partial names and common spelling variants. Typed searches can fall back to a stock’s name or profile when industry is missing and report how many rows relied on it. `query` reads a short phrase by fixed keyword rules and reports what it left out; `q` runs literal text search. Fee filters use decimal ratios (0.99% is `0.0099`). Launch date is `first_trading_date`, never filing or discovery date.

Exclusions require a known classification by default (`unknown_exclusions="include"` includes unresolved records; disclose when used). Check passage context so risk disclosures or comparators are not mistaken for actual fund holdings.

## Data queries

- `search_data` with no arguments lists available Data sources; filter by `source`, `section`, `kind`, `symbol`, `types` and date range.
- `read_data` returns latest values, changes, z-scores and ranges by default, and document passages when given `query`; `view="points"` returns up to 120 compact dated rows and `view="full_text"` pages through permitted documents.
- Preserve source attribution (including OECD, ECB, Census and issuing agencies) and note `as_of_unsupported` when a source lacks point-in-time vintage history.

## Optional history and Backfills

Price history is fetched separately via `get_asset(include=["history"])`. A Backfill is a standing account rule that splices a proxy's returns in before a symbol's first observed price; always keep observed and synthetic periods distinct.
