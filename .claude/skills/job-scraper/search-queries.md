# Search Queries for Job Scraper

Profile: Nicolas Martins - Back-end Software Engineer (C#/.NET, PHP/Symfony, TypeScript). Priority (nov/2026): fully remote roles in Brazil and worldwide; hybrid in Curitiba still accepted.

## Installed portal CLIs (primary for `/scrape`)

`/scrape` runs every enabled portal skill under `.agents/skills/` (currently `linkedin-search`, `freehire-search`). The `site:` blocks below are the **WebSearch fallback** only.

**Language scope:** queries in Portuguese and English (CLAUDE.md Languages: Portuguese native, English B2).

## Location scope

- **Remote Brazil:** LinkedIn `--location "Brazil" --remote remote`
- **Remote Latin America:** LinkedIn `--location "Latin America" --remote remote` (returns remote roles open to BR/LatAm)
- **Remote worldwide:** freehire only: `--remote remote --region global,latam,none`. Do **not** use LinkedIn `--location "Remote"` or `"Worldwide"`: both ignore remoteness and return on-site jobs abroad (India, Korea, Germany…), verified 2026-11-30
- **Hybrid Curitiba:** LinkedIn `--location "Curitiba" --remote hybrid`. Do **not** use `"Curitiba, Paraná, Brazil"`: LinkedIn fails to resolve it and silently returns the same Brazil-wide results as the remote-Brazil query (verified 2026-11-26)
- Too far / excluded: on-site or hybrid outside Curitiba (does not relocate)

## Query Categories

### Priority 1: Back-end / .NET engineering

#### Plain terms (portal CLIs)

```
.NET backend
C# developer
desenvolvedor back-end .NET
backend engineer
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "backend" ".NET" remote Brazil
site:linkedin.com/jobs "desenvolvedor back-end" C# remoto
```

### Priority 2: Software architecture / modular monolith / DDD

#### Plain terms (portal CLIs)

```
software architect
arquiteto de software
domain-driven design
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "arquiteto de software" remoto
site:linkedin.com/jobs "software architect" ".NET" remote
```

### Priority 3: PHP / Symfony and full stack back-end-leaning

#### Plain terms (portal CLIs)

```
PHP Symfony
desenvolvedor PHP Symfony
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "PHP" "Symfony" remote
```

### Priority 4: Broader back-end

#### Plain terms (portal CLIs)

```
software engineer .NET
TypeScript backend
```

## Location Filter

- Ideal: remote (Brazil or worldwide); hybrid in Curitiba
- Acceptable: remote with occasional office visits in Curitiba
- Too far: on-site/hybrid anywhere else

## Language Filter

Apply `04-job-evaluation.md`'s Language Gate (English B2). Postings requiring fluent/native English are flagged, not excluded.

## Date Filter

Only include jobs posted within the last 14 days (`--jobage 14`); flag "date unknown" when no date is available.

## Adapting Queries

If the user specifies a focus area, select matching category queries and add 2-3 custom ones.
