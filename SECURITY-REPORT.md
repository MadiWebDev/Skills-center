# Security Report

Phase 1, 2026-12-30. No downloaded/third-party script was executed during this build. No secret values are printed anywhere in this library — flags and counts only.

## Grade policy

| Grade | Policy |
|---|---|
| A | Preferred for installation after normal source inspection |
| B | Eligible after manual inspection |
| C | Hold for deeper review |
| D | Do not install by default |
| F | Reject (installer refuses) |
| NOT RATED | No verified grade — audit independently; installer requires extra confirmation |

Current state: **5,879 Phase-1 skills are NOT RATED; 15 Batch-2 installs are Grade A (100/100).** The public registry API carries no security grade, and the graded v1 API needs an API key (no sign-up was made). Grades will only be recorded when actually read on a public skill page or verified from source — never invented. Registry `verified` flag: 0 of 4,065 Batch 1 candidates.

## Heuristic scan of owned skills (5,879) — triage, not a verdict

Method: file-extension scan + SKILL.md text patterns, documented in `CLASSIFIER.md`. Nothing executed. Flags are prose-sensitive: a skill that *mentions* an API or a password field flags the same as one that uses it.

| Flag | Skills | Reading |
|---|---|---|
| Network patterns (URLs/fetch/requests mentions) | 5,076 (86%) | Mostly documentation mentioning APIs — expected |
| Credential keywords (api_key/password/token/secret mentions) | 2,628 (45%) | Mostly "set your API key" instructions — check before giving any key |
| Shell-command patterns (bash/curl/powershell/sudo…) | 1,923 (33%) | Read commands before ever running them |
| Script files present in folder | 360 (6%) | Inspect before execution; never auto-run |
| Obfuscation markers (long base64/eval/exec patterns) | 127 (2%) | Highest-attention group |
| **Priority Review-High** | **319** | Obfuscation, or credential+network+script combo → `MANUAL-REVIEW.md` |

Review-High is a review queue, not a finding of malice. Quarantine rule: Review-High skills stay installed where they are (no bodies moved in Phase 1) but must not be relied on, and their scripts must not run, until manually reviewed. See `Quarantined/README.md`.

## Batch 2 grade-check summary (2026-12-30)

Top 100 new candidates grade-checked on public skillsdirectory pages: **A 67 · B 3 · C 1 · D 0 · F 0 · UNVERIFIED 29** (25 rate-limited, 4 no grade shown — no grades invented). Verdicts: approve 16, manual-inspection-first 29, hold 16, do-not-install-by-default 10, unverified-hold 29. Detail: `GRADE-CHECK-TOP100.md` / `.csv`.

Installed: **15 of 16 approved** (Kanban Codex Lane removed upstream, not installed), text-only, 7 script/config files excluded, nothing executed, no hooks/MCP/keys. Sources: NousResearch/hermes-official-plugins (MIT), JuliusBrussee/caveman (Apache-2.0), nexu-io/open-design (Apache-2.0). Owned total 5,879 → **5,894**.

## Batch 3 grade-check summary (2026-12-30)

Candidates 101-200 grade-checked sequentially on public skillsdirectory pages (zero rate-limit blocks): **A 85 · B 9 · C 0 · D 0 · F 0 · UNVERIFIED 6** (no grade shown — no grades invented). Verdicts: approve 9, manual-inspection-first 25, hold 45, do-not-install 15, unverified-hold 6. Detail: `GRADE-CHECK-101-200.md` / `.csv`.

Installed: **9 of 9 approved**, all nexu-io/open-design (Apache-2.0), text-only, open-design.json/scripts excluded, nothing executed, no hooks/MCP/keys. Held: OpenMontage/worldmonitor (AGPL-3.0), CC BY-NC-SA template; rejected: yt-dlp-route skills. Owned total 5,894 → **5,903**.

## Batch 4 grade-check + install (2026-12-30)

Candidates 201-300 (ranks 416-545), sequential fetch, zero 429s: A 87, B 5, C 1, D 1, F 0, UNVERIFIED 6. Verdicts: approve 10, manual-inspection 42, hold 36, do-not-install 6, unverified-hold 6.

