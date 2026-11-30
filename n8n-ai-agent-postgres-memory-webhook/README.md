# AI agent memory: webhook agent with Postgres Chat Memory per user

n8n workflow template: [`n8n-ai-agent-postgres-memory-webhook.json`](n8n-ai-agent-postgres-memory-webhook.json)

**Setup guide:** [n8n AI Agent Memory: Simple Memory, Postgres, Redis and Session IDs](https://autopilotever.com/n8n-ai-agent-memory/)

## Nodes used

- `agent`
- `lmChatOpenAi`
- `memoryManager`
- `memoryPostgresChat`
- `respondToWebhook`
- `set`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
