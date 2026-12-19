# AI Lead Enrichment Workflow (n8n)

An n8n workflow that takes a new lead from a web form, validates the email, enriches the lead with company data, scores it, and routes it to the right follow-up path.

## The problem
Sales teams spend a lot of time checking and researching every new lead by hand. Fake emails, missing company details, and slow follow-up cost them good leads.

## What it does
1. A visitor submits the contact form.
2. The workflow checks that the email is valid and not from a throwaway domain.
3. Invalid leads are logged as "discarded" in Google Sheets.
4. Valid leads are checked with an email verification service and enriched with company data.
5. The workflow calculates a lead score and labels the lead High, Medium, or Low value.
6. High-value leads trigger a Slack alert to the account executive.
7. Medium-value leads need approval by email before the next step.
8. Low-value leads are logged for later.

## Flow diagram
Form -> Email check -> Email verification -> Company enrichment -> Lead score -> Route by value -> Slack / Gmail approval / Google Sheets

![Workflow canvas](screenshots/workflow-canva.png)

## Tools and nodes used
- Form Trigger
- If and Switch
- HTTP Request (company enrichment API)
- Merge
- Code (lead type)
- Google Sheets, Google Docs, Google Drive
- Airtable
- Slack
- Gmail

## How to import and run
1. Open n8n and create a new workflow.
2. Click the three-dot menu and choose **Import from File**.
3. Select `workflow.json`.
4. Install the community node `n8n-nodes-reoon-email-verifier-aim`.
5. Connect your own credentials for Google, Airtable, Slack, Gmail, and the email verifier.
6. Replace `YOUR-API-KEY` in the HTTP Request node with your own enrichment API key.
7. Reselect your own Google Sheet, Airtable base, Slack channel, and Drive folder.
8. Use `sample-input.json` to test the form.

## Limitations
- English-language leads only.
- Medium-value leads need a human to approve.
- No automatic retry if an API fails.
- Works only with the services listed above.

## Future improvements
- Add duplicate-lead detection.
- Add error alerts to Slack.
- Add automated tests for the lead-scoring rules.

# AI Automation & Agent Portfolio
I build practical AI automations with n8n, APIs and LLMs.

## Projects
1. [AI Lead Enrichment Workflow](01-lead-enrichment) - validates, enriches, scores and routes new leads.

## Skills
n8n, webhooks, REST APIs, LLM integration, Google Workspace, Slack

## Contact
- Email: jahanvikhatri@gmail.com  

## Sample Data & Test Disclaimer
This workflow was tested and demonstrated using public firmographic information for **Infosys Ltd.** (domain, employee range, industry) alongside synthetic test inputs (e.g., test contact names and placeholder email addresses).

- No private, proprietary, or actual customer data was collected, stored, or processed.
- All live API keys, OAuth credentials, and private webhook endpoints have been sanitized with placeholders.

## Demo
[Watch the 2-minute demo](screenshots/workflow-video1.mp4)

## Note
This repository contains no real credentials or customer data. All keys and IDs are placeholders.
