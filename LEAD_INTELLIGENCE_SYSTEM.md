# FluxStack Lead Intelligence Engine — Build & Operations Guide

**Workflow:** `FluxStack Lead Intelligence Engine`
**n8n ID:** `UrC7Q19hJJbt37F2`
**URL:** https://princeiiiiii.app.n8n.cloud/workflow/UrC7Q19hJJbt37F2
**Project:** paise paise (team)
**Data tables:** `LeadIntel_Runs` (`9G1PAY0VxAk4TdiG`) · `LeadIntel_Master` (`SltFy4yNN0LQjSkx`)
**Built:** 2026-07-03

---

## 0. TL;DR

You fill one form (paste the ICP, pick a mode), and 5–15 minutes later a **CRM-ready CSV of scored, qualified leads lands in your Gmail inbox** with an AI-written run analysis. The ICP is never hardcoded — every run rebuilds the search strategy around whatever ICP you paste.

**One thing you must do before the first run:** add your **Apify API token** (Section 2). Everything else is already wired to your existing Gmail + OpenAI credentials.

---

## 1. What the system does (the 4-stage funnel)

Quality over quantity is enforced structurally: money and AI attention are spent **wide and cheap first, deep and expensive only on winners**.

| Stage | What happens | Sources |
|---|---|---|
| **1. Discover** | AI Search Strategist converts your ICP into Google-Maps category searches → Apify Google Maps scraper finds businesses (with website/contact enrichment) → deduped against every lead you've ever exported (LeadIntel_Master) → each website is fetched and audited for **missing chatbot / WhatsApp / booking widget / Meta pixel / analytics** — i.e. the exact gaps FluxStack sells into | Google Maps, company websites |
| **2. Triage** | AI rejects poor fits with explicit reasons (chains, aggregators, dead listings, out-of-ICP) and shortlists the best by ICP fit (threshold ≥ 6/10) | AI over Stage-1 evidence |
| **3. Go deep (shortlist only)** | Decision-maker enrichment via Apify (name, title, work email, LinkedIn — C-suite/sales/ops/marketing; email **verification** in Deep mode) + Google Search **buying signals restricted to the last 90 days** (hiring, expansion, funding, launches) | Apify leads enrichment, Google Search |
| **4. Qualify & deliver** | AI scores each lead on 6 factors, writes pain points tied to evidence, matches FluxStack services, drafts 4 personalised openers (email / LinkedIn / call / WhatsApp) in Hormozi style; deterministic code computes the weighted lead score and confidence caps; only **High confidence** leads are exported (Medium tops up if fewer than 8) → CSV emailed + master table updated + AI run analysis | AI + code |

### Scoring model (computed in code, not by the AI)

`lead_score = 30% ICP fit + 25% buying intent + 15% budget potential + 15% automation readiness + 10% decision-maker quality + 5% digital presence`

- **Priority:** Hot ≥ 75 · Warm 55–74 · Cold < 55
- **Confidence rules (hard caps, applied after the AI):** unreachable website ⇒ max Medium; no contact path (no email, phone, or DM LinkedIn) ⇒ Low. Low is never exported.
- **Anti-hallucination:** the AI only sees evidence collected in this run, is instructed to write "unknown" for missing facts, and every AI output is joined back to real scraped data by code — an invented company can never reach the CSV.

### Search modes

| Mode | Places/term | Terms | Shortlist | Decision makers | Email verify | Buying signals | Apify cost cap |
|---|---|---|---|---|---|---|---|
| Quick Scan | 12 | 2 | 8 | — | — | — | $2 |
| Standard | 25 | 3 | 12 | 1/company | — | ✅ last 90 days | $4 + $4 |
| Deep Research | 40 | 4 | 18 | 2/company | ✅ | ✅ last 90 days | $8 + $10 |

Caps are enforced server-side by Apify via `maxTotalChargeUsd` — a run can never overspend. Typical real cost is far below the cap; on paid Apify tiers ($49/mo Bronze) per-lead enrichment drops ~20× (from $0.10 to $0.005).

---

## 2. ⚠️ One-time setup: Apify token (5 minutes)

