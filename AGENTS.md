# AGENTS.md — AI Job Search

This file is a orientation guide for AI coding agents working on the repository. The project is **Claude Code-native**: the workflows live as markdown specs (commands and skills), and the supporting code is a mix of Python maintenance tools and Bun/TypeScript job-portal CLIs.

---

## Project overview

AI Job Search is a personal job-application framework. A user forks the repo, fills in their profile, then runs slash commands (`/setup`, `/scrape`, `/apply`, etc.) inside Claude Code to evaluate postings, tailor a CV and cover letter, prepare for interviews, and track outcomes.

Key design principles:

- **The markdown specs are the implementation.** There is no central orchestration script. Behavior is defined in `.claude/commands/*.md` and `.claude/skills/*/SKILL.md` plus their numbered sub-files. Do not add a wrapper script or second copy of a workflow.
- **This repo is a universal template.** Users fork it and personalize it. Upstream must stay market-agnostic, person-agnostic, and free of personal data. Tracked template files keep `[PLACEHOLDER]` tokens; CI enforces this upstream.
- **Personal data lives in forks, not PRs.** `CLAUDE.md`, `cv/main_example.tex`, `cover_letters/cover_example.tex`, skill files, `documents/`, `salary_data.json`, generated CVs/cover letters, and `job_search_tracker.csv` are all personal or generated output and are ignored by `.gitignore`.

---

## Technology stack

| Layer | Technology |
|-------|------------|
| Orchestration | Claude Code slash commands + skills (markdown specs) |
| Job-portal CLIs | Bun + TypeScript (`*.ts`, ES modules, `tsc --noEmit` for typecheck) |
| Maintenance tools | Python 3.10+ (stdlib mostly; `pyyaml` for `lint_skills.py`, `openpyxl` for `convert_salary_excel.py`) |
| Document generation | LaTeX: `lualatex` for CV (moderncv), `xelatex` for cover letter (`cover.cls` + custom fonts) |
| Optional PDF inspection | `pdftotext` / `pdfinfo` from poppler-utils |
| CI | GitHub Actions (`.github/workflows/ci.yml`) |

There is no root `package.json`, `pyproject.toml`, `setup.py`, or `requirements.txt`. Dependencies are installed ad-hoc when needed (`pip install pyyaml`, `pip install openpyxl`, `bun install` inside each CLI directory).

---

## Directory layout

```
ai-job-search/
├── .claude/
│   ├── agents/                      # Custom agent prompts (e.g., gemini-research-expert)
│   ├── commands/                    # Slash-command specs: apply.md, setup.md, scrape.md, etc.
│   ├── settings.json                # Pre-approved Claude Code permissions (reviewed/allowlisted)
│   └── skills/
│       ├── job-application-assistant/ # Core profile + application skill
│       │   ├── SKILL.md
│       │   ├── 01-candidate-profile.md
│       │   ├── 02-behavioral-profile.md
│       │   ├── 03-writing-style.md
│       │   ├── 04-job-evaluation.md
│       │   ├── 05-cv-templates.md
│       │   ├── 06-cover-letter-templates.md
│       │   └── 07-interview-prep.md
│       ├── job-scraper/             # /scrape orchestration spec + search-queries.md
│       └── upskill/                 # /upskill skill-gap analysis spec
├── .agents/skills/                  # Job-portal CLI tools (one directory per portal)
│   ├── freehire-search/
│   ├── jobbank-search/
│   ├── jobdanmark-search/
│   ├── jobindex-search/
│   ├── jobnet-search/
│   └── linkedin-search/
│       └── cli/                     # package.json, tsconfig.json, src/, tests/
├── cv/                              # Stock moderncv template + generated per-company CVs
├── cover_letters/                   # cover.cls, fonts, example + generated letters
├── documents/                       # Personal career source materials (ignored by git)
├── job_scraper/                     # State files (seen_jobs.json — ignored by git)
├── templates/                       # Custom LaTeX templates registered via /add-template
├── tools/                           # Python maintenance / CI tools
├── tests/                           # Python unittest suite for the tools
├── upskill/                         # Generated /upskill reports (ignored by git)
├── salary_lookup.py                 # Optional salary benchmark lookup
└── job_search_tracker.csv           # Application tracker (ignored by git)
```

---

## Build and test commands

### Full CI run (do this before committing framework changes)

```bash
# Python tools
pip install pyyaml
python tools/lint_skills.py
python tools/security_guards.py
python tools/check_framework_version.py
python -m unittest discover -s tests -t . -v

# LaTeX smoke compile (requires lualatex + xelatex + poppler-utils)
cd cv && lualatex -interaction=nonstopmode -halt-on-error main_example.tex && cd ..
cd cover_letters && xelatex -interaction=nonstopmode -halt-on-error cover_example.tex && cd ..
python tools/verify_pdf.py cv/main_example.pdf --pages 2 --min-chars 100
python tools/verify_pdf.py cover_letters/cover_example.pdf --pages 1 --min-chars 100

# Portal CLI checks (one per skill)
cd .agents/skills/linkedin-search/cli && bun install && bun run typecheck && bun test
cd .agents/skills/freehire-search/cli && bun install && bun run typecheck && bun test
# ... repeat for each portal
```

### Individual Python tests

```bash
python -m unittest tests.test_lint_skills -v
python -m unittest tests.test_salary_lookup -v
python -m unittest tests.test_security_guards -v
python -m unittest tests.test_verify_pdf -v
python -m unittest tests.test_convert_salary_excel -v
python -m unittest tests.test_readme_assets -v
```

### CLI tests (per portal)

```bash
cd .agents/skills/<portal>-search/cli
bun install
bun run typecheck
bun test
```

