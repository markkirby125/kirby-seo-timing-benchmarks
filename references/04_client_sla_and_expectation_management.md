# Reference 04: Client SLA & Expectation Management

*Application of the Illyes Oct 2026 benchmarks (Ep. E1192 analysis) to governance: contracts, SLAs, migration schedules, and recovery projections. These numbers eliminate guesswork when diagnosing stalled assets, managing client expectations, and planning architectural migrations.*

## 4.1 The SLA Doctrine

1. **Never sell a Google-side timeline as a deliverable.** The Matrix describes Google's pipeline, which you influence but do not control. SLAs cover *your* actions (audit complete in N days, fixes deployed by date X), with Google-side expectations quoted separately as planning ranges.
2. **Quote typical as the plan, slowest-case as the risk envelope**, and always name the gate: "title refreshes typically land in 1–2 days *after recrawl*, and recrawl of an established page runs ~30 days — so our planning window is 4–6 weeks."
3. **Bundling rule:** any client-facing timeline for a change = stage-sum forecast (per `02_sequential_delay_compounding.md` §2.4) + one explicit acceleration lever if used (per `05_velocity_acceleration_playbook.md`), never silent optimism.
4. **The 'never' conversation:** contracts must acknowledge the quality verdict tail (Matrix §1.2). Promising eventual indexation of an asset Google has quality-rejected is the #1 source of failed SEO retainers.

## 4.2 Contract SLA Templates (adapt per engagement)

**Content/refresh retainer:**
- Agency SLA (own actions): audit within 5 business days; fixes staged within 10; deployment per `../../kirby-seo-deployment/SKILL.md` velocity rules.
- Expectation annex (Google-side, non-binding): new-URL discovery ~20h typical / weeks+ slow tail; recrawl ~30d; title & snippet SERP refresh 1–2d post-recrawl / weeks-months slow; client informed that slow tails indicate quality verdicts requiring asset change, not waiting.

**Site migration engagement (see §4.4):**
- Expectation annex: signal consolidation 1–3 months typical; 6 months to 1+ year slow case; traffic parity checkpoints at 30/60/90 days; formal escalation at 6 months.
- Liability carve-out: post-migration ranking variance within the consolidation window is pipeline behavior, not agency error, absent a technical defect on the checklist.

**Core-update recovery engagement:**
- Expectation annex: 3–6 months typical, and *gated on Google's next core update deployment* — remediation quality is necessary but the macro recalculation is Google's schedule (row 9). Set review checkpoints aligned to known core-update cadence, not weekly ranking reports.

## 4.3 Expectation-Setting Scripts

- "How long until we see results?" → Quote row-appropriate stage sums: "New content is typically discoverable in about a day and indexable within hours after that — *if* the site is being crawled healthily. For changes to existing pages, Google refreshes on roughly a 30-day cycle, so we plan on 4–6 weeks to see title and snippet updates land."
- "Our competitor outranked us with a fresh page in minutes." → Explain the authority bypass (`01_google_timing_matrix.md` §1.3): earned priority, not a tactic; the path is authority + real traffic + topical density over time.
- "It's been 3 months, nothing changed." → Run the triage protocol (`03_quality_vs_technical_diagnosis.md` §3.2) before any statement; if classified as quality verdict, present the asset-change options, not a wait-and-see.

## 4.4 Migration Scheduling Framework

Benchmark anchors: **1–3 months typical, 6 months to 1+ year slowest** (Matrix row 8); canonical consolidation adds 1–3 weeks post-cutover (row 7) under clean signals.

