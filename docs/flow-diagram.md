# Lead Enrichment Pipeline — Flow Diagram

## Main Workflow: `lead-enrichment.json`

```
┌─────────────────────────────────────────────────────────────────────┐
│                     INBOUND LEAD (POST /webhook)                    │
│           { email, first_name, last_name, company,                  │
│             job_title, company_size, industry, source }             │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    HUNTER.IO EMAIL VERIFICATION                     │
│  GET https://api.hunter.io/v2/email-verifier?email=...              │
│  Returns: { status: "valid" | "invalid" | "accept_all", ... }       │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        LEAD SCORING FUNCTION                        │
│  Scoring criteria:                                                  │
│  ┌────────────────────────────────────────────────────────────┐    │
│  │  Email valid (Hunter.io)       → +30 pts                   │    │
│  │  Email accept_all              → +15 pts                   │    │
│  │  Email invalid/unverified      → -10 pts                   │    │
│  │  Enterprise company size       → +25 pts                   │    │
│  │  Mid-market company size       → +15 pts                   │    │
│  │  SMB company size              → +8 pts                    │    │
│  │  Executive/Decision-maker      → +30 pts                   │    │
│  │  Manager-level title           → +15 pts                   │    │
│  │  Individual contributor        → +5 pts                    │    │
│  │  High-value industry (SaaS...) → +15 pts                   │    │
│  │  High-intent source            → +20 pts                   │    │
│  │  Mid-intent source             → +10 pts                   │    │
│  └────────────────────────────────────────────────────────────┘    │
│  Output: { ...lead, enrichment: { score, tier, scoreReasons } }     │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             ▼
                 ┌───────────────────────┐
                 │   SCORE >= 70? (IF)   │
                 └───────────┬───────────┘
                             │
              ┌──────────────┴──────────────┐
         YES  │                             │  NO
       (HOT)  │                             │  (WARM / COLD)
              ▼                             ▼
┌─────────────────────────┐   ┌──────────────────────────────┐
│  HUBSPOT CREATE CONTACT │   │  GHL FALLBACK WORKFLOW       │
│  • Sets lifecycle:lead  │   │  (see ghl-fallback.json)     │
│  • Sets status: NEW     │   │  Routes to GHL CRM pipeline  │
│  • Pushes all fields    │   └──────────────────────────────┘
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  SLACK: #hot-leads      │
│  :fire: HOT LEAD ALERT  │
│  • Name, email, company │
│  • Score & breakdown    │
│  • Link to HubSpot      │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  RESPOND TO WEBHOOK     │
│  { status, score, tier, │
│    contact_id }         │
└─────────────────────────┘
```

---

## Fallback Workflow: `ghl-fallback.json`

```
┌─────────────────────────────────────────────────────────────────────┐
│              WARM/COLD LEAD (from Score >= 70? FALSE branch)        │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     PREPARE GHL PAYLOAD                             │
│  Normalizes field names, builds tags array, maps custom fields      │
│  Tags: ["n8n-enriched", "warm-lead", "source-webinar"]             │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     GHL CREATE CONTACT                              │
│  POST https://rest.gohighlevel.com/v1/contacts/                     │
│  Bearer Token: $env.GHL_API_KEY                                     │
└────────────────────────────┬────────────────────────────────────────┘
                             │
                             ▼
                 ┌───────────────────────┐
                 │  STATUS CODE = 200?   │
                 └───────────┬───────────┘
                             │
              ┌──────────────┴──────────────┐
         YES  │                             │  NO
              ▼                             ▼
   ┌──────────────────┐          ┌──────────────────────┐
   │ GHL ADD NOTE     │          │  RESPOND 500 ERROR   │
   │ (enrichment data)│          │  { status: "error" } │
   └────────┬─────────┘          └──────────────────────┘
            │
            ▼
   ┌──────────────────┐
   │ GHL ASSIGN STAGE │
   │ (pipeline stage) │
   └────────┬─────────┘
            │
            ▼
   ┌──────────────────┐
   │ SLACK NOTIFY     │
   │ #leads channel   │
   └────────┬─────────┘
            │
            ▼
   ┌──────────────────┐
   │ RESPOND SUCCESS  │
   │ { ghl_contact_id,│
   │   tier, score }  │
   └──────────────────┘
```

---

## Lead Tier Classification

| Score Range | Tier | Destination | Slack Channel |
|-------------|------|-------------|---------------|
| 70 – 100    | HOT  | HubSpot     | `#hot-leads`  |
| 40 – 69     | WARM | GHL         | `#leads`      |
| 0 – 39      | COLD | GHL         | `#leads`      |

---

## Data Flow Summary

```
Inbound Webhook
     │
     ├── Hunter.io (email verification)
     │
     ├── Scoring Function (0-100)
     │
     ├── [score >= 70] ──► HubSpot ──► Slack #hot-leads
     │
     └── [score < 70]  ──► GHL ──► Pipeline Stage ──► Slack #leads
```
