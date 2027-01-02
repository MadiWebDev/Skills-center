# Grade-Check 2201–2300 — Report (2027-01-02, Batch 24)

Candidates 2201–2300 = ranks 3232–3345 from DISCOVERY-BATCH-1.csv (Already Owned = No, Rank order, excluding Batches 2–23 slugs). Each public skillsdirectory page fetched sequentially with polite delays; grades/scores/dates recorded exactly as shown — never invented. All 100 pages showed a grade, score and scan date (zero title-grade-only, zero UNVERIFIED, zero 429/500s).

## Counts

- Grades: **A 96, B 3, D 1** (sum 100). Scores shown: 100/100 ×85, 96/100 ×4, 92/100 ×7, 88/100 ×1, 85/100 ×1, 75/100 ×1, 42/100 ×1.
- Verdicts: **approve 10** (6 core + 4 optional, all Grade A 100/100), **manual-inspection 58**, **hold 28**, **do-not-install 4**, **unverified-hold 0** (sum 100).
- DISCOVERY-BATCH-1.csv updated for 100 verified rows (`Grade-verified 2027-01-02 (Batch 24)`); row count unchanged 4,065; backup `DISCOVERY-BATCH-1.pre-grade24.csv` kept local (gitignored).
- Candidates grade-checked now **2,300/2,971**; installed unchanged at **6,104** (catalog 6,104 rows = 6,104 folders on disk; collision check ran against all 6,104).

## Repository concentration (honest warning)

Largest sources: aicodedecode/awesome-muse-skills (21, templated generic *-pro variants, MIT), artokun/comfyui-mcp (19, ComfyUI MCP set, MIT), kostja94/marketing-skills (8, MIT), lawve-ai/awesome-legal-skills (5, CC BY-NC-ND 4.0 held), arnabbagxd/Brand-building-skills (5, MIT). The proposed 10 are the distinct, no-paid-key pieces; templated/account sets are held/manual-inspection, not padded into the install list. Three folder collisions found: keyword-research (3249, 3282, already installed Batch 17) and logo-design (3287, already installed Batch 14). Two pages showed no frontmatter name (3316, 3344), folder unverified, none proposed.

## License / policy flags

Licenses verified from repo LICENSE files for all 35 source repos: MIT ×21, Apache-2.0 ×7 (agentscope-ai/OpenJudge, ccplugins/awesome-claude-code-plugins, gosuda/The-Dalcom-Skills, mongodb-js/mongodb-mcp-server, nuphos/nuphos, openvetta/open-vetta, product-on-purpose/pm-skills), **AGPL-3.0** (OpenLAIR/dr-claw, 3237 held), **LGPL-3.0** (thedivergentai/Game-Design-Agentic-Skills, 3343 held), **CC BY-NC 4.0** (iamzifei/show-me-the-money, 3252–3253 held), **CC BY-NC-ND 4.0** (lawve-ai/awesome-legal-skills, 3305–3309 held), **CC BY-SA 4.0** (GarethManning/education-agent-skills, 3281 held), and **no LICENSE file** in freekmurze/dotfiles (3320) — recorded UNVERIFIED and held. Proposed 10 are MIT except direct-image-creation and blockchain-vulnerability-scanner (Apache-2.0).

Critical / do-not-install (4, regardless of letter grade):

- **Local Llm Free (3294)** — the batch's only D (42/100): critical shell-pipe + critical remote-script execution (`curl … | sh`) + medium curl/wget.
- **Git Sync (3321)** — B 75/100, critical SSH-private-key reference finding.
- **Triton Sageattention (3300)** — B 85/100, high destructive-filesystem finding + medium runtime-install finding.
- **Distribb (3260)** — A 96/100, high-DR backlink exchange network (link scheme) + medium runtime-install finding.

Other findings noted, none proposed: A 92/A 96 medium runtime npm/pip-install findings (3250, 3251, 3259, 3290, 3292, 3296, 3301, 3302, 3303, 3328) and B 88 comfyui-node-registry (3293, two medium runtime-install findings). Paid-key/account/repo-internal held: database CLI (3255), paid image APIs (3259), Hostinger APIs (3262, 3277), Google Cloud billing onboarding (3266), web3 wallet (3280), sidecar/comfyui-mcp internals (3283, 3298, 3316, 3318), OpenClaw collection (3313), Civitai downloading (3314), Higgsfield MCP (3335), repo-internal example (3344).

## Recommended installs (distinct, text-only install)

### Core (6) — Grade A 100/100

- Nzism (3232, MIT, NZISM government security compliance) → `nzism`
- Asc Aso Audit (3238, MIT, offline App Store ASO audit) → `asc-aso-audit`
- Affiliate Marketing (3243, MIT) → `affiliate-marketing`
- Email Deliverability (3286, MIT, SPF/DKIM/DMARC) → `email-deliverability`
- Vibe Security (3322, MIT, defensive audit of AI-generated code) → `vibe-security`
- Dispute Evidence (3323, MIT, chargeback evidence logging) → `dispute-evidence`

### Optional (4) — Grade A 100/100

- Personal Cfo (3324, MIT) → `personal-cfo`
- Direct Image Creation (3333, Apache-2.0) → `direct-image-creation`
- Blockchain Vulnerability Scanner (3336, Apache-2.0, defensive own-codebase scanning) → `blockchain-vulnerability-scanner`
- Yao Geo Page Blueprint (3340, MIT) → `yao-geo-page-blueprint`

All 10 proposed folders verified free against the 6,104 owned skill folders on disk (zero collisions). INSTALLED 10 of 10 text-only 2027-01-02 (Batch 24) after user approval; landing shape is main commit + discovery CSV commit + XLSX web upload (size-forced), not yet pushed.
