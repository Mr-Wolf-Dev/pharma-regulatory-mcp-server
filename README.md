# FDA Recalls, 510(k) & Clinical Trials Intel + MCP

[![Glama MCP Server](https://glama.ai/mcp/servers/Mr-Wolf-Dev/pharma-regulatory-mcp-server/badges/score.svg)](https://glama.ai/mcp/servers/Mr-Wolf-Dev/pharma-regulatory-mcp-server)

Search **ClinicalTrials.gov v2 studies**, **openFDA drug, device and food recalls** and **FDA 510(k) medical device clearances** and get clean, flat JSON records. It reads the official public APIs over plain HTTP: no API key, no proxy, no headless browser.

Available as a **batch Apify Actor** (256 MB) and as a **Standby MCP Server** for AI agents (Claude, Cursor, n8n, Make).

- **Apify Store:** `https://apify.com/mr.wolf/pharma-regulatory-mcp-server`
- **Standby MCP endpoint:** `https://mr-wolf-1--pharma-regulatory-mcp-server.apify.actor/mcp`
- **Source code:** `https://github.com/Mr-Wolf-Dev/pharma-regulatory-mcp-server`

---

## What you can do with it

- **Clinical trial landscape:** recruiting Phase 3 trials for a condition, trials of a drug or intervention, or every study of a sponsor, with enrollment, phases and number of sites.
- **Recall monitoring:** Class I recalls of a recalling firm, ongoing device recalls, food recalls for a product keyword, with the reason for recall and distribution pattern.
- **510(k) competitive intelligence:** clearances by device name or applicant, with decision date, product code and advisory committee.
- **Regulatory answers inside an AI agent** through three MCP tools.

## Data sources

| Source                                                                              | Mode / tool                                  | Notes                                                                      |
| ----------------------------------------------------------------------------------- | -------------------------------------------- | -------------------------------------------------------------------------- |
| **ClinicalTrials.gov API v2** (`clinicaltrials.gov/api/v2/studies`)                 | `clinical_trials` / `search_clinical_trials` | Keyless. Condition, intervention, sponsor, term, status and phase filters. |
| **openFDA enforcement reports** (`api.fda.gov/{drug,device,food}/enforcement.json`) | `fda_recalls` / `search_fda_recalls`         | Keyless. Drug, device and food recalls.                                    |
| **openFDA 510(k)** (`api.fda.gov/device/510k.json`)                                 | `fda_510k` / `search_fda_device_510k`        | Keyless. Premarket notification clearances.                                |

**Not supported:** adverse events / drug safety reports (FAERS), PMA approvals, EU or other non-US registries.

---

## How to use it

### 1. Run the Actor (batch)

Pick a `mode`, fill the filters that apply to it, and click **Start**. With an empty input the defaults return 20 ClinicalTrials.gov studies for the condition `melanoma`.

**Recruiting Phase 3 melanoma trials**

```json
{
  "mode": "clinical_trials",
  "condition": "melanoma",
  "status": "RECRUITING",
  "phase": "PHASE3",
  "maxItems": 50
}
```

**Trials of one drug, any condition**

```json
{
  "mode": "clinical_trials",
  "condition": "",
  "intervention": "pembrolizumab",
  "maxItems": 100
}
```

**Class I drug recalls of a firm**

```json
{
  "mode": "fda_recalls",
  "recallCategory": "drug",
  "sponsor": "Amneal Pharmaceuticals",
  "classification": "Class I",
  "maxItems": 50
}
```

**510(k) clearances for pulse oximeters**

```json
{
  "mode": "fda_510k",
  "query": "pulse oximeter",
  "maxItems": 25
}
```

> `condition` defaults to `melanoma`. In `clinical_trials` mode, set it to an empty string when you search only by drug, sponsor or keyword.

### Which filters apply to which mode

| Field            | `clinical_trials`                                              | `fda_recalls`                                        | `fda_510k`              |
| ---------------- | -------------------------------------------------------------- | ---------------------------------------------------- | ----------------------- |
| `query`          | Free-text term (`query.term`)                                  | Exact phrase in any recall field                     | Phrase in `device_name` |
| `condition`      | Condition / disease (`query.cond`)                             | ignored                                              | ignored                 |
| `intervention`   | Drug or intervention (`query.intr`)                            | ignored                                              | ignored                 |
| `sponsor`        | Sponsor (`query.spons`)                                        | `recalling_firm`                                     | `applicant`             |
| `status`         | Overall status, upper-cased (`RECRUITING`, `COMPLETED`...)     | Recall status (`Ongoing`, `Terminated`, `Completed`) | ignored                 |
| `phase`          | Phase filter (`PHASE3`, `3`, `Phase 2`, `early phase 1`, `NA`) | ignored                                              | ignored                 |
| `recallCategory` | ignored                                                        | `drug`, `device` or `food` endpoint                  | ignored                 |
| `classification` | ignored                                                        | `Class I`, `Class II` or `Class III`                 | ignored                 |

openFDA filters are combined with `AND`.

### 2. Use it as an MCP server (Standby)

Connect Cursor, Claude Desktop or any Streamable HTTP MCP client to:

```text
https://mr-wolf-1--pharma-regulatory-mcp-server.apify.actor/mcp
```

Authenticate with your Apify token as a Bearer header:

```json
{
  "mcpServers": {
    "pharma-regulatory-mcp-server": {
      "url": "https://mr-wolf-1--pharma-regulatory-mcp-server.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

More client snippets are in [`docs/integrations/mcp-clients.md`](./docs/integrations/mcp-clients.md). The same tools also run locally over stdio with `--stdio` (or `MCP_TRANSPORT=stdio`).

#### Exposed MCP tools

| Tool                     | Arguments                                                                                                                                 |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `search_clinical_trials` | `query`, `condition`, `intervention`, `sponsor`, `status`, `phase`, `maxItems` (1-100, default 20)                                        |
| `search_fda_recalls`     | `category` (`drug`/`device`/`food`, default `drug`), `query`, `recallingFirm`, `classification`, `status`, `maxItems` (1-100, default 20) |
| `search_fda_device_510k` | `deviceName`, `applicant`, `maxItems` (1-100, default 20)                                                                                 |

Each tool returns the same normalized records as the batch dataset.

### 3. Automations

- **n8n workflow template:** [`docs/integrations/n8n-workflow.json`](./docs/integrations/n8n-workflow.json)
- **Make.com scenario blueprint:** [`docs/integrations/make-scenario.json`](./docs/integrations/make-scenario.json)

---

## Input parameters

| Field            | Type      | Default             | Description                                                               |
| ---------------- | --------- | ------------------- | ------------------------------------------------------------------------- |
| `mode`           | `string`  | `"clinical_trials"` | Data source: `clinical_trials`, `fda_recalls` or `fda_510k`.              |
| `query`          | `string`  | none                | General keyword: trial term, recalled product, or 510(k) device name.     |
| `condition`      | `string`  | `"melanoma"`        | Disease or condition for ClinicalTrials.gov.                              |
| `intervention`   | `string`  | none                | Drug or intervention name for ClinicalTrials.gov.                         |
| `sponsor`        | `string`  | none                | Trial sponsor, recalling firm, or 510(k) applicant.                       |
| `recallCategory` | `string`  | `"drug"`            | Recall endpoint when `mode` is `fda_recalls`: `drug`, `device` or `food`. |
| `classification` | `string`  | none                | Recall class filter (`Class I`, `Class II`, `Class III`).                 |
| `status`         | `string`  | none                | Trial overall status (`RECRUITING`) or recall status (`Ongoing`).         |
| `phase`          | `string`  | none                | Trial phase filter (`PHASE3`, `3`, `Phase 2`, `early phase 1`).           |
| `maxItems`       | `integer` | `20`                | Maximum records to return, 1 to 100.                                      |

---

## Output

Every item has a `recordType` (`clinical_trial`, `fda_recall` or `fda_510k`) and a `recordId` (`ct:<NCT ID>`, `fda-recall:<category>:<recall number>` or `fda-510k:<K number>`). The **Pharma & FDA Regulatory Overview** view shows `recordType`, `recordId`, `briefTitle`, `sponsor`, `overallStatus`, `recallingFirm`, `deviceName` and `url`.

### `clinical_trial`

```json
{
  "recordType": "clinical_trial",
  "recordId": "ct:NCT06697301",
  "nctId": "NCT06697301",
  "briefTitle": "Safety and Efficacy of EIK1001 in Combo With Pembro Versus Placebo and Pembro as First-Line Therapy in Patients With Advanced Melanoma.",
  "officialTitle": "A Multicenter, Randomized, Double-Blind, Active Comparator-Controlled, Adaptive Phase 2/3 Study to Evaluate the Safety and Efficacy of EIK1001 and Pembrolizumab Versus Placebo and Pembrolizumab as First-Line Therapy in Participants With Advanced Melanoma (TeLuRide-006)",
  "sponsor": "Eikon Therapeutics",
  "sponsorClass": "INDUSTRY",
  "overallStatus": "RECRUITING",
  "phases": ["PHASE2", "PHASE3"],
  "enrollmentCount": 740,
  "conditions": ["Advanced Melanoma"],
  "interventions": ["EIK1001", "Pembrolizumab (KEYTRUDA® )"],
  "startDate": "2025-05-22",
  "completionDate": "2040-12",
  "locationsCount": 127,
  "url": "https://clinicaltrials.gov/study/NCT06697301"
}
```

Fields: `nctId`, `briefTitle`, `officialTitle`, `sponsor` (lead sponsor), `sponsorClass` (`INDUSTRY`, `NIH`, `OTHER`...), `overallStatus`, `phases`, `enrollmentCount`, `conditions`, `interventions` (names), `startDate` and `completionDate` (as published, can be `YYYY-MM`), `locationsCount` (number of listed sites), `url`.

### `fda_recall`

```json
{
  "recordType": "fda_recall",
  "recordId": "fda-recall:drug:D-1253-2020",
  "recallNumber": "D-1253-2020",
  "category": "drug",
  "recallingFirm": "Amneal Pharmaceuticals of New York, LLC",
  "productDescription": "Nizatidine Oral Solution, 15 mg/mL (75 mg/5mL) USP 480 mL bottles, Rx Only Distributed by: Gemini Laboratories, LLC Bridgewater, NJ 08807 NDC 60846-301-15",
  "reasonForRecall": "CGMP Deviations: potential N-Nitrosodimethylamine (NDMA) amounts above levels established by the FDA.",
  "classification": "Class II",
  "status": "Terminated",
  "reportDate": "20200506",
  "state": "NY",
  "country": "United States",
  "distributionPattern": "Nationwide"
}
```

Fields: `recallNumber`, `category`, `recallingFirm`, `productDescription`, `reasonForRecall`, `classification`, `status`, `reportDate` (`YYYYMMDD`, as published by openFDA), `state`, `country`, `distributionPattern`.

### `fda_510k`

```json
{
  "recordType": "fda_510k",
  "recordId": "fda-510k:K915699",
  "kNumber": "K915699",
  "deviceName": "NELLCOR PORTABLE PULSE OXIMETER MODEL N-20",
  "applicant": "Nellcor, Inc.",
  "decisionDescription": "Substantially Equivalent",
  "decisionDate": "1993-05-27",
  "productCode": "DQA",
  "advisoryCommittee": "Cardiovascular",
  "clearanceType": "Traditional",
  "url": "https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm?ID=K915699"
}
```

Fields: `kNumber`, `deviceName`, `applicant`, `decisionDescription`, `decisionDate`, `productCode`, `advisoryCommittee`, `clearanceType`, `url` (FDA 510(k) database page).

---

## Pricing (Pay-Per-Event)

| Event               | When it is charged                                                          | FREE plan | BRONZE   | SILVER   | GOLD and above |
| ------------------- | --------------------------------------------------------------------------- | --------- | -------- | -------- | -------------- |
| `record-extracted`  | Batch mode: once per trial, recall or 510(k) record written to the dataset. | $0.002    | $0.0018  | $0.0016  | $0.0014        |
| `mcp-query`         | Standby mode: once per MCP tool call, however many records it returns.      | $0.005    | $0.0045  | $0.004   | $0.0035        |
| `apify-actor-start` | Once per run, per GB of memory (256 MB default = 1 event).                  | $0.00005  | $0.00005 | $0.00005 | $0.00005       |

On the FREE plan, 1,000 records cost $2. Higher Apify subscription tiers get the Store discounts shown above automatically. A search with no matches writes nothing and charges no `record-extracted` event.

---

## Limitations

- **Up to 100 records per run:** each run makes one request to one source (no pagination). Split large searches by status, phase, class or firm.
- **No date filter or sorting:** results come in the order the API returns them, which for openFDA is not newest first. Filter on `reportDate` / `decisionDate` / `startDate` downstream.
- **openFDA phrase matching:** `query`, `sponsor`, `classification` and `status` are sent as exact quoted phrases. A firm must match how openFDA writes it (`Amneal Pharmaceuticals` matches `Amneal Pharmaceuticals of New York, LLC`, a misspelling does not).
- **Keyless openFDA quotas:** openFDA rate-limits requests without an API key per IP. An openFDA error other than "no matches" fails the run; ClinicalTrials.gov requests are retried up to 3 times on HTTP 429/5xx and network errors.
- **US data only**, and only the three datasets listed above. No adverse events (FAERS).
- **Data as published:** fields are copied from the agencies' records without correction. This Actor is not affiliated with the FDA or the U.S. National Library of Medicine, and it is not medical or regulatory advice.

---

## FAQ

**Do I need an openFDA API key?**
No. All three APIs are queried keyless.

**How do I get only trials in a given phase?**
Set `phase` (`PHASE3`, `3` or `Phase 3` all work). It is sent as a ClinicalTrials.gov phase filter and re-checked on the results, so only trials whose `phases` include that value are returned. A Phase 2/3 trial matches both `PHASE2` and `PHASE3`.

**Why does `condition` affect my drug search?**
Its default is `melanoma`. Clear it when you search by intervention, sponsor or keyword only.

**Which status values can I use?**
For trials, ClinicalTrials.gov values such as `RECRUITING`, `NOT_YET_RECRUITING`, `ACTIVE_NOT_RECRUITING`, `COMPLETED`, `TERMINATED`. For recalls, openFDA values such as `Ongoing`, `Terminated`, `Completed`.

**Can I monitor new recalls every week?**
Yes: save an input as an Apify Task and schedule it, then compare `recordId` values between runs.

---

## Quick REST API call

```bash
curl -X POST "https://api.apify.com/v2/acts/mr.wolf~pharma-regulatory-mcp-server/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "fda_recalls", "recallCategory": "device", "classification": "Class I", "maxItems": 20}'
```

## Local development

```bash
npm run typecheck && npm run lint && npm test && npm run build
apify run --purge
```

## Related HTTP-Only MCP Actors by Mr. Wolf

All Actors run HTTP-only (< 512 MB RAM, zero headless browsers) with Pay-Per-Event pricing and Streamable HTTP Standby MCP endpoints:

| Actor                                          | Use Case                                                   | Apify Store                                                             | Source                                                                  |
| ---------------------------------------------- | ---------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **Shopify Store Intel, Apps & Catalog**        | Themes, 28+ apps & pixels, BNPL payments, /products.json   | [Apify Store](https://apify.com/mr.wolf/shopify-store-intel-mcp-server) | [GitHub](https://github.com/Mr-Wolf-Dev/shopify-store-intel-mcp-server) |
| **EU VAT Validator (VIES) & GLEIF LEI Lookup** | GLEIF LEI parent trees, EU VIES VAT, French SIRENE         | [Apify Store](https://apify.com/mr.wolf/global-kyb-entity-mcp-server)   | [GitHub](https://github.com/Mr-Wolf-Dev/global-kyb-entity-mcp-server)   |
| **SEC EDGAR Filings & XBRL Financials**        | 10-K, 10-Q, 8-K, Form 4 & US-GAAP XBRL metrics             | [Apify Store](https://apify.com/mr.wolf/sec-edgar-mcp-server)           | [GitHub](https://github.com/Mr-Wolf-Dev/sec-edgar-mcp-server)           |
| **Tech & Startup Jobs (4 ATS APIs)**           | Greenhouse, Lever, Ashby, SmartRecruiters + hiring signals | [Apify Store](https://apify.com/mr.wolf/ats-jobs-mcp-server)            | [GitHub](https://github.com/Mr-Wolf-Dev/ats-jobs-mcp-server)            |
| **B2B Domain Intel & Email Verifier**          | DNS/MX/SPF/DMARC deliverability, tech stack & contacts     | [Apify Store](https://apify.com/mr.wolf/domain-intel-mcp-server)        | [GitHub](https://github.com/Mr-Wolf-Dev/domain-intel-mcp-server)        |
| **EU Public Tenders & Grants (TED Europa)**    | European procurement notices by CPV, country & budget      | [Apify Store](https://apify.com/mr.wolf/eu-tenders-mcp-server)          | [GitHub](https://github.com/Mr-Wolf-Dev/eu-tenders-mcp-server)          |
| **SAM.gov US Federal Contracts**               | Keyless US federal RFPs, NAICS & contracting officers      | [Apify Store](https://apify.com/mr.wolf/us-sam-tenders-mcp-server)      | [GitHub](https://github.com/Mr-Wolf-Dev/us-sam-tenders-mcp-server)      |
