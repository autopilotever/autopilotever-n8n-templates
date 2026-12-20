# n8n tools for a Copilot Studio agent (MCP server)

n8n workflow template: [`copilot-studio-mcp-tools.json`](copilot-studio-mcp-tools.json)

**Setup guide:** [Microsoft Copilot Studio vs n8n: Credits, Costs and Using Both](https://autopilotever.com/microsoft-copilot-studio-vs-n8n/)

## Nodes used

- `mcpTrigger`
- `microsoftExcelTool`
- `microsoftOutlookTool`
- `microsoftToDoTool`
- `stickyNote`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