Installed: **10 of 10 approved**, all Grade A 100/100, MIT (ruvnet/ruflo x6, rohitg00/ai-engineering-from-scratch x3, hindsightai/hindsight x1), single SKILL.md text-only + LICENSE, nothing executed, no hooks/MCP/keys, no security check triggered. Held/rejected: Strix pentesting (offensive, incl. C 71/100 pipe-to-shell + D), Remotion custom-license/internal, Mole GPL-3.0, LobeHub custom-license, system_prompts_leaks provenance. Owned total 5,903 -> **5,913**.

## Discovery candidates

Remaining candidates stay NOT RATED until grade-checked; 41 UNVERIFIED across Batches 2-4 need a slow re-fetch, manual-inspection queues are in `MANUAL-REVIEW.md` / grade-check CSVs.

## Standing rules

1. Read README/scripts/hooks before installing; ask before install scripts, hooks, MCP servers, API keys or spending.
2. Never execute downloaded scripts automatically; never expose keys/passwords/private files to a skill.
3. Skip already-installed; never overwrite existing skills silently.
4. Installer enforces: exact-command confirmation, Grade F refusal, Grade D type-the-name, NOT RATED/C extra warning, shell-chaining commands refused, uninstall only for manifest-managed installs, owned `custom-skills` never touched.
5. Updates never replace a trusted skill silently — `tools/update_check.py` only reports; re-audit on change.
6. Defensive/authorized security skills only.

## Batch 5 (2026-12-31)

Candidates 301-400 grade-checked: A91 B1 C1 F1 UNVERIFIED6. 10 Grade-A 100/100 installed text-only after explicit blocked-repo yes (thedaviddias/Front-End-Checklist MIT x9, openinterpreter/openinterpreter Apache-2.0 x1); agents/openai.yaml excluded, nothing executed. Grade F curl pipe-to-shell rejected; prompt-injection-pattern Grade C do-not-install.

## Batch 6 (2026-12-31)

Candidates 401-500 grade-checked: A90 B3 D1 UNVERIFIED6. 10 Grade-A installed text-only (DeepTutor Apache-2.0, marketingskills/emilkowalski/K-Dense MIT); scripts excluded (matchms, omero-integration, shap), eduhub.json excluded, nothing executed. Pathway BSL, Twenty AGPL, CC BY-NC-SA held; Grade D, screen-capture, lab-robot and scraping skills do-not-install.

## Batch 7 (2026-12-31)

Candidates 501-600 grade-checked: A84 UNVERIFIED16. 9 of 10 proposed Grade-A 100/100 installed text-only after explicit blocked-repo yes for github/awesome-copilot and wshobson/agents (plus sickn33/agentic-awesome-skills; all MIT); batch-files .txt templates only, no .bat/.cmd, no scripts/hooks/MCP/executables, nothing executed. culture-index removed upstream — not installed, no substitute. AGPL/GPL/PolyForm-NC/FSL/custom licenses held; scraping/automation do-not-install.

## Batch 8 (2026-12-31)

Candidates 601-700 grade-checked: A79 B4 C1 UNVERIFIED16. 10 proposed Grade-A (9 at 100/100, agent-owasp-compliance 96/100 defensive) installed text-only after explicit blocked-repo yes for github/awesome-copilot (plus anthropics/financial-services Apache-2.0, Yeachan-Heo/oh-my-claudecode MIT); no scripts/hooks/MCP/executables/package installs, nothing executed. Critical-finding Grade B/C credential-exfiltration skills (1526, 1574), browser automation, scraping and offensive/red-team skills do-not-install.

## Batch 9 (2026-12-31)

