# Grade-Check 2301–2400 — Report (2027-01-02, Batch 25)

Candidates 2301–2400 = ranks 3346–3453 from DISCOVERY-BATCH-1.csv (Already Owned = No, Rank order, excluding Batches 2–24 slugs). Each public skillsdirectory page fetched sequentially with polite delays; grades/scores/dates recorded exactly as shown — never invented. All 100 pages showed a grade, score and scan date (zero title-grade-only, zero UNVERIFIED, zero 429/500s).

## Counts

- Grades: **A 93, B 7** (sum 100). Scores shown: 100/100 ×85, 96/100 ×2, 92/100 ×6, 89/100 ×1, 88/100 ×4, 75/100 ×2.
- Verdicts: **approve 10** (6 core + 4 optional, all Grade A 100/100), **manual-inspection 49**, **hold 31**, **do-not-install 10**, **unverified-hold 0** (sum 100).
- DISCOVERY-BATCH-1.csv updated for 100 verified rows (`Grade-verified 2027-01-02 (Batch 25)`); row count unchanged 4,065; backup `DISCOVERY-BATCH-1.pre-grade25.csv` kept local (gitignored).
- Candidates grade-checked now **2,400/2,971**; installed unchanged at **6,114** (catalog 6,114 rows = 6,114 folders on disk; collision check ran against all 6,114).

## Repository concentration (honest warning)

Largest source: majiayu000/claude-skill-registry (69, aggregated registry variants, MIT), inference-sh/skills (6, no LICENSE file), pexoai/pexo-skills (5, MIT), paperclipai/companies (4, no LICENSE file), MicrosoftDocs/Agent-Skills (3, CC BY 4.0), dragonked2/alphacode (3, MIT). The proposed 10 are the distinct, no-paid-key pieces; templated/account/internal sets are held/manual-inspection, not padded into the install list. One folder collision found: logo-design (3374, already installed Batch 14).

## License / policy flags

Licenses verified from repo LICENSE files for all 15 source repos: MIT ×11, **CC BY 4.0** (MicrosoftDocs/Agent-Skills, 3366/3367/3372 held per CC-BY rule), and **no LICENSE file** in paperclipai/companies (3348–3352), inference-sh/skills (3353–3360) and H-mmer/pentest-agents (3370) — recorded UNVERIFIED and held/rejected. No AGPL/GPL/CC-NC/custom found. Proposed 10 are all MIT.

Critical / do-not-install (10, regardless of letter grade):

- **Amazon PPC Campaign (3347)** — B 75/100, critical remote-script download/execution.
- **Product Video (3365)** — B 88/100, critical shell-pipe.
- **Pentest Agents Hunt Xss (3370)** — B 88/100, offensive XSS hunting + critical password-protected-archive finding, no license.
- **Onchain Monitor (3371)** — B 75/100, critical env/credential exfiltration to external URL.
- **Hunt Nosql (3377)** — A 100/100 but offensive NoSQL injection/auth-bypass hunting.
- **Web3 (3379)** — A 96/100, CTF/offensive vulnerability verification + medium runtime-install.
- **Databases Brixtonpham Claude Config (3410)** — B 88/100, critical startup-script persistence.
- **DMA Attack (3421)** — A 100/100 but offensive PCIe DMA attack techniques.
- **Edge Function New (3430)** — B 88/100, critical credential exfiltration via HTTP.
- **Fullstack Debugger (3451)** — B 89/100, high destructive-filesystem + medium curl/wget.

Other findings noted, none proposed: A 92/A 96 medium runtime-install/curl-wget findings (3373, 3380, 3384, 3414, 3422, 3424, 3445). Paid/account/repo-internal held: paperclipai/inference-sh no-license sets, pexo generation APIs (3363–3364), project-internal skills (3386, 3393, 3407, 3408, 3413, 3415, 3423, 3429, 3434, 3450), crypto payments (3399), WooCommerce account automation (3427), x402 micropayments (3433), paid Exa API (3443), Fullstory account analytics (3452), logo-design collision (3374).

## Recommended installs (distinct, text-only install)

### Core (6) — Grade A 100/100

- Amazon Listing Optimization (3346, MIT, Amazon listing builder/optimizer, no API key) → `amazon-listing-optimization`
- Storybrand (3368, MIT, StoryBrand SB7 brand messaging) → `storybrand`
- Self Media Platform Copywriting (3382, MIT, platform-native copywriting) → `self-media-platform-copywriting`
- Clickhouse Cdc (3390, MIT, relational → ClickHouse CDC) → `clickhouse-cdc`
- Cloudflare Nextjs (3391, MIT, Next.js on Cloudflare Workers via OpenNext) → `cloudflare-nextjs`
- Cocos2d X (3392, MIT, Cocos2d-x v4 game engine guidance) → `cocos2d-x`

### Optional (4) — Grade A 100/100

- Seedance 2.0 Prompter (3361, MIT, Seedance 2.0 video prompt engineering) → `seedance-2`
- Content Strategist Nocodeify Aeo (3394, MIT, AEO content strategy) → `content-strategist-nocodeify-aeo`
- Email Anti Slop (3435, MIT, distinctive HTML email design) → `email-anti-slop`
- Game Analytics (3453, MIT, player-behavior/game analytics) → `game-analytics`

All 10 proposed folders verified free against the 6,114 owned skill folders on disk (zero collisions). INSTALLED 7 of 10 text-only 2027-01-02 (Batch 25) after user approval; 3 held on per-plugin license verification (clickhouse-cdc, content-strategist-nocodeify-aeo, email-anti-slop — upstream repos have no LICENSE file, registry metadata NOASSERTION/restricted). Landing shape: main commit + discovery CSV commit + XLSX web upload (size-forced), not yet pushed.