1. **Pre-migration (T-minus):** freeze URL taxonomy; map all redirects 1:1; purge conflicting canonical signals (internal links to deprecated URLs, sitemaps listing non-canonicals, chained 301s) — the canonical lag extends to *months* when mixed signals persist.
2. **Cutover:** single-event flip (staging doctrine: `../../kirby-seo-deployment/SKILL.md` Module 7 / Module 20); regenerate and submit XML sitemaps at cutover (processing: ~24h typical, 14d slow); expect the ~20h discovery cadence to re-fire against the new URL space.
3. **Consolidation window (months 1–3):** monitor GSC coverage migration of old→new, canonical resolution, and crawl-rate transfer. Do not layer new architecture changes on top mid-window.
4. **Escalation (month 6+):** traffic materially below pre-migration baseline at 6 months triggers the §3.4 escalation — full technical re-audit plus per-template quality review; beyond 6 months the slow-case window is exhausted and the deficit is yours or the asset's, not Google's queue.

## 4.5 Reporting Cadence Alignment

Report *leading* indicators inside Google's windows, not lagging outcomes outside them: crawl stats and discovery events (daily), coverage transitions (weekly), canonical resolution (weekly), ranking/traffic deltas (monthly, with core-update gating noted on row 9 recoveries). Instrumentation: `../../kirby-seo-telemetry/SKILL.md` Module 12.

## 4.6 The 90-Day Evaluation Gate & SEO Changelog Latency

