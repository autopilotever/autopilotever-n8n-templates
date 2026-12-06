# Node-RED handoff: MQTT sensor reading to Slack alert and Google Sheets log

n8n workflow template: [`mqtt-alert-follow-up.json`](mqtt-alert-follow-up.json)

**Setup guide:** [Node RED vs n8n: Device Flows, Business Workflows and When to Run Both](https://autopilotever.com/node-red-vs-n8n/)

## Nodes used

- `googleSheets`
- `if`
- `mqttTrigger`
- `set`
- `slack`
- `stickyNote`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
