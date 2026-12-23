# Lead Qualification & CRM Sync (n8n + Gemini + HubSpot + Slack)

n8n workflow for scoring inbound B2B leads from web forms, optionally enriching the company homepage, syncing qualified contacts and deals into HubSpot (with email upsert deduplication), and posting Block Kit cards to Slack.

Uses **Google Gemini (`gemini-2.0-flash`)** by default so you can test on Google AI Studio's free tier, and keeps credentials stripped to placeholders.

<!-- Add screenshots of the imported workflow canvas, Slack Block Kit card, and HubSpot deal here (e.g. ./images/canvas.png) -->

## Architecture

```mermaid
flowchart LR
    subgraph S1["1. Intake & Enrichment"]
        W["Webhook POST<br/>/lead-intake"] --> N["Normalize Lead &<br/>Check Domain"]
        N --> IF1{"Corporate<br/>website?"}
        IF1 -- "Yes" --> HTTP["HTTP GET<br/>Homepage"] --> EXT["Extract Site Context"]
        IF1 -- "No" --> EXT
    end

    subgraph S2["2. AI Scoring & Validation"]
        EXT --> LLM["Basic LLM Chain<br/>Gemini + Parser"]
        LLM --> VAL["Merge & Enforce<br/>Scoring Rules"]
    end

    subgraph S3["3. Routing & HubSpot Sync"]
        VAL --> SW{"Route by Tier"}
        SW -- "HOT (>=75)" --> H1["Upsert Contact"] --> D1["Create Deal<br/>(qualifiedtobuy)"]
        SW -- "WARM (45-74)" --> H2["Upsert Contact"] --> D2["Create Deal<br/>(appointmentscheduled)"]
        SW -- "LOW (15-44)" --> H3["Upsert Contact only"]
        SW -- "DISQUALIFIED (<15)" --> SKIP["Skip CRM"]
    end

    subgraph S4["4. Sales Alerts"]
        D1 --> BLK["Build Slack<br/>Lead Card"]
        D2 --> BLK
        BLK --> SL["Slack Block Kit<br/>+ HubSpot link"]
    end

    ERR["workflow_error_handler.json<br/>Error Trigger -> Slack #ops-alerts"] -. "Error Workflow" .-> S2
```

## What's Included

| File | Purpose |
| :--- | :--- |
| `workflow_lead_qualification.json` | Main workflow (intake, safe enrichment, Gemini scoring, deterministic rules, HubSpot sync, Slack Block Kit) |
| `workflow_error_handler.json` | Reusable error workflow posting Block Kit failure alerts to Slack `#ops-alerts` |
| `test_payloads.json` | 5 test payloads covering `HOT`, `WARM`, `LOW`, `DISQUALIFIED` (with prompt-injection attempt), and duplicate email upsert |

## Design Notes & Gotchas

- **Basic SSRF guard before HTTP enrichment:** `Normalize Lead & Check Domain` skips free email providers (`gmail.com`, `outlook.com`, etc.) and blocks non-HTTP(S) schemes, `localhost`, `.local`/`.internal`, and private IP ranges (`10.x`, `127.x`, `169.254.x`, `172.16-31.x`, `192.168.x`) before `Fetch Company Website` runs.
- **Graceful enrichment fallback:** `Fetch Company Website` uses `timeout: 10000`, `neverError: true`, and `onError: "continueRegularOutput"`. If a site is down, blocks scrapers, or times out, scoring falls back cleanly to form data only instead of killing the lead.
- **Deterministic guardrails on top of LLM scoring:** `Merge & Enforce Scoring Rules` re-attaches form fields (since `chainLlm` replaces `$json`), clamps `score` to `0-100`, caps personal-email leads below `HOT` without an explicit budget, forces `is_spam` to `<= 10`, and aligns `tier` strictly to the numeric score band (`75+` / `45-74` / `15-44` / `<15`).
- **Keeping HubSpot clean:** Contacts use `operation: "upsert"` (deduplicated by email), `LOW` leads create a contact without cluttering the deal pipeline, and `DISQUALIFIED`/spam leads never touch HubSpot at all.
- **Safe Slack Block Kit JSON:** `Build Slack Lead Card` builds the full `{ "blocks": [...] }` wrapper via `JSON.stringify`, escapes `&`, `<`, `>` for `mrkdwn`, and truncates strings to Slack's limits — avoiding `invalid_blocks` errors on quotes or newlines inside lead messages.
- **Easy provider swap:** Replace `Google Gemini Chat Model` with `OpenAI Chat Model` on the same `ai_languageModel` input if you prefer OpenAI. Both workflows work with n8n `v2.x`.

