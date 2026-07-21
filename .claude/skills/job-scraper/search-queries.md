# Search Queries for Job Scraper

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. Shipped country-agnostic CLIs include `linkedin-search` and `freehire-search`; Danish demos and any skill you add with `/add-portal` are included the same way. You do **not** need a matching `site:` line below for those CLIs to run.

The `site:` query templates in this file are the **WebSearch fallback** — for portals without a CLI, company career pages, or when a CLI fails.

## Search Sites

Primary (Brazilian job boards - scaffold one with `/add-portal`):
- **Catho / InfoJobs / Vagas.com** - largest general job boards in Brazil
- **linkedin.com/jobs** - LinkedIn job listings (filter: Brasil / Curitiba); also covered by `linkedin-search` CLI
- **Educabras / Trabalha Brasil (educação)** - niche boards for education/teaching roles
- **Sites institucionais de museus, ONGs e institutos ambientais** - for educação ambiental roles (Google search, career pages)

Secondary (company career pages via Google):
- Direct Google searches with `site:` filters for known target companies (secretarias de educação, redes de ensino, museus, institutos ambientais)

## Query Categories

Queries are grouped by priority. Each query should be combined with your location terms (Curitiba, Paraná) where the site supports it.

### Priority 1: Docência em Biologia/Ciências

These match Leonardo's strongest and most desired career direction.

```
site:catho.com.br "professor de biologia" Curitiba
site:catho.com.br "professor de ciências" Curitiba
site:linkedin.com/jobs "professor de biologia" Curitiba
site:linkedin.com/jobs "professor de ciências" Paraná
```

### Priority 2: Educação Ambiental

These match Leonardo's domain expertise in educação ambiental / museus.

```
site:catho.com.br "educador ambiental" Curitiba OR Paraná
site:vagas.com.br "educação ambiental" Curitiba
site:linkedin.com/jobs "educador ambiental" Curitiba Brasil
site:linkedin.com/jobs "monitor ambiental" OR "educação ambiental" Curitiba
```

### Priority 3: Papéis Adjacentes

Adjacent roles Leonardo could pivot into.

```
site:catho.com.br "professor" "ensino fundamental" Curitiba
site:vagas.com.br "monitor de laboratório" OR "auxiliar de laboratório" Curitiba
```

### Priority 4: Rede mais ampla

Wider net across education and science communication.

```
site:catho.com.br "divulgação científica" Curitiba
site:linkedin.com/jobs "professor" ciências OR biologia Curitiba
site:vagas.com.br "coordenador pedagógico" Curitiba
```

## Location Filter

When evaluating results, verify the job location is within reasonable commute distance from home base in Curitiba. Define acceptable areas:
- Curitiba and surrounding areas
- São José dos Pinhais
- Colombo
- Pinhais (borderline - depends on transit)
- Cities outside the Curitiba metropolitan region (too far - relocation deal-breaker)

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [focus_area]" -> relevant category queries + custom focus-specific queries
