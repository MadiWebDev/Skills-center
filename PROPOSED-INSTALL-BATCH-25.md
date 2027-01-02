# Proposed Install Batch 25 — 10 skills (2027-01-02)

Grade-check of candidates 2301–2400 (ranks 3346–3453): A 93, B 7. Proposed below: 10 distinct-capability skills, MIT, zero folder collisions, to be installed text-only (bundled scripts excluded). The list is **not padded** with the majiayu000 registry variants, no-license paperclipai/inference-sh sets, CC BY 4.0 MicrosoftDocs skills, paid-account, wallet, project-internal, or critical/offensive-finding skills.

## Core (6) — Grade A 100/100, distinct

| Rank | Skill | Folder | Repository | License |
|---|---|---|---|---|
| 3346 | Amazon Listing Optimization | `amazon-listing-optimization` | nexscope-ai/Amazon-Skills | MIT |
| 3368 | Storybrand | `storybrand` | getagentseal/founder-playbook | MIT |
| 3382 | Self Media Platform Copywriting | `self-media-platform-copywriting` | yanhua1010/self-media-content-workflow | MIT |
| 3390 | Clickhouse Cdc | `clickhouse-cdc` | majiayu000/claude-skill-registry | MIT |
| 3391 | Cloudflare Nextjs | `cloudflare-nextjs` | majiayu000/claude-skill-registry | MIT |
| 3392 | Cocos2d X | `cocos2d-x` | majiayu000/claude-skill-registry | MIT |

Notes: 3346 Amazon listing builder/optimizer, no API key. 3368 StoryBrand SB7 framework for website/brand copy. 3382 platform-native copywriting for X/Reddit/YouTube/TikTok/Reels and more. 3390 change data capture from PostgreSQL/MySQL/MongoDB to ClickHouse (Debezium/Airbyte/triggers). 3391 Next.js on Cloudflare Workers via OpenNext (SSR/ISR, size limits, runtime compatibility). 3392 Cocos2d-x v4 scene graph, actions, physics, shaders, deployment.

## Optional (4) — Grade A 100/100

| Rank | Skill | Folder | Repository | License |
|---|---|---|---|---|
| 3361 | Seedance 2.0 Prompter | `seedance-2` | pexoai/pexo-skills | MIT |
| 3394 | Content Strategist Nocodeify Aeo | `content-strategist-nocodeify-aeo` | majiayu000/claude-skill-registry | MIT |
| 3435 | Email Anti Slop | `email-anti-slop` | majiayu000/claude-skill-registry | MIT |
| 3453 | Game Analytics | `game-analytics` | majiayu000/claude-skill-registry | MIT |

Notes: 3361 Seedance 2.0 multimodal video prompt engineering (prompt only, no generation account). 3394 AEO content strategy: data studies, terms to own, zero-volume keywords. 3435 distinctive handcrafted HTML email design, anti-generic-AI aesthetics. 3453 player behavior, funnel/retention metrics and analytics platform integration for games.

## Proof / method

- Grades read from public skillsdirectory pages fetched sequentially 2027-01-02 with polite delays; all 100 showed grade + score + scan date exactly as recorded (85× 100/100, 2× 96, 6× 92, B 89/88×4/75×2). Zero 429/500s, zero UNVERIFIED, zero title-grade-only.
- Licenses verified from repo LICENSE files for all 15 source repos (MIT ×11, CC BY 4.0 held, 3 repos no LICENSE file held as UNVERIFIED; no AGPL/GPL/CC-NC/custom found).
- Folder collisions checked against all 6,114 owned skill folders on disk — zero collisions for the proposed 10 (batch collision: logo-design 3374 already owned, excluded). Catalog 6,114 rows = disk 6,114.
- Install method on approval: skill text/reference/license files only; exclude scripts/bin/hooks/MCP/executables; never execute; skip collisions; never overwrite; no keys.
- **Status: INSTALLED 7 of 10 text-only 2027-01-02 (Batch 25); 3 HELD at install on per-plugin license verification — clickhouse-cdc (upstream dandedotdev/dotfiles, no LICENSE), content-strategist-nocodeify-aeo (upstream NoCodeify/aeo, no LICENSE), email-anti-slop (upstream pawan1997/email-forge-web, no LICENSE); registry metadata marks all three NOASSERTION/restricted, registry root MIT does not cover mirrored skills. cocos2d-x installed under upstream Apache-2.0. Landing shape: main commit + discovery CSV commit + XLSX web upload (size-forced), not yet pushed.**
