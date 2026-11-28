# Lead Enrichment & Routing Automation — n8n + Apollo.io + HubSpot

An n8n workflow that turns a plain web form into a fully automated, scored, and CRM-synced lead pipeline. A lead fills out a form → gets enriched with firmographic/person data from Apollo.io → gets scored 0-100 → is upserted into HubSpot → and the sales team gets notified in real time on Slack and WhatsApp, with optional personalized email outreach.

## What it does

1. **Capture** — a native n8n form collects name, email, company, budget, timeline, and requirements.
2. **Enrich** — the lead's email/company is matched against Apollo.io's People API to pull job title, seniority, company size, LinkedIn URL, and phone.
3. **Score** — a weighted 0-100 model grades the lead as **Hot / Warm / Cold**.
4. **Sync to CRM** — the contact is upserted into HubSpot by email (no duplicates), with custom score/grade/summary properties, plus a timeline note with the full context.
5. **Notify & follow up** — sales is pinged on **Slack** and **WhatsApp**; a personalized outreach email is sent automatically, but only if the lead opted in.

## Lead scoring model

| Signal | Max points |
|---|---|
| Budget | 30 |
| Timeline | 30 |
| Company size | 20 |
| Seniority | 15 |
| Buying-intent keywords | 5 |

- **Hot:** 70+ &nbsp;·&nbsp; **Warm:** 45–69 &nbsp;·&nbsp; **Cold:** below 45

Score, grade, and a generated summary are written back to HubSpot as filterable contact properties, and lifecycle stage is set accordingly (`salesqualifiedlead` / `marketingqualifiedlead` / `lead`) without overwriting an existing stage.

## Architecture

```
Form Trigger → Normalize Lead + Config → Apollo Enrich Person → Score + Prepare Lead
                                                                        │
                                              ┌─────────────┬──────────┼──────────────┐
                                              ▼             ▼          ▼              ▼
                                     HubSpot Upsert   HubSpot Note   Slack Alert   WhatsApp Alert
                                              │
                                              ▼
                                   (if opted in) Personalized Email
```

## Setup

1. Import [`workflows/lead-enrichment-workflow.json`](workflows/lead-enrichment-workflow.json) into n8n.
2. Open **Normalize Lead + Config** and replace the placeholder values in the `config` block (brand name, sales inbox, booking URL, Slack channel ID, WhatsApp phone number ID/recipient).
3. Attach credentials on the HTTP/notification nodes:
   - **Apollo** — Header Auth, header name `x-api-key`
   - **HubSpot** — Bearer token with contact + note read/write scopes
   - **SMTP**, **Slack**, **WhatsApp Business Cloud**
4. Run **Create HubSpot Lead Properties** once (manual trigger) to create the custom contact properties. Safe to re-run — existing properties are left unchanged.
5. Create/approve the WhatsApp utility template referenced in `whatsappTemplate`.
6. Submit a test lead, confirm the HubSpot contact + timeline note look right, then activate the workflow.

## Tech stack

n8n · Apollo.io People API · HubSpot CRM API · Slack API · WhatsApp Business Cloud API · SMTP

## Security

No API keys, tokens, or secrets are stored in this repository — credential references in the workflow JSON are placeholder IDs only. Configure real credentials directly in your n8n instance.

## License

MIT — see [LICENSE](LICENSE).