*Source & Context: The SEO Meta Study (Krešimir Ćorluka; Zenodo DOI: 10.5281/zenodo.22768160) discussed in The Edward Show (Ep. 1191 / Ep. 1207) and [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 15.*

1. **Pipeline Latency Compounding on Established Pages**:
   - For changes to existing URLs (title refreshes, on-page restructuring, category linking), the gate is the recrawl cycle: ~30 days typical (row 2), with slow tails stretching to months; SERP refresh then lands in 1–2 days post-recrawl (row 5).
   - Canonical re-evaluation (row 7, 1–3 weeks) stacks on top only for canonical switches and migrations, per the stage-chain table in `02_sequential_delay_compounding.md` §2.2. Post-crawl indexing itself is not a meaningful lag source (row 3, from ~1.5h, Tier 2 directional).
   - 90 days ≈ three recrawl cycles — the minimum horizon before a result reflects algorithmic lift rather than crawl-queue lag, seasonality, or stochastic SERP volatility.

2. **The 90-Day Evaluation Gate Alignment**:
   - This latency model explains why the telemetry-owned gate is set at **90 days** (`evaluation_gate_days`, schema minimum 90): record each intervention as a single-variable event with a paired control cohort, per template or category cluster, in `seo_changelog.json` — governance and schema live in [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 15 §15.2; do not duplicate them here.
   - Consequence for planning: never declare an intervention `VALIDATED` or `REVERTED` inside three recrawl cycles — a concurrent 10–20 change sprint ("shotgun SEO", §15.1) destroys causal attribution entirely.

3. **Narrow Freeze on New Pages and Tools (directional, single-source; not a Google rule):** For a new page or single-page tool that has just started getting impressions, hold layout and structural text for roughly 90 days, as logged by the `FREEZE` entry in [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 15 §15.2 (scope, carve-outs and hedges live there). Established pages are out of scope, and defect fixes are always allowed. Monthly reporting (§4.5) is read-only for frozen URLs.
   - **Operational Clock Carve-Outs (`kb_get("seo.ai_search.multiformat_geo")`, `kb_get("seo.ai_search.qfo_bofu_and_rollback")`, `kb_get("seo.technical.indexation_and_architecture")`, `kb_get("seo.onpage.geo_and_ctr")`):**
     - **`30d` Pricing/Timestamp Refresh:** Permitted inside `90d` structural freezes on money layouts (update prices and timestamps every `30d` without altering structural layout/copy).
     - **`72h` Post-GSC-Indexed QFO Pass/Fail Clock:** For QFO/BOFU tests, confirm indexed status in GSC first (`24–48h` GSC lag; never start on `Discovered - not indexed`), then evaluate `72h` post-indexation (`>10` impressions in pos 1–5 = pass).
     - **`staged_rollback` & Spam Recovery:** Fix weakest cluster and wait `2–4w` in GSC before next wave; full spam-update recovery runs `2.5–5mo`.
     - **`13mo` NavBoost Window:** User-engagement and SERP centerpiece signals accumulate across a rolling `13-month` NavBoost memory window — plan sustained click/satisfaction parity accordingly.

## 4.7 Active Core Update Rollout Window (Rollout + 7d Settle — Check `status.search.google.com`)

- Client message: rankings are volatile during any active Google core or spam rollout (`status.search.google.com`). We snapshot now, and compare only once the rollout completes plus 7 full settle days. Structural changes during the window are queued, not shipped, apart from logged defect fixes.
- Recovery reality: macro recovery typically waits for the next core update (Reference 01 row 9, 3–6 months typical; spam recovery `2.5–5mo`). Never promise a date.
- Protocol and freeze rule: `../../kirby-seo-telemetry/SKILL.md` Module 16.

## 4.8 AI Search Engine Propagation Windows (Directional — Outside the Google Matrix)

*Scope note: These are **directional practitioner benchmarks outside the 11-row Google Search Matrix** (`01_google_timing_matrix.md`), not part of Gary Illyes's Oct 2026 Google Search Central disclosure. Canonical answer-engine mechanics and testing protocols live in `../../kirby-aiseo-skill/SKILL.md` (Module 2 §2.16.1B, §2.28B), `../../kirby-seo-telemetry/SKILL.md` (Module 9, Module 15 §15.3), and `kb_get("seo.ai_search.multiformat_geo")`.*

| AI Search Surface | Directional Window | Pipeline Driver |
|---|---|---|
| **Google AI Overviews / Gemini** | **2–4 weeks** | Queries Google's live web index directly; first-party BOFU, `/trust`, and SSOT updates surface once crawled and indexed. |
| **ChatGPT Search (Active Bing IndexNow Push)** | **Median `6.81d` pickup** *(check Day 7 & Day 21; `50%` rotation gate)* | Strip UTM/share params before Bing IndexNow push + sync XML `lastmod` on indexable SSR pages (`OAI-SearchBot`/`Bingbot` allowed). Stop sprint at `50%` visibility and rotate to next subservice. |
| **ChatGPT Search / Thinking (Passive 3P Consensus)** | **60–120 days** | Passive third-party comparison consensus, unpushed domains, slower grounding refresh, and multi-step reasoning filters. |

1. **Measurement Standard (`3–5×` Multi-Run Synthesis Recommendation Share + Conversions):** Single-run LLM prompts exhibit `1 vs 9` sub-query non-determinism. Measure visibility by running target prompts **`3–5×` across fresh sessions plus multi-turn follow-ups**, tracking **Synthesis Recommendation Share** (percentage of runs where the synthesized prose actively names and recommends the brand, not footnote links alone) alongside attributed conversions.
2. **Client Expectation Setting:** Brief stakeholders upfront on the split: active Bing IndexNow push (clean canonical URLs + `lastmod`) drives ChatGPT Search pickup at a **median `6.81d`** (audit at Day 7 & Day 21; rotate at `50%`), whereas passive third-party consensus lags Google AIO (`2–4 weeks`) by **60–120 days**. Trailing passive ChatGPT consensus at week 4 reflects platform architecture latency, not campaign failure. For subfolder publishing pacing (distinct from §4.6 item 3's 90-day layout/text freeze on new pages/tools), see §4.9 below and `05_velocity_acceleration_playbook.md` §5.6.

## 4.9 Subfolder Maturation & Unqualified Bulk-Spike Expectation Range (Directional — Outside the Matrix)
- **Non-binding planning range (untiered directional, single-source, `05_velocity_acceleration_playbook.md` §5.6; never a contractual SLA or promise):** for enterprise/programmatic subfolders (`~5,000` pages; not ordinary small editorial clusters; distinct from §4.6 item 3's 90-day freeze) plan on about **3 months** of maturation, and advise against mass AI-doc publication without per-URL utility review. Pacing rule: `../../kirby-seo-deployment/SKILL.md` Module 7 §7.2.