Candidates 701-800 grade-checked: A57 B9 C1 D2 F2 UNVERIFIED29. 10 proposed Grade-A 100/100 installed text-only after explicit blocked-repo yes for mukul975/Anthropic-Cybersecurity-Skills @80a9124 (Apache-2.0, defensive only; 10 scripts/*.py excluded), plus freestylefly/awesome-gpt-image-2 @1622bb6 and davila7/claude-code-templates @b104e86 (MIT; bin/install.mjs, package.json, agents/openai.yaml and PNG asset excluded); no hooks/MCP/executables/keys, nothing executed. Grade D/F critical-finding, offensive exploitation/testing and scraping skills do-not-install despite any A grades.

## Batch 10 (2026-12-31)

Candidates 801-900 grade-checked: A74 B7 C3 D2 F1 UNVERIFIED13. 10 proposed Grade-A (9 at 100/100, deslop title-only) installed text-only (davila7/claude-code-templates, abiosoft/colima @49dfe87, alirezarezvani/claude-skills @40b19f3, every-app/open-seo, gastownhall/beads; all MIT; 19 script/asset/agent files excluded incl. scripts/*.py, assets/*.mjs/js, crd_template.yaml, reconcile_skeleton.go, agents/openai.yaml); no hooks/MCP/executables/keys, nothing executed. Offensive red-team, Grade F/D/C critical-finding, browser-automation and license-held skills do-not-install.

## Batch 11 (2026-12-31)

Candidates 901-1000 grade-checked: A90 B8 D1 F1 UNVERIFIED0. 10 proposed Grade-A 100/100 installed text-only (xerj-org/xerj, google/skills, nexu-io/openmotion — Apache-2.0; JimLiu/baoyu-skills, phuryn/pm-skills, firecrawl/anydoc — MIT; 4 files excluded: scripts/lint_cleanup_policy.py, scripts/upgrade_policy.py, scripts/audit_cluster.sh, agents/openai.yaml; xerj plugin .mcp.json/plugin.json/commands not copied); no hooks/MCP/executables/keys, nothing executed. Offensive Decepticon set incl. Grade F prompt-injection, critical credential-exfiltration findings, browser automation/scraping, YouTube downloading and GPL/commercial/custom-license skills do-not-install.

## Batch 12 (2026-12-31)

Candidates 1001-1100 grade-checked: A95 B4 D1 UNVERIFIED0. 10 proposed Grade-A 100/100 installed text-only (danielmiessler/LifeOS @37547d5, muratcankoylan/Agent-Skills-for-Context-Engineering @0129d83, scalar/scalar @2f7ee08, doorlessai/stickman-video-director @758c938, XiaomiMiMo/MiMo-Code @ab82c93, Jakeschincariol/instagram-agent-skill @d03c56b, Jeffallan/claude-skills @2a77592 — MIT; genspark-ai/genoffice @3f26e99 — Apache-2.0; 161 text/license files installed, 2,828 files excluded incl. retrieval-diagnostics scripts/audit_retrieval.py, agents/openai.yaml x2, and stickman assets/scripts/tests/package/media binaries); no hooks/MCP/executables/keys, nothing executed. Critical-finding B/D, browser automation/login, yt-dlp/download, enrichment, trading and Elastic-2.0/PolyForm/CC BY-NC-SA license-held skills do-not-install/hold.

## Batch 13 (2026-12-31)

Candidates 1101-1200 grade-checked: A77 B4 C2 D3 F1 UNVERIFIED13. 10 proposed Grade-A installed text-only (Jeffallan/claude-skills, AkashSingh3031/The-Complete-FAANG-Preparation, MengTo/Skills, open-pencil/open-pencil, rehan-remade/universal-modder, openclaw/clawhub, 0x0funky/agent-sprite-forge, xberg-io/xberg — MIT; kubescape/kubescape — Apache-2.0; 68 text/license files installed, 78 files excluded incl. generate-2d-map scripts/*.py, assets JS/HTML, references/runtime/map-runtime.mjs, agents/openai.yaml x2, and neoclassical-ledger-ui demo media/fonts); no hooks/MCP/executables/keys, nothing executed. Offensive Claude-Red set, critical prompt-injection patterns, scraping, browser automation/stealth and Elastic-2.0/GPL-3.0/CC BY-NC/custom-license skills do-not-install/hold.

## Batch 14 (2026-12-31)

Candidates 1201-1300 grade-checked: A90 F1 UNVERIFIED9. 10 proposed Grade-A installed text-only (Jakeschincariol/youtube-agent-skill, kaankiziltug/logo-design-skill, BuilderIO/agent-native — MIT; ariga/atlas, Tencent/AI-Infra-Guard, eternityspring/shuohao-skills — Apache-2.0; 58 text/license files installed, 1,456 files excluded incl. yt chapters/title/retention .py scripts, logo-design scripts/*.py and assets/library SVG/JSON/HTML library, character-refs scripts/*.mjs and report.webp); no hooks/MCP/executables/keys, nothing executed. Grade F critical-finding, remote-CLI stub, yt-dlp, scraping and AGPL-3.0/GPL-2.0/CC BY-SA/custom/source-available license-held skills do-not-install/hold.

## Batch 15 (2026-12-31)

Candidates 1301-1400 grade-checked: A82 B5 F1 UNVERIFIED12. 10 proposed Grade-A installed text-only (rlaope/oh-my-hermes, dotnet/skills, 0x0funky/agent-sprite-forge, wuyoscar/GPT-Image2-Skill, OpenSenseNova/SenseNova-Skills, fengshao1227/ccg-workflow, Galaxy-Dawn/claude-scholar — MIT; feast-dev/feast — Apache-2.0; 80 text/license files installed, 33 files excluded incl. generate2dsprite scripts/*.py, agents/openai.yaml x2, verify-security scripts/security_scanner.js, publication-chart-skill scripts/ensure_publication_tooling.py); no hooks/MCP/executables/keys, nothing executed. Critical credential-exfiltration/remote-script findings, Grade F pipe-to-shell, offensive red-team, scraping and CC BY-NC/CC BY-SA/GPL-3.0/BSL/vendored license-held skills do-not-install/hold.

## Batch 16 (2026-12-31)

Candidates 1401-1500 grade-checked: A97 B3 (all 100 verified). 10 proposed Grade-A 100/100 installed text-only (tinyplex/tinybase, charlie947/social-media-skills, zebbern/claude-code-guide, focus-creative-games/luban, metalbear-co/mirrord — MIT; ZJU-REAL/Easel — Apache-2.0; 40 text/license files installed, 3 script/agents files excluded incl. build-with-tinybase agents/openai.yaml, test-suite-architect scripts/*.py); no hooks/MCP/executables/keys, nothing executed. Critical-finding mirrord B set, logged-in Playwright publishers, design scraping and AGPL-3.0/CC BY-SA/BSL/Elastic-2.0/Commons Clause license-held skills do-not-install/hold. Repo MIT LICENSE added (covers catalog/docs/scripts; third-party skills keep original licenses).

## Batch 17 (2026-12-31)

Candidates 1501-1600 grade-checked: A90 B8 C1 F1 (all 100 verified). 10 proposed Grade-A 100/100 installed text-only (dexhunter/seedance2-skill, nowork-studio/notfair-plugin, samber/cc-skills-golang, davepoon/buildwithclaude, sanyuan0704/sanyuan-skills — MIT; anywhere-labs/Agents-Anywhere, foryourhealth111-pixel/Vibe-Skills, NVIDIA/skills — Apache-2.0; 64 text/reference/license files installed, scripts/evals/benchmark/signature/assets excluded); no hooks/MCP/executables/keys, nothing executed. Grade F/C keychain findings, critical credential-exfiltration, pipe-to-shell, offensive/cracking/kernel-exploitation and AGPL-3.0 license-held skills do-not-install/hold. MIT LICENSE kept (covers catalog/docs/scripts; third-party skills keep original licenses).

## Batch 18 (2027-01-01)

Candidates 1601-1700 grade-checked: A93 B5 C1 D1 (all 100 verified). 10 proposed Grade-A 100/100 installed text-only (cloudflare/skills x5, aaron-he-zhu/aaron-marketing-skills — Apache-2.0; plugin87/ux-ui-agent-skills, jaredwray/keyv, AgriciDaniel/claude-blog, jeremylongshore/tons-of-skills-marketplace — MIT; 45 text/reference/license files installed, 0 excluded — upstream folders markdown-only); no hooks/MCP/executables/keys, nothing executed. Grade D/C pipe-to-shell, B critical remote-script/credential-exfiltration, game-hacking, scraping and AGPL/GPL/CC-NC/BSL/no-license held or do-not-install. Two locally authored skills added outside the program (auth_owner_access_hardening, posted_demand_client_hunt) reconciled into catalog with NOT RATED / license UNVERIFIED. MIT LICENSE kept (covers catalog/docs/scripts; third-party skills keep original licenses).

## Batch 19 (2027-01-01)

Candidates 1701-1800 grade-checked: A65 B11 UNVERIFIED24. 10 proposed Grade-A 100/100 installed text-only (jeremylongshore/tons-of-skills-marketplace — MIT, per-plugin manifests verified MIT for owasp-compliance-checker, excel-analyst-pro, penetration-tester, supabase-pack, tonone, gas-fee-optimizer; 48 text/reference/license files installed, 18 files excluded incl. scripts/*.py x9, scripts/README.md x4, config/settings.yaml, eval-spec.yaml, assets/example-inputs.json, .claude-plugin/plugin.json); no hooks/MCP/executables/keys, nothing executed. B critical credential-exfiltration/remote-script findings and offensive Performing Security Testing do-not-install; templated Figma/Supabase paid-key/account workflows held; 24 UNVERIFIED held, never invented. MIT LICENSE kept (covers catalog/docs/scripts; third-party skills keep original licenses).

## Batch 20 (2027-01-02)

Candidates 1801-1900 grade-checked: A85 B3 UNVERIFIED12. 10 proposed Grade-A skills installed text-only (6 core A 100/100 + 4 optional title-grade A; jeremylongshore/claude-code-plugins-plus-skills, cbrock84/headcount, neilotoole/sq, LingCore/WinShun, LeoYeAI/agent-master-skills, bex-co/beancount-io, appeeky/aso-skills — MIT repo LICENSEs verified; agent-bom-compliance page/frontmatter state Apache-2.0 while repo LICENSE is MIT, both recorded; beancount skills/LICENSE is MIT No Attribution under an MIT repo root; 45 text/reference/license files installed, 22 files excluded incl. anatomy-quiz-master scripts/main.py + requirements.txt + _meta.json and beancount eval files x19); no hooks/MCP/executables/keys, nothing executed, sq/WinShun/agent-bom CLIs not installed. Offensive pentesting, wallet private-key real-funds, B75 critical credential-exfiltration and scraping/Cloudflare-bypass do-not-install (14); MPL-2.0/FSL/no-LICENSE and paid-key/account/repo-internal held; 12 UNVERIFIED held, never invented. MIT LICENSE kept (covers catalog/docs/scripts; third-party skills keep original licenses).

## Batch 21 (2027-01-02)

Candidates 1901-2000 grade-checked: A82 B13 C2 D2 F1 UNVERIFIED0 (73 Grade A 100/100 with scan date, 27 title-grade-only blank score/date never invented). 10 proposed Grade-A 100/100 installed text-only (LeoYeAI/agent-master-skills, edenfunf/reelmimic, aipoch/medical-research-skills — MIT repo LICENSEs verified; Klotzkette/claude-fuer-deutsches-recht — Apache-2.0, upstream FACHINHALT.md installed as SKILL.md; phy-deserialization-audit/phy-ssrf-audit frontmatter state Apache-2.0 while repo LICENSE is MIT, both recorded; 39 text/reference/license files installed, 11 files excluded incl. _meta.json x3, personal-statement audit JSON + scripts/main.py, motion-graphics agents/*.md x3 + categories/maps/bake-basemap.mjs + grounding/locate.mjs + sample HTML); no hooks/MCP/executables/keys, nothing executed. Critical credential-exfiltration/prompt-injection/persistence/shell-pipe findings, scraping, browser/login automation and crypto wallet/trading/gambling do-not-install (17); FSL-1.1/rider/no-LICENSE and paid/account held (29); templated variants manual-inspection (44). MIT LICENSE kept (covers catalog/docs/scripts; third-party skills keep original licenses).

## Batch 22 (2027-01-02)

Candidates 2001-2100 grade-checked: A99 B1 UNVERIFIED0 (all 100 with grade + score + scan date). 10 proposed Grade-A 100/100 installed text-only (aipoch/medical-research-skills, nateherkai/hyperframes-student-kit, a5c-ai/babysitter, mohitagw15856/pm-claude-skills, microsoft/azure-skills, feichanggege/ecommerce-visual-copywriting-skill — MIT repo LICENSEs verified, babysitter license file is LICENSE.md; nateherkai LICENSE is MIT with a brand-assets note, no brand assets installed; motion-showreel description frontmatter quoted locally to fix invalid upstream YAML; 36 text/reference/license files installed, 35 files excluded incl. audit JSON x2 + scripts/main.py + validate_skill.py, motion-showreel scripts/*.mjs x7 + templates/hud.html, ecommerce plugin/agents/assets/scripts/tests/tools/test-prompts/workflow files x23); no hooks/MCP/executables/keys, nothing executed. Offensive attack/scanning, scraping, MetaMask agent wallet and B80 critical persistence do-not-install (11); AGPL-3.0/GPL-3.0/rider/no-LICENSE and paid/account held (21); templated variants manual-inspection (58). MIT LICENSE kept (covers catalog/docs/scripts; third-party skills keep original licenses).

## Batch 23 (2027-01-02)

Candidates 2101-2200 grade-checked: A99 C1 UNVERIFIED0 (all 100 with grade + score; 96x 100/100; scan date blank on 4 finding rows, never invented). 10 proposed Grade-A 100/100 installed text-only (ziguishian/xhs-visual-director-skill, nexscope-ai/eCommerce-Skills, daymade/claude-code-skills, freshtechbro/claudedesignskills, echris6/motion-video-kit, Sushegaad/Claude-Skills-Governance-Risk-and-Compliance, RefoundAI/lenny-skills — MIT repo LICENSEs verified; fcakyon/claude-codex-settings — Apache-2.0; 79 text/reference/license files installed, 23 files excluded incl. xhs cover PNGs x3 + agents/openai.yaml, qa-expert scripts x2, playcanvas starter HTML/JS/CSS + scripts x2, business-motion-film scripts x8 + templates HTML/JS); no hooks/MCP/executables/keys, nothing executed. C63 critical-finding offensive Supabase exploitation, offensive write-gap probing and BankrBot wallet skills do-not-install (4); Salesforce account, AGPL-3.0/custom/no-LICENSE and paid/repo-internal held (29); templated variants manual-inspection (57). MIT LICENSE kept (covers catalog/docs/scripts; third-party skills keep original licenses).

## Batch 24 (2027-01-02)

Candidates 2201-2300 grade-checked: A96 B3 D1 UNVERIFIED0 (all 100 with grade + score + scan date; 85x 100/100). 10 proposed Grade-A 100/100 installed text-only (Sushegaad/Claude-Skills-Governance-Risk-and-Compliance, rorkai/app-store-connect-cli-skills, kostja94/marketing-skills, rampstackco/claude-skills, raroque/vibe-security-skill, coreyhaines31/makerskills, yaojingang/yao-geo-skills — MIT repo LICENSEs verified; openvetta/open-vetta, gosuda/The-Dalcom-Skills — Apache-2.0; 74 text/reference/license files installed, 25 files excluded incl. agents/*.yaml x4, yao-geo-page-blueprint evals x5 + examples x13 + manifest.json + reports x2 + scripts/render_yao_geo_page_blueprint.py); no hooks/MCP/executables/keys, nothing executed. D42 shell-pipe remote-exec, B75 SSH-key reference, B85 destructive-filesystem and backlink link-scheme skills do-not-install (4); AGPL-3.0/LGPL-3.0/CC-NC/CC-SA/no-LICENSE and paid/account held (28); templated variants manual-inspection (58). MIT LICENSE kept (covers catalog/docs/scripts; third-party skills keep original licenses).

## Batch 25 (2027-01-02)

Candidates 2301-2400 grade-checked: A93 B7 UNVERIFIED0 (all 100 with grade + score + scan date; 85x 100/100). 7 of 10 proposed Grade-A 100/100 installed text-only (nexscope-ai/Amazon-Skills, getagentseal/founder-playbook, yanhua1010/self-media-content-workflow, pexoai/pexo-skills — MIT repo LICENSEs verified; majiayu000 registry archived snapshots for cloudflare-nextjs (upstream secondsky/claude-skills MIT), cocos2d-x (upstream partme-ai/full-stack-skills Apache-2.0), game-analytics (upstream AmnadTaowsoam/CerebraSkills, registry metadata MIT); 33 text/reference/license files installed, 3 files excluded incl. amazon-listing-optimization _meta.json + scripts/fetch-listing.sh, self-media-platform-copywriting agents/openai.yaml); no hooks/MCP/executables/keys, nothing executed. 3 proposed HELD at install: clickhouse-cdc, content-strategist-nocodeify-aeo, email-anti-slop — per-plugin upstream repos (dandedotdev/dotfiles, NoCodeify/aeo, pawan1997/email-forge-web) have no LICENSE file and registry metadata marks them NOASSERTION/restricted; registry root MIT does not cover mirrored skills. Critical remote-script/shell-pipe/credential-exfiltration/persistence and offensive XSS/NoSQL/DMA/CTF skills do-not-install (10); CC BY 4.0/no-LICENSE and paid/account/project-internal held (31); templated registry variants manual-inspection (49). MIT LICENSE kept (covers catalog/docs/scripts; third-party skills keep original licenses).
