# Kirby SEO Timing Benchmarks - Dispatcher

This skill handles SEO timeline forecasting, stall triage, and velocity acceleration based on Google's indicative October 2026 timing benchmarks (press-corroborated for Tier 1 rows only) (Gary Illyes, Search Central Live Deep Dive Europe, Barcelona, Oct 2, 2026; digitized from Edward Sturm / The Edward Show Ep. E1192 with separate press recaps — see `01_google_timing_matrix.md` §1.0).

## 📚 Reference Index
- **01: The Google Timing Matrix (Indicative)** -> Read `./01_google_timing_matrix.md` (the 11-process benchmark table, typical vs. slowest-case ranges, corroboration status, and confidence tiers)
- **02: Sequential Delay Compounding** -> Read `./02_sequential_delay_compounding.md` (the pipeline-stacking law; modeling upstream crawl debt that cascades into downstream stalls)
- **03: Quality vs. Technical Diagnosis** -> Read `./03_quality_vs_technical_diagnosis.md` (triage protocol separating infrastructure delays from algorithmic quality rejection)
- **04: Client SLA & Expectation Management** -> Read `./04_client_sla_and_expectation_management.md` (governance frameworks, contract SLA templates, migration schedules, recovery projections, §4.6 The 90-Day Evaluation Gate & SEO Changelog Latency, §4.8 AI Search Engine Propagation Windows, and §4.9 Subfolder Maturation & Bulk-Spike Expectation Range)
- **05: Velocity Acceleration Playbook** -> Read `./05_velocity_acceleration_playbook.md` (tactical protocols to compress timeframes: authority signals, internal link velocity, IndexNow, real-traffic routing, §5.5 Late-Mover Crawl Acceleration for seasonal/promotional resets, and §5.6 Subfolder Maturation Observation (untiered directional))

## When to Use
- A stakeholder asks "how long will SEO take?", "why isn't my page indexed yet?", or "when will we recover from the core update?" and you need empirical ranges instead of "it depends" (Matrix: `01_google_timing_matrix.md`).
- You are forecasting a launch, content refresh, or migration schedule and must commit dates or budgets (apply the compounding model in `02_sequential_delay_compounding.md` before quoting anything from the Matrix).
- You are triaging a stalled asset (URL not discovered, not crawled, not indexed, or changes not reflected in SERPs) and must decide: technical fix vs. quality remediation vs. wait (protocol: `03_quality_vs_technical_diagnosis.md`).
- A URL, recrawl, or sitemap has been pending for "months or never" — classify it as a suspected algorithmic quality rejection, not a queue failure (`03_quality_vs_technical_diagnosis.md` §3.3).
- You are drafting or auditing client contracts, SLAs, or expectation-setting documents for SEO deliverables (`04_client_sla_and_expectation_management.md`).
- You are planning a site migration and need the realistic 1–3 month typical / 6 months-to-1+-year slow-case window plus the pre-migration checklist (`04_client_sla_and_expectation_management.md` §4.4; operational migration execution is `../../kirby-seo-deployment/SKILL.md` Module 20).
- You are projecting recovery from a core update (3–6 months typical, gated on the *next* core update) or a manual action (1–2 weeks typical; dormant sites suffer) (`01_google_timing_matrix.md` rows 9–10).
- You need to compress any of these windows and want sanctioned acceleration levers (authority, link velocity, IndexNow, real traffic) with their risk envelopes (`05_velocity_acceleration_playbook.md`).
- You are launching seasonal or promotional landing pages on a compressed timeline (1–2 weeks before peak events) and require the Late-Mover Crawl Acceleration Protocol to force Googlebot discovery and indexing via global navigation and homepage Viewport 1 anchors within 6–12 hours (`05_velocity_acceleration_playbook.md` §5.5).
- You are setting post-intervention evaluation windows or client reporting expectations for on-page/technical changes — mandate the 90-day evaluation gate (`04_client_sla_and_expectation_management.md` §4.6) aligned to `../../kirby-seo-telemetry/SKILL.md` Module 15.
- You are asked what to do during an **Active Core Update Rollout Window** (rollout + 7d settle; verify live status on `status.search.google.com`) → `04_client_sla_and_expectation_management.md` §4.7 and `../../kirby-seo-telemetry/SKILL.md` Module 16.
- You are setting client expectations for AI search visibility lag (Google AI Overviews / Gemini `2–4 weeks` vs. ChatGPT Search: **Active Bing IndexNow push (UTM/share params stripped) + `lastmod`: median `6.81d` pickup [check Day 7 & Day 21, `50%` rotation gate]** vs. **Passive 3P consensus: `60–120d`**, directional outside the Matrix) → `04_client_sla_and_expectation_management.md` §4.8 and `../../kirby-aiseo-skill/SKILL.md` Module 2 §2.16.1B.

## Routing Boundaries (do not duplicate sibling skills)
- **Detecting** stalls from GSC telemetry (threshold alerts, coverage deltas) lives in `../../kirby-seo-telemetry/SKILL.md` Module 12. This skill defines the thresholds and the diagnosis; telemetry instruments them.
- **Single-variable isolated changelog tracking** (`seo_changelog.json`) and 90-day evaluation cooldown governance live in `../../kirby-seo-telemetry/SKILL.md` Module 15. This skill supplies the pipeline latency model.
- **Deploying** migrations under timing benchmarks (staging, cutover, monitoring windows) lives in `../../kirby-seo-deployment/SKILL.md` Module 20. This skill supplies the schedule math.
- **Launch milestone calibration** for a brand-new site (Day 1 discovery spike, sitemap processing, and canonical consolidation; pacing rule: `../../kirby-seo-deployment/SKILL.md` Module 7 §7.2) lives in `../../kirby-zero-to-100-seo/SKILL.md` Module 2, which consumes this skill's Matrix.
- **Title/snippet refresh expectations** after the 1-Hour SEO Update live in `../../kirby-aiseo-skill/SKILL.md` Module 16, aligned to the Matrix's 1–2 day propagation reality.
- Off-site authority building (the input to velocity acceleration) is executed by `../../kirby-off-page-seo/SKILL.md`; this skill only specifies the timing leverage.

## Confidence Doctrine
All Matrix figures are **indicative typical ranges and upper bounds**, not contractual SLAs from Google. Rows corroborated by the Tier 1 press recaps (Search Engine Journal, PPC Land, Search Engine Roundtable) are Tier 1 when separately reported by at least one of them; any other row is Tier 2 (directional): video dossier only, or recapped only by a non-Tier-1 source such as Palai Media for row 3. Non-Matrix observations include §4.8 (ChatGPT Search: active Bing IndexNow push `median 6.81d` pickup vs. passive 3P consensus `60–120d`, untiered directional practitioner benchmarks outside the Matrix), §1.3 (the `<5 min` fresh-URL observation, untiered directional), and §5.6 (untiered directional; `~3-month` subfolder maturation / `~8-month` `~70%` single observed `BrowserStack` case, directional single-source). Never quote a figure to a client without its tier or, for the non-Matrix observations above, the explicit label `Untiered (directional, single-source)`, defined here because the `01_google_timing_matrix.md` §1.0 tiers cover Matrix rows only.

## Canonical Knowledge Base (`agent-kb`)
- Pull compact timing, rollback, indexation, and NavBoost benchmarks via `kb_get("seo.ai_search.multiformat_geo")`, `kb_get("seo.ai_search.qfo_bofu_and_rollback")`, `kb_get("seo.technical.indexation_and_architecture")`, and `kb_get("seo.onpage.geo_and_ctr")`.
