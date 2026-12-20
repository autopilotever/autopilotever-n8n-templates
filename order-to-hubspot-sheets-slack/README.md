# Order to HubSpot, Google Sheets and Slack

n8n workflow template: [`order-to-hubspot-sheets-slack.json`](order-to-hubspot-sheets-slack.json)

**Setup guide:** [n8n vs Workato: Tasks, Real Costs and Which One Fits a Small Team](https://autopilotever.com/n8n-vs-workato/)

## Nodes used

- `aggregate`
- `googleSheets`
- `hubspot`
- `if`
- `noOp`
- `set`
- `slack`
- `splitOut`
- `stickyNote`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
