---
name: gupy-search
version: 1.0.0
description: >
  Search job listings on Gupy's public "Portal de Vagas" — the largest recruitment
  ATS platform in Brazil, used by thousands of Brazilian companies (Unicred, Cyrela,
  InBetta, and many more) to publish openings. Trigger phrases: gupy, vagas gupy,
  buscar vagas, procurar emprego, job search Brazil, estágio, vaga de emprego,
  desenvolvedor júnior, trainee, oportunidades de trabalho.
context: fork
enabled: false  # Gupy's terms forbid aggregating or copying the platform (see below): opt in for personal use only
allowed-tools: Bash(bun run .agents/skills/gupy-search/cli/src/cli.ts *)
---

# Gupy Search Skill

Search live job listings from Gupy's public Portal de Vagas (portal.gupy.io) — a
Brazil-wide aggregator that indexes openings from every company using Gupy as their
recruitment ATS. No authentication, no API key, and **zero runtime dependencies** —
it runs with just `bun`.

## ⚠️ Personal use only

Gupy's candidate terms of use ("Termos de Uso do Gupy Recrutamento e Seleção", version of
01/07/2026, https://www.gupy.io/termos-de-uso-recrutamento-e-selecao-candidatos) list the
"Portal de vagas" among the services they cover, and forbid users to "agregar, copiar ou
duplicar partes do Gupy Recrutamento e Seleção, incluindo oportunidades de trabalho
expiradas" (section listing what "É proibido à Pessoa Candidata"; checked 2026-12-07).
The skill therefore ships `enabled: false`. **Enable it only for your own job search:
keep volume low, do not republish or store listings in bulk, and do not use it
commercially.** Run it on your own responsibility.

## Commands

### Search job listings

```bash
bun run .agents/skills/gupy-search/cli/src/cli.ts search [flags]
```

Query syntax: quotes have no effect (bare, double- and single-quoted queries return the same total), but word order does: `engenheiro de dados` totals 68 and `dados engenheiro` 41 (checked 2026-12-07); `OR` is not an operator and returns no results, so send one plain term per call, in natural word order.

Key flags:
- `--query <text>` / `-q <text>` — keyword search (title, skill, or role). Recommended.
- `--location <text>` / `-l <text>` — city name filter, e.g. `"Goiânia"`. Matches Gupy's
  `city` field exactly, **accents and capitalization included**: `Goiânia` totals 91 for
  `analista`, `Goiania` 1 and `goiânia` 0 (checked 2026-12-07), so write the city as Gupy
  spells it. Combine with `--remote` instead when the location constraint
  is really "or remote" — passing both a narrow city and a narrow query can over-filter
  to zero results (see Notes).
- `--remote <mode>` — `remote`, `hybrid`, or `onsite` (workplace-type filter).
- `--jobage <days>` — posted within N days. Applied **client-side** (Gupy's API has no
  posting-age parameter) against each job's `publishedDate`, and only to the page that
  was fetched. Results come newest first, so the filter never skips a newer posting, but
  when every job on the page is recent the next page can hold more recent ones: raise
  `--page` to look further. Jobs without a readable date are left
  out while the filter is on.
- `--page <n>` — page number (1-indexed, 10 results per page).
- `--limit <n>` / `-n <n>` — cap total results emitted (client-side).
- `--format json|table|plain` — default `json`.

### Fetch full job detail

```bash
bun run .agents/skills/gupy-search/cli/src/cli.ts detail <url> [--format json|plain]
```

`url` is the `url` field from a `search` result — the employer's own Gupy career page
(`https://<empresa>.gupy.io/job/<código>`). Gupy no longer serves job detail by numeric
id, so a bare id is rejected. Returns the full description, workplace type, application
deadline, and apply URL, read from the job data embedded in that page. Only
`https://*.gupy.io` URLs are fetched.

## Usage examples

```bash
# Developer/junior roles, remote
bun run .agents/skills/gupy-search/cli/src/cli.ts search -q "desenvolvedor júnior" --remote remote --format table

# Any tech internship, remote, posted in the last 14 days
bun run .agents/skills/gupy-search/cli/src/cli.ts search -q "estágio TI" --remote remote --jobage 14 --format table

# Roles physically based in Goiânia (any function)
bun run .agents/skills/gupy-search/cli/src/cli.ts search -l "Goiânia" --format table

# Automation / n8n roles nationwide
bun run .agents/skills/gupy-search/cli/src/cli.ts search -q "automação n8n" --format table

# Full details for a specific job (pass the url field from a search result)
bun run .agents/skills/gupy-search/cli/src/cli.ts detail "https://<empresa>.gupy.io/job/<código>" --format plain
```

## Output formats

| Format | Best for |
|--------|----------|
| `json` | Default — programmatic use, passing each result's `url` to `detail` |
| `table` | Quick human-readable scanning |
| `plain` | Reading a single job's full detail (`detail` command) |

All errors are written to **stderr** as `{ "error": "...", "code": "..." }` and the process exits with code `1`.

## Notes

- Data source is `portal.gupy.io/api/job-search/jobs` — the same JSON backend the
  Next.js portal app calls client-side. It is a real, paginated REST API (not scraped
  HTML), so results are clean and structured.
- `--location` filters on Gupy's `city` field with what appears to be an exact/near-exact
  match — it will not catch remote roles headquartered elsewhere. For "my city or
  remote" searches, run two separate searches: one with `-l "<your city>"`
  and one with `--remote remote`, rather than combining both flags in one call.
- Access rules (checked 2026-11-18, details in `url-reference.md`): `portal.gupy.io/robots.txt`
  disallows nothing, and the company career pages (`<company>.gupy.io/robots.txt`) disallow
  only `/companies` and `/candidates` — `detail` reads `/job/...`. Gupy's candidate terms
  forbid aggregating or copying the platform (see "Personal use only" above). The CLI identifies itself as `gupy-cli/1.0` and makes one request per
  command; only a 429 or 5xx response is retried, up to six times with exponential
  backoff, and `detail` follows a redirect only to another `https://<company>.gupy.io` page under
  `/job/` or `/jobs/`.
- Job IDs are numeric (e.g. `11602614`) and identify a job in results, but `detail` takes
  the result's `url`, not the id.
