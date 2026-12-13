# Support chat agent with input and output guardrails

n8n workflow template: [`guardrails-chat-agent.json`](guardrails-chat-agent.json)

**Setup guide:** [n8n Guardrails: Check What Goes Into and Out of Your AI Agent](https://autopilotever.com/n8n-guardrails/)

## Nodes used

- `agent`
- `chatTrigger`
- `dataTable`
- `guardrails`
- `lmChatOpenAi`
- `memoryBufferWindow`
- `set`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
