# Skills-center

My personal AI skills library — one organized catalog of every skill I own and use with my AI agents, so I can find the right skill fast and know what is installed, what it does, where it came from, and whether it is safe to use.

The skill files themselves live in my local `custom-skills/` folder. This repo is the control center that tracks them: the searchable catalog, category indexes, security and duplicate reports, the Windows installer, and the batch-by-batch record of what was checked, installed, held, or rejected — and why.

## At a glance

| | Count |
|---|---|
| Installed skills I own | **6,121** |
| Catalog fields per skill | 20 |
| Categories | 18 |
| Candidate skills tracked (not owned yet) | 2,971 |
| Candidates grade-checked so far | 2,400 of 2,971 |
| Candidates still to check | 571 |

Candidates are checked in batches of 100. Each one gets a verified security grade and a license check against its source repo. Only Grade-A, text-only skills with permissive licenses (MIT / Apache-2.0) get installed, and only after my approval. Nothing is installed automatically, and no downloaded scripts or hooks are ever run.

## What is in the library

Owned skills by category, from the catalog:

| Category | Skills |
|---|---:|
| AI-Agents | 1,624 |
| Development | 953 |
| Other | 722 |
| Testing-QA | 652 |
| Business | 310 |
| DevOps | 288 |
| Marketing | 229 |
| Security | 229 |
| UI-UX | 211 |
| SEO | 178 |
| Analytics | 169 |
| Video-Generation | 168 |
| Documentation | 124 |
| Databases | 84 |
| Research | 66 |
| Image-Generation | 64 |
| Blockchain-Web3 | 28 |
| Education | 22 |
| **Total** | **6,121** |

Each category folder (for example `Development/` or `SEO/`) contains an index of the owned skills in that area. `MASTER-SKILLS-INDEX.md` has the same counts with links to every category index.

## How to use it

### Find a skill

- Search `SKILLS-CATALOG.csv` or `SKILLS-CATALOG.xlsx` — all 6,121 owned skills, 20 fields each (name, category, description, source, license, security grade, duplicate status, local folder, tags, and more). Filter by Category, Tags, or Security Grade.
- Or browse `MASTER-SKILLS-INDEX.md`, then open a category index to see what is in that area.

### See what is ready or needs review

- `READY-TO-INSTALL.md` — what is already installed and ready to use.
- `MANUAL-REVIEW.md` — skills flagged for a closer look before relying on them.
- `SECURITY-REPORT.md` — security grades, audit policy, and per-batch results.
- `Duplicate-Reports/DUPLICATE-REPORT.md` — duplicate and overlap checks. Nothing is deleted without approval.
- `Unverified/` and `Quarantined/` — indexes of skills whose grade or license could not be verified, kept separate until they are.

### Install skills on Windows

- Use `Installation-Scripts/Windows/Install-Skills.ps1`. It has a menu and search/filter, shows the exact command and asks for confirmation before running anything, skips skills that already exist, and refuses unsafe grades.
- Always run it with `-DryRun` first to preview what it would do. It has been static-reviewed but not yet tested on a real Windows machine, so the first run must be a dry run.

### Use skills with other agents

- `AGENT-COMPATIBILITY.md` explains where skills go for Claude Code, Codex, Cursor, and OpenCode (verified from official docs). OpenClaw paths are still marked UNVERIFIED there.
- `INSTALLATION-GUIDE.md` walks through installation step by step.

### Keep the library updated

- New candidates are grade-checked in batches of 100: results land in `GRADE-CHECK-*.csv` / `.md`, and the proposed installs for each batch — with reasons, core vs optional — in `PROPOSED-INSTALL-BATCH-*.md`.
- `tools/update_check.py` only reports available updates — it never replaces a trusted skill silently.
- `UPDATE-LOG.md` and `PROGRESS.md` record every batch: what was checked, installed, held, or rejected, and why.

## File map

| File / folder | What it is |
|---|---|
| `SKILLS-CATALOG.csv` / `SKILLS-CATALOG.xlsx` | Searchable catalog of all 6,121 owned skills |
| `MASTER-SKILLS-INDEX.md` | Counts by category and library status |
| Category folders (e.g. `AI-Agents/`, `Development/`, `SEO/`) | Index of owned skills in each category |
| `DISCOVERY-BATCH-1.csv` | 2,971 candidate skills not yet owned, with grades where checked |
| `Discovery/By-Category/` | The same candidates split by category |
| `GRADE-CHECK-*.csv` / `.md` | Security grade-check results, batch by batch (2,400 checked) |
| `PROPOSED-INSTALL-BATCH-*.md` | Proposed install lists with reasons, core vs optional |
| `READY-TO-INSTALL.md` | Installed and ready-to-use summary |
| `MANUAL-REVIEW.md` | Review queues |
| `SECURITY-REPORT.md` | Security audit policy and results |
| `Duplicate-Reports/` | Duplicate detection reports |
| `Unverified/` / `Quarantined/` | Unverified-grade and quarantined skill indexes |
| `AGENT-COMPATIBILITY.md` | Per-agent install paths and compatibility |
| `INSTALLATION-GUIDE.md` | Step-by-step installation guide |
| `Installation-Scripts/Windows/` | Windows PowerShell installer (run `-DryRun` first) |
| `tools/` | Catalog builder, discovery, and update-check automation |
| `UPDATE-LOG.md` / `PROGRESS.md` | Batch history and current progress |
| `DECISIONS.md` / `CLASSIFIER.md` | Design decisions and category classifier rules |

## Rules this library follows

- **Text-only installs:** skill instructions and references only — no scripts, hooks, or MCP servers copied or run.
- **Never overwrite:** anything already installed is skipped; existing skills are never replaced silently.
- **Approval first:** no skill is installed, and nothing is pushed, without my approval.
- **No keys or spending:** installing a skill never involves API keys, sign-ups, or payment. Skills that need them are held.
- **License-checked:** restrictive or unverified licenses (AGPL, GPL, noncommercial, custom, commercial) are held, not installed.
- **Defensive only:** offensive, scraping, and download-extraction skills are rejected, whatever their grade.
- **Unverified stays unverified:** grades, licenses, and counts are only recorded when actually checked — never invented to fill a gap.
- **License:** MIT (see `LICENSE`) covers this repo's own catalog, docs, and scripts. The third-party skills listed in the catalog keep their original licenses — check each skill's License field before reusing it.
- **One full commit per batch,** after verification.
