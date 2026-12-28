# Free n8n B2B Lead & Hiring Signal Workflows

[![n8n](https://img.shields.io/badge/n8n-Workflow%20Templates-EA4B71?logo=n8n&logoColor=white)](https://n8n.io)
[![Apify](https://img.shields.io/badge/Apify-Pay--Per--Event-00A8E8)](https://apify.com/rolfwater)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](#license)

Two production-ready, **free-to-import n8n workflows** for B2B SDRs, RevOps teams, and outbound agencies:

1. **Daily ATS Hiring Signals Radar → Slack & Google Sheets (Delta Only-New)**
   Monitors official **Greenhouse, Lever & Ashby** JSON APIs on weekdays, deduplicates previously seen postings with native Delta state, extracts **95+ B2B tech stacks + 8 buying signals + likely buyer titles**, and alerts Slack only when a *brand-new high-intent role* opens.
2. **Shopify & WooCommerce Store Intel → High-Intent Cold Email Leads**
   Turns a Google Sheet of raw e-commerce domains into live-verified B2B leads by checking **57+ apps & ad pixels**, catalog pricing & 90-day activity, and **DNS MX-verified public business emails**, then filters for high-intent gaps (**Meta Pixel + No Klaviyo + MX-verified email**) and pushes leads with a ready-to-send `outreachHook` straight into Instantly (or any cold-email sequencer).

---

## Included Templates

| Workflow File | Purpose | Powered By (Apify Store) | Schedule / Trigger |
| :--- | :--- | :--- | :--- |
| [`workflows/ats-hiring-signals-radar-n8n.json`](./workflows/ats-hiring-signals-radar-n8n.json) | Detect *new* AI, RevOps, Sales, Data & Security hires across Greenhouse/Lever/Ashby → Slack + Sheets | [`rolfwater/ats-hiring-signals-radar`](https://apify.com/rolfwater/ats-hiring-signals-radar) | Weekday 08:00 Cron |
| [`workflows/shopify-store-intel-leads-n8n.json`](./workflows/shopify-store-intel-leads-n8n.json) | Enrich raw e-commerce domains with tech stack, MX-verified emails & cold-email hooks → Sheets + Instantly | [`rolfwater/shopify-store-intel-leads`](https://apify.com/rolfwater/shopify-store-intel-leads) | Manual / Sheet Trigger |

Both workflows are **pre-bound** to the live public Apify Actors above — no slug placeholders to hunt down.

---

## One-Click Import Instructions (n8n)

1. Download the `.json` file you want from [`./workflows/`](./workflows/).
2. In your n8n instance, open **Workflows → Add workflow → ⋮ menu → Import from File** and select the downloaded JSON.
3. Add your Apify API token (get it from **Apify Console → Settings → API & Integrations**):
   - **ATS Hiring Signals Radar:** Create an **HTTP Header Auth** credential with Name `Authorization` and Value `Bearer <YOUR_APIFY_API_TOKEN>`, and attach it to the HTTP Request node.
   - **Shopify Store Intel Leads:** Set the environment variable `APIFY_API_TOKEN` in your n8n instance (or replace `{{ $env.APIFY_API_TOKEN }}` with an HTTP Header Auth credential).
4. Replace `YOUR_GOOGLE_SHEET_ID` with your own Google Sheet ID (and connect Slack / Instantly credentials if using those branches).
5. Run a quick test execution — both HTTP nodes already enforce `memory=512` and sensible timeouts out of the box.

---

## Workflow 1: ATS Hiring Signals Radar

**File:** [`workflows/ats-hiring-signals-radar-n8n.json`](./workflows/ats-hiring-signals-radar-n8n.json)  
**Actor:** [`https://apify.com/rolfwater/ats-hiring-signals-radar`](https://apify.com/rolfwater/ats-hiring-signals-radar)

### What It Does
- **Zero headless browsers / zero anti-bot blocks:** Calls official public JSON APIs for Greenhouse, Lever (US & EU), and Ashby.
- **Native Delta Only-New deduplication (`onlyNewJobs: true`):** Persists seen job IDs per company in an Apify Named Key-Value Store so you never get pinged twice (or re-billed) for stale postings.
- **High-intent filtering in n8n:** Keeps only `isNewSinceLastRun === true` roles matching `ai_initiative`, `revenue_expansion`, `first_or_founding_role`, or `leadership_hire`.
- **Dual output:** Posts formatted alerts to `#b2b-hiring-signals` in Slack and appends structured rows (`Company`, `ATS`, `Title`, `HiringSignals`, `TechStack`, `LikelyBuyers`, `Salary`, `JobUrl`) to Google Sheets.

### Cost Protection
- Pre-configured with `maxTotalChargeUsd=1.00` and `memory=512`.
- 404 slugs, empty boards, filtered-out roles, and duplicate old jobs incur **`$0` for job/signal events** (only the tiny once-per-run `apify-actor-start` startup event applies).

---

## Workflow 2: Shopify & WooCommerce Store Intel Leads

**File:** [`workflows/shopify-store-intel-leads-n8n.json`](./workflows/shopify-store-intel-leads-n8n.json)  
**Actor:** [`https://apify.com/rolfwater/shopify-store-intel-leads`](https://apify.com/rolfwater/shopify-store-intel-leads)

### What It Does
- Reads a list of store domains from the `TargetDomains` tab (`domain` column) of your Google Sheet, deduplicates them in a Code node, and calls the Actor synchronously.
- Detects **57+ apps & ad pixels** across 6 buckets (Email/SMS, Support, Reviews, Subscription/Loyalty, Ad Pixels/Analytics, Payments/BNPL).
- Checks storefront liveness, `/password` locks, catalog SKU count/pricing, and 90-day product update recency.
- Extracts public business emails (filtering static asset/placeholder noise), runs live **DNS MX verification**, and generates `missingStackOpportunities` + a concise `outreachHook`.
- Filters for **Meta Pixel detected + NO Klaviyo detected + `hasMxVerifiedEmail === true`**, then writes qualified rows to `QualifiedLeads` and optionally pushes them to Instantly v2 (`COLD_EMAIL_API_KEY` + `COLD_EMAIL_CAMPAIGN_ID`).

### Cost Protection
- Dead domains, HTTP 404s, password-locked Shopify stores, and 0-product empty shells incur **`$0` for `store-live-profile` and `verified-contact-email` events** (only the `$0.0001` once-per-run `apify-actor-start` event applies).

---

## Suggested GitHub Repo Setup

- **Repository name:** `free-n8n-b2b-lead-workflows`
- **Topics:** `n8n`, `n8n-workflow`, `n8n-template`, `b2b-leads`, `outbound`, `revops`, `apify`, `greenhouse`, `shopify-leads`

## License

MIT — fork, customize, and deploy freely in your own n8n instance.
