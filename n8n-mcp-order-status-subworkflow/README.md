# MCP sub-workflow: order status by order ID

n8n workflow template: [`n8n-mcp-order-status-subworkflow.json`](n8n-mcp-order-status-subworkflow.json)

**Setup guide:** [n8n MCP Server Trigger: Let Claude Use Your n8n Workflows as Tools](https://autopilotever.com/n8n-mcp-server-trigger/)

## Nodes used

- `executeWorkflowTrigger`
- `googleSheets`
- `set`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
