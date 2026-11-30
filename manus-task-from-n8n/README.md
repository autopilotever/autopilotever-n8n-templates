# Run a Manus AI task from n8n and email the result

n8n workflow template: [`manus-task-from-n8n.json`](manus-task-from-n8n.json)

**Setup guide:** [n8n vs Manus AI: When to Use a Workflow, an Agent, or Both](https://autopilotever.com/n8n-vs-manus-ai/)

## Nodes used

- `code`
- `gmail`
- `httpRequest`
- `if`
- `scheduleTrigger`
- `set`
- `wait`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
