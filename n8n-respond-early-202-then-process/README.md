# Respond to Webhook: reply 202 right away, then run the slow steps

n8n workflow template: [`n8n-respond-early-202-then-process.json`](n8n-respond-early-202-then-process.json)

**Setup guide:** [n8n Respond to Webhook Node: Send the Reply You Want, When You Want](https://autopilotever.com/n8n-respond-to-webhook-node/)

## Nodes used

- `respondToWebhook`
- `set`
- `slack`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
