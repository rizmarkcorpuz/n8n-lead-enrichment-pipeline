# n8n Lead Enrichment Pipeline

![N8N](https://img.shields.io/badge/n8n-workflow-orange?style=flat-square&logo=n8n)
![HubSpot](https://img.shields.io/badge/HubSpot-CRM-orange?style=flat-square&logo=hubspot)
![GoHighLevel](https://img.shields.io/badge/GoHighLevel-CRM-blue?style=flat-square)
![Slack](https://img.shields.io/badge/Slack-alerts-purple?style=flat-square&logo=slack)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

N8N workflow that enriches inbound leads, scores them, and routes to HubSpot or GoHighLevel with Slack alerts for hot leads.

---

## Overview

This pipeline automates the full journey from raw inbound lead to scored, enriched CRM contact — in under 2 seconds.

**What it does:**

1. Accepts an inbound lead via a POST webhook (from a form, landing page, or ad platform)
2. Verifies the email address using the Hunter.io API
3. Scores the lead 0–100 based on email quality, job title, company size, industry, and source intent
4. Routes HOT leads (score ≥ 70) to **HubSpot** and fires a `#hot-leads` Slack alert
5. Routes WARM/COLD leads (score < 70) to **GoHighLevel**, adds an enrichment note, assigns a pipeline stage, and posts to `#leads`

---

## Architecture

```
Inbound Webhook → Hunter.io Verify → Score Lead → [IF score ≥ 70]
                                                      ├── YES → HubSpot → Slack #hot-leads
                                                      └── NO  → GHL → Pipeline Stage → Slack #leads
```

See [docs/flow-diagram.md](docs/flow-diagram.md) for the full ASCII decision tree.

---

## Workflows

| File | Description |
|------|-------------|
| `workflows/lead-enrichment.json` | Main pipeline: Webhook → Enrich → Score → Route |
| `workflows/ghl-fallback.json` | GHL branch: Create contact, add note, assign pipeline stage |

---

## Prerequisites

- **N8N** v1.0+ (self-hosted or cloud) — [docs.n8n.io](https://docs.n8n.io)
- **Hunter.io** account — [hunter.io](https://hunter.io) (free tier: 25 req/month)
- **HubSpot** account with Private App token
- **GoHighLevel** account with API key
- **Slack** Incoming Webhook URL

---

## Setup

### 1. Configure Environment Variables

Copy `.env.example` to `.env` and fill in your credentials:

```bash
cp .env.example .env
```

| Variable | Description |
|----------|-------------|
| `HUNTER_API_KEY` | Hunter.io API key for email verification |
| `HUBSPOT_TOKEN` | HubSpot Private App token (pat-na1-...) |
| `GHL_API_KEY` | GoHighLevel API key |
| `GHL_PIPELINE_ID` | GHL Pipeline ID for lead routing |
| `GHL_STAGE_NEW_LEAD` | GHL Stage ID for new leads |
| `SLACK_WEBHOOK_URL` | Slack Incoming Webhook URL |

In N8N, these are configured under **Settings > Credentials** and referenced via `$env["VARIABLE_NAME"]` in workflow expressions.

### 2. Import Workflows into N8N

**Option A — UI Import:**
1. Open your N8N instance
2. Go to **Workflows > New > Import from file**
3. Import `workflows/lead-enrichment.json`
4. Repeat for `workflows/ghl-fallback.json`

**Option B — API Import:**
```bash
curl -X POST https://your-n8n.example.com/api/v1/workflows \
  -H "X-N8N-API-KEY: your-n8n-api-key" \
  -H "Content-Type: application/json" \
  -d @workflows/lead-enrichment.json
```

### 3. Configure Credentials in N8N

After import, open each workflow and attach credentials:

- **Hunter.io HTTP Request node** — Add your `HUNTER_API_KEY` to the URL expression or as an N8N credential
- **HubSpot Create Contact node** — Connect your HubSpot OAuth2 or Private App credential
- **Slack nodes** — Use the `SLACK_WEBHOOK_URL` in the HTTP Request node or configure Slack API credentials

### 4. Activate Workflows

1. Open each workflow in N8N
2. Toggle the **Active** switch in the top right
3. Copy the webhook URL from the Webhook trigger node
4. Point your lead form or ad platform to: `https://your-n8n.example.com/webhook/lead-inbound`

---

## Webhook Payload Format

Send a `POST` request to your webhook URL with the following JSON body:

```json
{
  "email": "jane.doe@acmecorp.com",
  "first_name": "Jane",
  "last_name": "Doe",
  "company": "Acme Corp",
  "job_title": "VP of Engineering",
  "company_size": "201-500",
  "industry": "SaaS",
  "phone": "+1-555-0100",
  "website": "https://acmecorp.com",
  "source": "demo_request"
}
```

### Field Reference

| Field | Type | Description |
|-------|------|-------------|
| `email` | string | Required. Lead's email address |
| `first_name` | string | Lead's first name |
| `last_name` | string | Lead's last name |
| `company` | string | Company name |
| `job_title` | string | Job title (used for seniority scoring) |
| `company_size` | string | One of: `1-10`, `11-50`, `51-200`, `201-500`, `501-1000`, `1001-5000`, `5001-10000`, `10001+` |
| `industry` | string | Industry vertical |
| `phone` | string | Phone number |
| `website` | string | Company website URL |
| `source` | string | Lead source: `demo_request`, `contact_sales`, `webinar`, `whitepaper`, `organic`, etc. |

---

## Scoring Logic

Leads are scored 0–100 based on the following criteria:

| Signal | Condition | Points |
|--------|-----------|--------|
| Email verification | Valid (Hunter.io) | +30 |
| Email verification | Accept-all | +15 |
| Email verification | Invalid | -10 |
| Company size | Enterprise (201+) | +25 |
| Company size | Mid-market (51-200) | +15 |
| Company size | SMB (11-50) | +8 |
| Job title | Executive / Decision-maker | +30 |
| Job title | Manager-level | +15 |
| Job title | Individual contributor | +5 |
| Industry | SaaS, Fintech, Healthcare... | +15 |
| Source | Demo request / Contact sales | +20 |
| Source | Webinar / Whitepaper | +10 |

**Tier mapping:**
- **HOT** (70–100) → HubSpot → `#hot-leads`
- **WARM** (40–69) → GoHighLevel → `#leads`
- **COLD** (0–39) → GoHighLevel → `#leads`

---

## Example Output

### Webhook Response (HOT lead)
```json
{
  "status": "accepted",
  "score": 85,
  "tier": "HOT",
  "contact_id": "12345678"
}
```

### Slack Alert (`#hot-leads`)
```
🔥 HOT LEAD ALERT 🔥

Name: Jane Doe
Email: jane.doe@acmecorp.com
Company: Acme Corp
Title: VP of Engineering
Score: 85/100 (HOT)

Score Breakdown:
Valid email (+30)
Enterprise company size (+25)
Executive/Decision-maker title (+30)

Email Verified: valid
Source: demo_request
Enriched At: 2024-01-15T14:32:01.000Z

View in HubSpot
```

### Webhook Response (WARM lead routed to GHL)
```json
{
  "status": "routed_to_ghl",
  "ghl_contact_id": "abc123xyz",
  "tier": "WARM",
  "score": 55
}
```

---

## Extending the Pipeline

- **Add more enrichment sources** — Insert an HTTP Request node after Hunter.io to call Clearbit, Apollo.io, or LinkedIn APIs
- **Custom scoring weights** — Edit the `Score Lead` Function node to adjust point values per your ICP
- **Add email sequences** — After HubSpot contact creation, trigger a HubSpot sequence or add to a GHL automation
- **Dead-letter queue** — Add an Error Trigger workflow to catch failed executions and log to Airtable or Google Sheets

---

## License

MIT — use freely, contributions welcome.
