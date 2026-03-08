# CLAUDE.MD -- Clo-Author v2.0.3

<!-- HOW TO USE (for forks): Replace [BRACKETED PLACEHOLDERS] with your project info.
     Keep this file under ~150 lines — Claude loads it every session.
     Full documentation: https://hsantanna88.github.io/clo-author/ -->

**Project:** Clo-Author — Applied Econometrics Research Workflow Template
**Maintainer:** Hugo Sant'Anna | **Branch:** main | **Version:** 2.0.3

---

## What This Repository Is

This repo is **simultaneously** a working project AND a public template others fork.

Before changes, ask: "Is this **generic** (commit) or **specific** (keep local)?"
- Generic: workflow patterns, rules, agents, templates, docs → commit to repo
- Specific: machine paths, tool versions, personal preferences → `.claude/state/personal-memory.md` (gitignored)

Development: features on `dev` → PR to `main` (score ≥ 90). Always update `README.md` + `guide/` together.

---

## Core Principles

- **Plan first** — enter plan mode before non-trivial tasks; save plans to `quality_reports/plans/`
- **Verify after** — compile or run and confirm output at the end of every task
- **Single source of truth** — `Paper/main.tex` is authoritative; talks and supplements derive from it
- **Quality gates** — weighted aggregate score; nothing ships below 80/100; see `.claude/rules/quality.md`
- **Worker-critic pairs** — every creator has a paired critic; critics never edit files
- **Dogfood** — follow the plan-first, spec-then-plan, quality-gates workflow described here
- **[LEARN] tags** — when corrected, save `[LEARN:category] wrong → right` to `MEMORY.md`

---

## Folder Structure

```
clo-author/
├── CLAUDE.md                    # This file (template + working project config)
├── MEMORY.md                    # Generic learnings (committed; patterns only)
├── README.md                    # Public documentation
├── CHANGELOG.md                 # Version history
├── Bibliography_base.bib        # Centralized bibliography
├── .claude/                     # Claude Code infrastructure
│   ├── settings.json            # Hooks + permissions
│   ├── agents/                  # 16 active agents + archive/
│   ├── skills/                  # 10 slash commands + archive/
│   ├── rules/                   # 12 active governance rules + archive/
│   └── hooks/                   # 4 automation hooks + archive/
├── Paper/                       # Main LaTeX manuscript (source of truth)
│   ├── main.tex                 # Primary paper file
│   └── sections/                # Section-level .tex files
├── Talks/                       # Derivative Beamer presentations
├── Data/                        # raw/ (gitignored) + cleaned/
├── Figures/                     # Final figures (.pdf, .png)
├── Tables/                      # Final tables (.tex)
├── Supplementary/               # Online appendix
├── Replication/                 # Replication package for journal deposit
├── Preambles/                   # LaTeX headers / shared preamble
├── scripts/                     # Analysis code (R, Stata, Python, Julia)
├── quality_reports/             # plans/ + session_logs/ + merges/ + research_journal.md
├── explorations/                # Research sandbox (auto-gitignored contents)
├── templates/                   # 7 reusable templates
├── guide/                       # Quarto documentation source
└── docs/                        # Pre-compiled HTML (→ GitHub Pages)
```

---

## Agent Architecture (16 Active)

| Worker | Paired Critic | Output |
|--------|--------------|--------|
| librarian | librarian-critic | Annotated bibliography, BibTeX, frontier map |
| explorer | explorer-critic | Ranked data sources with feasibility grades |
| data-engineer | coder-critic | Cleaning scripts, cleaned datasets, codebook |
| strategist | strategist-critic | Identification strategy memo + robustness plan |
| coder | coder-critic | R/Stata/Python scripts, tables, figures |
| writer | writer-critic | LaTeX paper sections (with humanizer pass) |
| storyteller | storyteller-critic | Beamer presentations |

**Infrastructure:** `orchestrator` (phase transitions, dispatch, three-strikes escalation) + `verifier` (compilation, integrity, AEA compliance).

**Peer review:** `domain-referee` + `methods-referee` dispatched independently; calibrated to target journal via `.claude/rules/journal-profiles.md`.

---

## Commands

```bash
# Paper compilation (3-pass, XeLaTeX only)
cd Paper && TEXINPUTS=../Preambles:$TEXINPUTS xelatex -interaction=nonstopmode main.tex
BIBINPUTS=..:$BIBINPUTS bibtex main
TEXINPUTS=../Preambles:$TEXINPUTS xelatex -interaction=nonstopmode main.tex
TEXINPUTS=../Preambles:$TEXINPUTS xelatex -interaction=nonstopmode main.tex

# Talk compilation
cd Talks && TEXINPUTS=../Preambles:$TEXINPUTS xelatex -interaction=nonstopmode talk.tex

# Documentation site
cd guide && quarto render
```

---

## Quality Thresholds

| Score | Gate | Applies To |
|-------|------|------------|
| 80 | Commit | Weighted aggregate (blocking) |
| 90 | PR | Weighted aggregate (blocking) |
| 95 | Submission | Aggregate + all components ≥ 80 |
| -- | Advisory | Talks (reported, non-blocking) |

Weights: 10% literature · 10% data · 25% strategy · 15% code · 25% paper · 10% polish · 5% replication.

---

## Skills Quick Reference

| Command | What It Does |
|---------|-------------|
| `/new-project [topic]` | Full pipeline: idea → paper (orchestrated) |
| `/discover [mode] [topic]` | Discovery: `interview`, `lit`, `data`, `ideate` |
| `/strategize [question]` | Identification strategy or pre-analysis plan |
| `/analyze [dataset]` | End-to-end analysis; `--dual [lang1,lang2]` for cross-language |
| `/write [section]` | Draft paper sections + humanizer pass |
| `/review [file/--flag]` | Reviews: `--peer [journal]`, `--code`, `--replicate` |
| `/revise [report]` | R&R cycle: classify + route referee comments |
| `/talk [mode] [format]` | Create, audit, or compile Beamer presentations |
| `/submit [mode]` | Journal targeting → package → audit → final gate |
| `/tools [subcommand]` | Utilities: commit, compile, validate-bib, journal, context, learn |

---

## Key Conventions

**Figures:** No embedded titles (`labs(title = NULL)`). Serif fonts. Caption lives in paper, not R output.

**Tables:** No `\caption{}` in generated `.tex`. Use `threeparttable` + `booktabs`. Notes go in paper.

**Papers:** `12pt article`, 1-inch margins, `\doublespacing` body, authors separated by `\quad` (not `\and`).

**Bibliography:** `aer` style, single-spaced references, `../Bibliography_base.bib`.

**Logging:** Session logs → `quality_reports/session_logs/`. Consolidated history → `SESSION_REPORT.md` (append-only). Research record → `quality_reports/research_journal.md` (append-only).

**Templates:** Use `templates/` for: `session-log.md`, `requirements-spec.md`, `quality-report.md`, `constitutional-governance.md`, `skill-template.md`.

---

## Current Project State

| Component | Location | Status | Notes |
|-----------|----------|--------|-------|
| Infrastructure | `.claude/` | Active | 16 agents, 10 skills, 12 rules, 4 hooks |
| Documentation | `guide/` + `docs/` | Current | Quarto-rendered, deployed to GitHub Pages |
| Paper template | `Paper/main.tex` | Scaffold | Empty working paper with correct format |
| Scripts | `scripts/R/` | Scaffold | Example R analysis structure |
| Replication | `Replication/` | Scaffold | Template for journal deposit package |
