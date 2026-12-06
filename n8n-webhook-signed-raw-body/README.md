# Signed webhook with Raw Body (HMAC)

n8n workflow template: [`n8n-webhook-signed-raw-body.json`](n8n-webhook-signed-raw-body.json)

**Setup guide:** [n8n Webhook Node: Take In Requests Safely and Fix Silent Webhooks](https://autopilotever.com/n8n-webhook-node/)

## Nodes used

- `crypto`
- `if`
- `respondToWebhook`
- `set`
- `stickyNote`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
