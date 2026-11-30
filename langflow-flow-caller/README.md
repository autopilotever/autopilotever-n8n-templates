# Langflow Flow Caller: send a question to a Langflow flow and return the answer

n8n workflow template: [`langflow-flow-caller.json`](langflow-flow-caller.json)

**Setup guide:** [Langflow vs n8n: Which One Should a Small Business Use?](https://autopilotever.com/langflow-vs-n8n/)

## Nodes used

- `httpRequest`
- `if`
- `respondToWebhook`
- `set`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
