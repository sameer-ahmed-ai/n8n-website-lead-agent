# n8n Website Lead Agent

An **n8n automation** that handles website leads for
[Sameer AI Agents Agency](https://sameer-ai-agency.vercel.app) from start to finish —
no lead waits for a manual reply.

![Website Lead Agent workflow](screenshots/n8n-workflow.png)

## What it does

When a visitor submits the website contact form (or gives their details to the
website chatbot), the agent:

1. **Scores the lead** as HOT / WARM / COLD based on the selected plan and details
2. **Saves the lead** to a Google Sheet (name, email, phone, service, plan, message,
   score, quality, source and the exact reply sent)
3. **Emails the client** a personalised auto-reply with their name, service and plan,
   inviting them to a free consultation
4. **Alerts me instantly** by email with the full lead details and the reply that was sent

## Workflow

`website-lead-agent-workflow.json` — import this file into n8n.

Nodes: Webhook → Lead scoring (Code) → HOT check → Google Sheets append →
client-email check → Gmail auto-reply to client + Gmail alert to owner.

## Setup

1. In n8n, import `website-lead-agent-workflow.json`
2. Connect your own **Google Sheets** and **Gmail** credentials in n8n
3. Create a Google Sheet with a `Leads` tab and these headers in row 1:
   `receivedAt, name, email, phone, service, plan, message, score, quality, nextStep, source, replyText`
4. In the Google Sheets node, replace `YOUR_GOOGLE_SHEET_ID` with your sheet ID
5. In the alert email node, replace `your-email@example.com` with your email
6. Publish the workflow and point your website form to the production webhook
   (`/webhook/website-lead`)

> Note: the workflow in this repo is a sanitised copy — personal IDs and emails
> are replaced with placeholders. Connect your own accounts before publishing.

## Docs

- [Lead reply templates](docs/lead-reply-templates.md) — ready replies for HOT/WARM/COLD leads
- [First lead playbook](docs/first-lead-playbook.md) — what to do in the first 15 minutes after a lead arrives

## Author

**Sameer Ahmed** — [LinkedIn](https://www.linkedin.com/in/sameer-ahmed-75111a359/) ·
[Agency website](https://sameer-ai-agency.vercel.app)
