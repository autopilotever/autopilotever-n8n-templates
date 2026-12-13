# Check and clean webhook text with guardrails (no AI model)

n8n workflow template: [`guardrails-webhook-text-check.json`](guardrails-webhook-text-check.json)

**Setup guide:** [n8n Guardrails: Check What Goes Into and Out of Your AI Agent](https://autopilotever.com/n8n-guardrails/)

## Nodes used

- `code`
- `guardrails`
- `respondToWebhook`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