Tests in the CLI directories are network-free fixture/mock tests. CI never makes live portal requests.

---

## Code style guidelines

### Markdown specs (commands and skills)

- Start every `.claude/commands/*.md` with `# /<command-name>` on the first non-empty line.
- Every `SKILL.md` must begin with YAML frontmatter (`--- ... ---`) containing at least `name` and `description`.
- Framework files under `.claude/skills/job-application-assistant/` must include `framework_version: <semver>` in frontmatter. Any non-trivial content change requires bumping that version; `tools/check_framework_version.py` enforces it.
- Keep the specs deterministic: numbered steps, explicit file paths, token-efficiency rules.
- Do not duplicate workflow logic in scripts.

### Python tools

- Target Python 3.10+.
- Use `pathlib.Path`, not `os.path`.
- Keep scripts runnable from any directory (derive `ROOT` from `__file__`).
- Prefer stdlib; external deps are allowed only where documented (`pyyaml`, `openpyxl`).
- Exit codes: `0` for success, `1` for failures with a concise human-readable list.
- Do not leak tracebacks on expected validation failures.

### Bun/TypeScript CLIs

- ES modules (`"type": "module"`).
- Zero runtime dependencies by default; devDependencies are only for TypeScript types.
- Honor the portal-skill contract:
  - `search` and `detail` commands
  - `--format json|table|plain`
  - Errors as JSON on stderr with exit code `1`
  - Backoff on `429` / `5xx`
- No lifecycle scripts (`preinstall`, `install`, `postinstall`, `prepare`, `prepack`) and no `trustedDependencies` in `package.json` — enforced by `tools/security_guards.py`.

### LaTeX templates

- CV compiles with `lualatex`.
- Cover letter compiles with `xelatex` (requires `fontspec`).
- CV must be exactly 2 pages; cover letter exactly 1 page.
- Generated files (`cv/main_<company>.tex`, `cover_letters/cover_<company>_<role>.tex`) are ignored by git.

---

## Testing strategy

- **Python tools:** `unittest` in `tests/`. Tests use temp directories and subprocess invocation to avoid mutating the real repo.
- **CLI skills:** `bun test` in `.agents/skills/<portal>-search/cli/tests/`. Tests should be network-free and use fixtures/mocks.
- **LaTeX:** CI smoke-compiles the stock templates and verifies the PDF text layer with `tools/verify_pdf.py`.
- **Security:** `tools/security_guards.py` is itself tested in `tests/test_security_guards.py` and must pass on the real repo.
- **No live portal tests in CI.** LinkedIn and other portals are ToS-sensitive; live testing is a local, on-demand step.

---

## Security considerations

This repo ships pre-approved Claude Code permissions and CLI code that every fork user runs. Treat changes to the following surfaces as high-risk:

- `.claude/settings.json` — every `permissions.allow` entry must match the reviewed allowlist in `tools/security_guards.py`. Do not widen permissions silently.
- `.gitignore` — required personal-data ignore rules are enforced by `tools/security_guards.py`. Weakening them makes forks leak private data.
- `.agents/**/package.json` — lifecycle scripts and `trustedDependencies` are forbidden to prevent arbitrary code execution during `bun install`.
- CLI network behavior — keep volume low, backoff on rate limits, and respect each portal's ToS (especially LinkedIn, which is personal-use only).
- Personal data — never commit populated profile files, generated CVs/cover letters, salary data, or application archives upstream.

---

## CI / deployment

The GitHub Actions workflow (`.github/workflows/ci.yml`) runs on pushes to `master` and on pull requests:

1. **lint** — `tools/lint_skills.py` + `tools/check_framework_version.py` (upstream only).
2. **security-guards** — `tools/security_guards.py`.
3. **python-tests** — `python -m unittest discover -s tests -t . -v`.
4. **dependency-review** — upstream PRs only, requires the Dependency graph.
5. **latex-smoke** — compile `cv/main_example.tex` and `cover_letters/cover_example.tex`, verify PDF text layer.
6. **cli-checks** — matrix over all portal CLIs: `bun install`, `bun run typecheck`, `bun test`.
7. **placeholder-integrity** — upstream only: verifies tracked template files still contain placeholder tokens.

Forks do not run the upstream-only placeholder-integrity or framework-version checks, but all compile, lint, security, and test jobs run everywhere.

---

## Project-specific conventions

### Template vs. fork duality

- Upstream files must remain agnostic. Personal content belongs in your fork.
- When editing framework methodology files under `.claude/skills/job-application-assistant/`, bump `framework_version`.
- Use `tools/check_upstream_updates.py` in a fork to see if upstream framework files have newer versions.

### Portal-skill contract

New portals should be scaffolded with `/add-portal` (a command spec) so they match the existing structure. Reference implementation: `.agents/skills/linkedin-search/`.

### Salary data

- Optional. Create `salary_data.json` manually or via `tools/convert_salary_excel.py` (requires `openpyxl`).
- The file is git-ignored. If absent, `/apply` skips salary benchmarking gracefully.

### Generated artifacts

- `/apply` produces `cv/main_<company>.tex` and `cover_letters/cover_<company>_<role>.tex`.
- `/outcome` archives materials under `documents/applications/<company>_<role>/`.
- `/upskill` writes reports to `upskill/`.
- `/scrape` updates `job_scraper/seen_jobs.json` and `job_search_tracker.csv`.

All of the above are personal output and are ignored by git.

---

## What to do next

If you are modifying framework behavior, edit the relevant markdown spec and run the full CI command set above. If you are working on a Python tool, add or update tests in `tests/` and run the relevant `unittest` target. If you are adding a new portal, scaffold it with `/add-portal` and follow the existing CLI contract.