1. Create a free account at https://apify.com (free tier includes $5/month usage credit).
2. Apify Console → **Settings → API & Integrations → API tokens** → copy the token.
3. n8n → **Credentials → Add credential → Bearer Auth**, name it **`Apify API Token`**, paste the token, save.
4. Open the workflow and select this credential on the 8 Apify HTTP nodes: `Start Maps Discovery Run`, `Check Maps Run`, `Fetch Maps Results`, `Start Decision-Maker Enrichment`, `Check Enrichment Run`, `Fetch Enrichment Results`, `Search Buying Signals`. (A placeholder credential named "Apify API Token" was created by the build — just open it and paste the token if it's already selected on the nodes.)
5. **Publish** the workflow (toggle top-right).

Already wired (nothing to do): Gmail (`Gmail account`), OpenAI (`n8n free OpenAI API credits`, model `gpt-5-mini`), both data tables.

---

## 3. How to run a hunt

1. Open the form: workflow → `Lead Hunt Form` node → copy the **Production URL** (path `fluxstack-lead-hunt`). Bookmark it.
2. Fill in:
   - **ICP** — plain English, as specific as you like: industry, size, geography, traits. Example: *"Real-estate brokerages in Pune with 5+ agents, running Facebook ads, no CRM"*.
   - **Target location** — "City, Country".
   - **Search mode** — start with **Standard**.
   - **Max leads in CSV** — default 20 (clamped 5–50).
   - **Notes** — optional steering (exclusions, offer to push, etc.).
3. Submit. The form responds instantly; the run continues in the background.
4. In 5–15 minutes you receive **one email** with:
   - the **CSV attachment** (`fluxstack-leads-LH-<run>.csv`) — open it, copy into your CRM;
   - an AI-written run analysis: verdict, funnel numbers, top-3 leads and who to contact first, what worked, what to improve next run.

If nothing qualified, you get a "no exportable leads" email explaining which stage filtered everything out and what to change. If the run fails (e.g. Apify credit exhausted), you get a failure alert with the cause.

### CSV columns

Company · Website · Industry · Location · Address · Decision Maker · Role · Business Email · Email Verified · Business Phone · LinkedIn · Other Social Profiles · Employees · Revenue Estimate · Google Rating · Reviews · ICP Score · Buying Intent Score · Budget Potential · Automation Readiness · Lead Score · Confidence · Priority · Pain Points · Opportunity Summary · Recommended FluxStack Service · Why Now · ROI Note · Implementation Complexity · Cold Email Opener · LinkedIn Opener · Cold Call Opener · WhatsApp Opener · Reason Selected · Sources · Last Verified · Run ID

Fields the system cannot verify are exported as `unknown` — never guessed.

---

## 4. Editing the FluxStack profile (your knowledge base)

The **`FluxStack Profile (EDIT ME)`** Set node (2nd node) holds a JSON block every AI stage reads:

- `ownerEmail` — where CSVs are delivered (currently `fluxstack03@gmail.com`)
- `services` — the 10 FluxStack services with `sellWhen` matching rules
- `idealTraits` / `disqualifiers` — global ICP guardrails merged with each run's ICP
- `offerFraming` — the Hormozi-style rules the outreach openers follow
- `typicalProjectSize` — used for budget-fit scoring

Edit the JSON, save, re-publish. **Never put the ICP here** — the ICP is form input by design.

---

## 5. Duplicate detection & the master table

Every exported lead is stored in **LeadIntel_Master**. At the start of every run, all fresh Maps results are checked against it (by domain, then company+city) — you will **never get the same company twice across runs**, regardless of ICP. Within a run, listings are deduped by domain/company+city and closed businesses are dropped.

`LeadIntel_Runs` stores every run: ICP text, mode, funnel counts (`places_scanned` → `shortlisted` → `exported`), final status (`completed` / `no_results` / `failed`) and the run summary — your continuous-improvement history.

---

## 6. Architecture notes (for maintenance)

- **Apify runs are asynchronous** with a polling loop: Start Run → Wait 45s → Check status → loop while RUNNING/READY → fetch dataset. Runs are bounded by Apify-side `timeout` and `maxTotalChargeUsd`, so the loop cannot spin forever.
- **AI calls are batched** (8 leads/call at triage, 4 at deep-qualify) to conserve OpenAI quota — a Standard run uses ~10–12 model calls.
- **Graceful degradation:** if decision-maker enrichment or the buying-signals search fails, the run continues without that data (confidence caps handle the gap). Website audits that fail mark the site unreachable rather than stopping the run.
- **Every failure path reports:** run log is closed with `failed`/`no_results` and you get an email — no silent deaths.
- **Code-node sandbox gotcha:** `URL` is not available in n8n Code nodes; domain parsing is regex-based (this was caught and fixed during live testing).

### Verified by simulated end-to-end test (execution #28/#34)

Form → strategy → Maps polling → dedup → website audit (chatbot/WhatsApp/booking/pixel detection) → triage → enrichment polling → signals → scoring → ranking → master-table insert → CSV build → **real Gmail delivery with attachment** → run-log close. Test rows use run IDs `LH-28`/`LH-34` in the data tables and can be deleted.

---

## 7. Continuous improvement playbook

After each run, read the analysis email and act:

- **Lots rejected at triage** → tighten the ICP text or change location; the email lists rejection reasons.
- **Few High-confidence leads** → run Deep Research (decision makers + verified emails raise confidence).
- **Weak buying signals** → add niche-specific intent words to the run notes (e.g. "look for franchise expansion news").
- **Great niche found** → re-run the same ICP in a different city; the master table guarantees no repeats.

### Sensible upgrades, in order of ROI
1. **Apify Bronze ($49/mo)** — enrichment cost drops ~20×; enable decision makers in Standard mode by raising `enrichLeads` in the `Build Run Settings` presets.
2. **Meta Ad Library check** for shortlisted companies (actor: `curious_coder/facebook-ads-library-scraper`) — "actively advertising" is a top-tier budget signal.
3. **LinkedIn company lookups** for B2B ICPs where Maps coverage is weak.
4. **Auto-outreach**: wire the CSV into your existing WhatsApp Engagement Engine to send the WhatsApp opener to Hot leads after your manual review.

---

## 8. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Run failed email, "Apify" mentioned | Token invalid or monthly credit exhausted | Check Apify console → billing/usage; paste fresh token into the `Apify API Token` credential |
| Empty CSV / "no exportable leads" | ICP too narrow, or everything already in master table | Widen ICP, change city, or use Deep mode |
| AI stages return "verdict missing" fallbacks | OpenAI free-credit quota exhausted | Wait for reset or swap the OpenAI credential; the run still completes with neutral scores |
| Decision makers empty in Standard | By design (cost) — enrichment runs 1/company in Standard, 2 + verification in Deep | Use Deep Research mode |
| Form URL 404 | Workflow not published | Publish the workflow |
