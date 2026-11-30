# Shopify: AI triage of new orders, Slack alert for orders that need a look

n8n workflow template: [`shopify-order-exception-triage.json`](shopify-order-exception-triage.json)

**Setup guide:** [AI Automation for Shopify Store Operations: 5 Workflows, Who Does What and What It Costs](https://autopilotever.com/ai-automation-for-shopify-store-operations/)

## Nodes used

- `chainLlm`
- `googleSheets`
- `if`
- `lmChatOpenAi`
- `outputParserStructured`
- `set`
- `shopifyTrigger`
- `slack`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
