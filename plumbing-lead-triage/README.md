# Plumbing lead triage (emergency vs routine)

n8n workflow template: [`plumbing-lead-triage.json`](plumbing-lead-triage.json)

**Setup guide:** [AI for Plumbers: Buy the Phone Answering, Build the Follow-Up](https://autopilotever.com/ai-for-plumbers/)

## Nodes used

- `chainLlm`
- `gmail`
- `googleSheets`
- `if`
- `lmChatOpenAi`
- `outputParserStructured`
- `set`
- `stickyNote`
- `twilio`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
