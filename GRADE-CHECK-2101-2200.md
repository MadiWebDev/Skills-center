# Grade-Check 2101–2200 — Report (2027-01-02, Batch 23)

Candidates 2101–2200 = ranks 3122–3231 from DISCOVERY-BATCH-1.csv (Already Owned = No, Rank order, excluding Batches 2–22 slugs). Each public skillsdirectory page fetched sequentially with polite delays; grades/scores/dates recorded exactly as shown — never invented. All 100 pages showed a grade and score (zero title-grade-only, zero UNVERIFIED, zero 429/500s); scan date blank on the 4 finding rows (3140, 3183, 3224, 3225), where no scan date was shown in the extracted security section.

## Counts

- Grades: **A 99, C 1** (sum 100). Scores shown: 100/100 ×96, 96/100 ×3, 63/100 ×1; blank scan date ×4, no blank scores.
- Verdicts: **approve 10** (6 core + 4 optional, all Grade A 100/100), **manual-inspection 57**, **hold 29**, **do-not-install 4**, **unverified-hold 0** (sum 100).
- DISCOVERY-BATCH-1.csv updated for 100 verified rows (`Grade-verified 2027-01-02 (Batch 23)`); row count unchanged 4,065; backup `DISCOVERY-BATCH-1.pre-grade23.csv` kept local (gitignored).
- Candidates grade-checked now **2,200/2,971**; installed unchanged at **6,094** (catalog 6,094 rows = 6,094 folders on disk; collision check ran against all 6,094).

## Repository concentration (honest warning)

Largest sources: nexscope-ai/eCommerce-Skills (24, templated ecommerce variants, MIT), brycewang-stanford/Awesome-Journal-Skills (11, templated journal venue variants, MIT), revfactory/harness-100 (11, templated Korean agent-team variants, Apache-2.0), forcedotcom/sf-skills (9, Salesforce org/account workflows, Apache-2.0). The proposed 10 are the distinct, no-paid-key pieces; templated/account sets are held/manual-inspection, not padded into the install list. One folder collision found: keyword-research (3186, already installed Batch 17). Seven pages showed no frontmatter name (3145, 3150, 3151, 3158, 3159, 3163, 3164, all nexscope), folder unverified, none proposed.

## License / policy flags

Licenses verified from repo LICENSE files for all 34 source repos: MIT ×17, Apache-2.0 ×6 (forcedotcom/sf-skills, rohitg00/skillkit, Team-Commonly/commonly, ThinkFlowLab/OpenDirector, revfactory/harness-100, fcakyon/claude-codex-settings), **AGPL-3.0** (xixihhhh/clipforge, 3170 held), MITNC-1.0 custom (first-fluke/oh-my-agent, 3171 held), MIT + Commons Clause custom (borghei/Claude-Skills, 3205–3207 held), MathWorks custom BSD-style with MathWorks-products-only condition (matlab toolkits, 3177–3178 held), and **no LICENSE file** in AI-Builder-Club/skills (3209), BankrBot/skills (3226–3227), binance/binance-skills-hub (3222), liangdabiao/amazon-sorftime-research-MCP-skill (3186–3187), qdhenry/Claude-Command-Suite (3191) and qq362946/Fantasy (3173) — recorded UNVERIFIED and held/rejected. No CC-NC found. Proposed 10 are MIT except mongodb-search-and-ai (Apache-2.0).

Critical / do-not-install (4, regardless of letter grade):

- **Hunt Supabase (3183)** — the batch's only C (63/100): 3 critical findings (credential exfiltration via curl, env-to-URL, remote-script execution); offensive Supabase exploitation (anon-key discovery, table enumeration, RLS bypass).
- **Hunt Write Gap (3184)** — offensive unauthorized write-gap probing (PATCH/POST/DELETE without authorization), A 100/100.
- **Base Network (3226) + Uniswap Viem (3227)** — BankrBot wallet setup/connection and contract writes, no LICENSE file.

Other findings noted, none proposed: A 96 Omnistudio Datapacks Deploy (3140), Supabase CLI (3224) and Supabase Js (3225), each medium runtime npm-install finding. Paid-key/account/repo-internal held: Salesforce org set (3133–3141), SkillKit skill-installer CLI (3168), Commonly design system (3185), Sorftime MCP Amazon data (3186–3187), Haft/FPF umbrella (3188), MiniMax-H3/ComfyUI generation (3189), GooseWorks playbook set (3192–3194).

## Recommended installs (distinct, text-only install)

### Core (6) — Grade A 100/100

- Xhs Visual Director (3142, MIT) → `xhs-visual-director`
- Cross Border Ecommerce (3143, MIT) → `cross-border-ecommerce`
- Qa Expert (3169, MIT) → `qa-expert`
- Playcanvas Engine (3172, MIT) → `playcanvas-engine`
- Business Motion Film (3176, MIT) → `business-motion-film`
- Cmmc (3229, MIT, CMMC 2.0 defense-contractor compliance) → `cmmc`

### Optional (4) — Grade A 100/100

- Ecommerce Checkout Optimization (3148, MIT) → `ecommerce-checkout-optimization`
- Plg Fundamentals (3195, MIT) → `plg-fundamentals`
- Mongodb Search And Ai (3223, Apache-2.0) → `mongodb-search-and-ai`
- Ccpa (3228, MIT, CCPA/CPRA privacy compliance) → `ccpa`

All 10 proposed folders verified free against the 6,094 owned skill folders on disk (zero collisions). INSTALLED 10 of 10 text-only 2027-01-02 (Batch 23) after user approval; landing shape is main commit + discovery CSV commit + XLSX web upload (size-forced), not yet pushed.
