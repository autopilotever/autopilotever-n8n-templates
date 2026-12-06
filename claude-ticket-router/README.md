# Claude ticket router: classify with the Anthropic node and route

n8n workflow template: [`claude-ticket-router.json`](claude-ticket-router.json)

**Setup guide:** [n8n Claude: Three Ways to Connect Claude to Your Workflows](https://autopilotever.com/n8n-claude/)

## Nodes used

- `anthropic`
- `code`
- `respondToWebhook`
- `set`
- `stickyNote`
- `switch`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
