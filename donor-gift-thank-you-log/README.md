# Donor gift: log to Sheets, send a thank-you, alert staff on major gifts

n8n workflow template: [`donor-gift-thank-you-log.json`](donor-gift-thank-you-log.json)

**Setup guide:** [AI Automation for Nonprofit Donor Management: A Small-Team Playbook](https://autopilotever.com/ai-automation-for-nonprofit-donor-management/)

## Nodes used

- `filter`
- `gmail`
- `googleSheets`
- `if`
- `removeDuplicates`
- `set`
- `slack`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
