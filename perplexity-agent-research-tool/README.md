# Chat agent with Perplexity web search tool

n8n workflow template: [`perplexity-agent-research-tool.json`](perplexity-agent-research-tool.json)

**Setup guide:** [n8n Perplexity Node: Live Web Research With Sources (2026 Setup)](https://autopilotever.com/n8n-perplexity-node/)

## Nodes used

- `agent`
- `chatTrigger`
- `lmChatOpenAi`
- `memoryBufferWindow`
- `perplexityTool`
- `stickyNote`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
