# Wait node: call an API with a pause between requests

n8n workflow template: [`wait-node-polite-api-loop.json`](wait-node-polite-api-loop.json)

**Setup guide:** [n8n Wait Node: Pause a Workflow and Resume It on Cue](https://autopilotever.com/n8n-wait-node/)

## Nodes used

- `code`
- `httpRequest`
- `manualTrigger`
- `splitInBatches`
- `wait`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
