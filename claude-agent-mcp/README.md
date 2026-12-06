# Claude AI agent with an MCP tool (Anthropic Chat Model)

n8n workflow template: [`claude-agent-mcp.json`](claude-agent-mcp.json)

**Setup guide:** [n8n Claude: Three Ways to Connect Claude to Your Workflows](https://autopilotever.com/n8n-claude/)

## Nodes used

- `agent`
- `chatTrigger`
- `lmChatAnthropic`
- `mcpClientTool`
- `memoryBufferWindow`
- `stickyNote`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
