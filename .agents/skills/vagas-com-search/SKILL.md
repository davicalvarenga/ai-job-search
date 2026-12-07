---
name: vagas-com-search
version: 1.0.0
description: >
  Search job listings on Vagas.com, one of Brazil's largest generalist job boards,
  strong in internship (estágio) and trainee openings. Trigger phrases: vagas.com,
  buscar vagas, procurar emprego, vaga de emprego, estágio, trainee, programa de
  trainee, desenvolvedor, job search Brazil, oportunidades de trabalho.
context: fork
enabled: false  # Vagas.com's terms forbid reproducing site content (s.12): opt in for personal use only
allowed-tools: Bash(bun run .agents/skills/vagas-com-search/cli/src/cli.ts *)
---

# Vagas.com Search Skill

Search live job listings from Vagas.com's public, server-rendered search results
pages — one of Brazil's largest generalist job boards. No authentication, no API
key, and **zero runtime dependencies** — it runs with just `bun`.

## ⚠️ Personal use only

Vagas.com's terms of use (`/candidatos/termos-de-uso`, last updated 2026-07-01) have no
clause on robots or automated access, but forbid reproducing the site's content without
authorization (§12) and using any software that interferes with its operations (§5).
Its `robots.txt` (checked 2026-11-18) restricts only `/vagas/pesquisas`, `/api/`, `/v1/`
and account paths, none of which this skill uses. An earlier version of that file
(mid-2026) also listed AI crawlers, `ClaudeBot`, `Claude-Web` and `anthropic-ai` among
them, under `Disallow: /`; that section is no longer there, so re-check `robots.txt`
before relying on this skill. **Use it only for your own job search: keep volume low,
do not republish listings, and do not use it commercially or for bulk collection.**
Run it on your own responsibility.

Vagas.com can also refuse automated requests outright: a community-portals reviewer got
HTTP 403 with a captcha ("Ops! Sua solicitação foi bloqueada.") on search, `robots.txt` and
the terms page (community-portals#46, 2026-12-05), and the portal was declined there for that
reason. When that happens the CLI exits 1 with the error; fall back to WebSearch rather than
working around the block.

## Commands

### Search job listings

```bash
bun run .agents/skills/vagas-com-search/cli/src/cli.ts search --query "<text>" [flags]
```

Query syntax: the query becomes a URL slug (accents, quotes and punctuation are stripped), so phrase quoting has no effect; no OR (`OR` is searched as a literal word), so send one plain term per call.

Key flags:
- `--query <text>` / `-q <text>` — **required.** Job title or keyword. Vagas.com's
  search URLs are keyword-slug based (`/vagas-de-<slug>`), so this drives the URL
  directly rather than being a filter on a broader listing.
- `--location <text>` / `-l <text>` — city name filter, e.g. `"Goiânia"`. Appended
  to the URL as `-em-<city-slug>`. Omit for nationwide/remote results — the keyword
  slug and location slug are combined into one exact search term, so an overly
  specific combination of both can return zero results even when each works alone
  (see Notes).
- `--jobage <days>` — posted within N days. Applied **client-side** (Vagas.com's
  search pages have no posting-age parameter) against each card's publication date,
  by calendar day; relative dates (`Hoje`, `Ontem`, `Há 2 dias`) are converted, and
  a card whose date cannot be read is left out while the filter is on.
- `--page <n>` — page number (1-indexed). Vagas.com paginates via a `pagina` query param.
- `--limit <n>` / `-n <n>` — cap total results emitted (client-side).
- `--format json|table|plain` — default `json`.

### Fetch full job detail

```bash
bun run .agents/skills/vagas-com-search/cli/src/cli.ts detail <id|url> [--format json|plain]
```

`id` is the numeric job ID from `search` results (e.g. `2814044`). You may also pass
a full `/vagas/v<id>/...` URL. Returns the full description, contract type, salary
range (when disclosed), and the canonical job URL.

## Usage examples

```bash
# Developer roles in Goiânia
bun run .agents/skills/vagas-com-search/cli/src/cli.ts search -q "desenvolvedor" -l "Goiânia" --format table

# Trainee programs in Goiânia
bun run .agents/skills/vagas-com-search/cli/src/cli.ts search -q "programador trainee" -l "Goiânia" --format table

# Any tech internship nationwide, posted in the last 14 days
bun run .agents/skills/vagas-com-search/cli/src/cli.ts search -q "estágio TI" --jobage 14 --format table

# Second page of results
bun run .agents/skills/vagas-com-search/cli/src/cli.ts search -q "desenvolvedor" --page 2 --format table

# Full details for a specific job
bun run .agents/skills/vagas-com-search/cli/src/cli.ts detail 2814044 --format plain
```

## Output formats

| Format | Best for |
|--------|----------|
| `json` | Default — programmatic use, passing IDs to `detail` |
| `table` | Quick human-readable scanning |
| `plain` | Reading a single job's full detail (`detail` command) |

All errors are written to **stderr** as `{ "error": "...", "code": "..." }` and the process exits with code `1`. Running the CLI with no command prints the help to **stdout** and also exits `1`.

## Notes

- Data source is Vagas.com's public, server-rendered search pages
  (`/vagas-de-<query-slug>[-em-<city-slug>]`) — plain HTML, no JS execution needed,
  parsed with regex chunked per `<li class="vaga">` card.
- `robots.txt` disallows `/vagas/pesquisas`, `/api/`, `/v1/`, and a handful of
  account/auth paths — none of those overlap with the search (`/vagas-de-...`) or
  detail (`/vagas/v<id>/...`) paths this integration uses. The CLI identifies itself
  as `vagas-com-cli/1.0` and makes one request per command; only a 429 or 5xx
  response is retried, up to six times with exponential backoff.
- A posting that is no longer listed redirects to a search page; `detail` reports it
  as `NOT_FOUND` instead of returning an empty record.
- Combining a specific `--query` with a specific `--location` can legitimately
  return zero results if no current posting matches that exact slug combination —
  this mirrors the site's own keyword-slug search behavior, not a parsing bug. Drop
  `--location` and run the query alone to sanity-check before assuming a broken
  parser (`--query` is required, so a location-only search is not possible).
- Job IDs are numeric (e.g. `2814044`) — pass them as-is to `detail`.