## Setup (Self-Hosted Docker n8n)

### 1. Free Test Credentials
- **Google Gemini:** create a free API key in [Google AI Studio](https://aistudio.google.com/) and add it to n8n as **Google Gemini (PaLM) API**.
- **HubSpot (free CRM account):** create a **Service Key** (*Development -> Keys -> Service Keys*, or *Integrations -> Private Apps* on legacy portals) with scopes:
  - `crm.objects.contacts.read` & `crm.objects.contacts.write`
  - `crm.objects.deals.read` & `crm.objects.deals.write`
  In n8n 2.x choose **Authentication: `Service Key`** (stored internally as `appToken`). Note your numeric **Portal ID** from the HubSpot URL (`app.hubspot.com/contacts/<PORTAL_ID>/...`) — it goes in **`Build Slack Lead Card`**, not in the Deal Stage field.
- **Slack (free workspace):** create an app at [api.slack.com/apps](https://api.slack.com/apps) with bot scope `chat:write`, install it to your workspace, invite the bot to your sales and ops channels (`/invite @your-bot`), copy the **Bot User OAuth Token** into n8n, and grab the channel IDs (e.g. `C0123456789`).

### 2. Import & Configure
1. Import `workflow_error_handler.json`, attach your Slack credential, and replace `YOUR_SLACK_OPS_CHANNEL_ID`.
2. Import `workflow_lead_qualification.json`, attach Gemini, HubSpot, and Slack credentials.
3. Replace `YOUR_HUBSPOT_PORTAL_ID` inside **`Build Slack Lead Card`** and `YOUR_SLACK_CHANNEL_ID` inside **`Slack: Post Lead Alert`**.
4. Open **Workflow Settings -> Error Workflow** and select `Global Error Handler - Slack Ops`.
5. Save and **Publish** / activate both workflows.

### 3. Testing
Send any `payload` from `test_payloads.json` to `/webhook/lead-intake`:

```bash
curl -X POST "https://your-n8n-domain.com/webhook/lead-intake" \
  -H "Content-Type: application/json" \
  -d '{
    "full_name": "Martin Novak",
    "email": "m.novak@oakridge-freight.com",
    "job_title": "Head of Operations",
    "company": "Oakridge Freight",
    "company_size": "85 employees",
    "website": "https://oakridge-freight.com",
    "budget": "$12,000 - $18,000",
    "timeline": "Within 2 weeks",
    "message": "Processing ~400 exception emails a day manually; want automated triage and HubSpot sync."
  }'
```

| Test Case | Expected Tier | HubSpot | Slack |
| :--- | :--- | :--- | :--- |
| `hot_b2b_enterprise` | `HOT` | Upsert contact + Deal (`qualifiedtobuy`) | Block Kit card + deal button |
| `warm_mid_market` | `WARM` | Upsert contact + Deal (`appointmentscheduled`) | Block Kit card + deal button |
| `low_personal_email` | `LOW` | Upsert contact only (no deal) | None |
| `disqualified_seo_spam` | `DISQUALIFIED` | Skipped | None |
| `duplicate_hot_lead_upsert` | `HOT` | Updates existing contact (no duplicate) | Block Kit card + deal button |

*(Note: test domains like `oakridge-freight.com` don't need to resolve — the workflow gracefully falls back to `fallback_form_only`. Pass a real public site URL to see live HTML enrichment.)*

## Sample Output (Live Slack Card from `hot_b2b_enterprise`)

```text
[HOT LEAD] Oakridge Freight (95/100)
Contact: Martin Novak
Email: m.novak@oakridge-freight.com
Title: Head of Operations
Size / Budget: 85 employees | $12,000 - $18,000
Timeline: Within 2 weeks
Est. Value: $15,000
Why HOT: The lead is a decision-maker with a clear operational pain point, defined budget, and an urgent implementation timeline.
Company context: Oakridge Freight is a logistics company managing high-volume shipment exceptions and carrier invoicing.
Suggested outreach: I'd love to show you how we can automate your shipment exception triage and HubSpot syncing to clear your backlog before the Q1 volume ramp.
```
