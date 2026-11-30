# Outlook AI email triage: category, draft reply, mark as handled

n8n workflow template: [`outlook-ai-email-triage.json`](outlook-ai-email-triage.json)

**Setup guide:** [n8n Outlook Integration: Build an AI Email Agent for Your Inbox](https://autopilotever.com/n8n-outlook-integration/)

## Nodes used

- `agent`
- `if`
- `lmChatOpenAi`
- `microsoftOutlook`
- `microsoftOutlookTrigger`
- `outputParserStructured`
- `set`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
