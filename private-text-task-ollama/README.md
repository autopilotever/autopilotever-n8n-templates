# Private text task with Ollama: summarize and tag a note locally

n8n workflow template: [`private-text-task-ollama.json`](private-text-task-ollama.json)

**Setup guide:** [n8n Ollama Node: Pick the Right One and Run a Local AI Agent](https://autopilotever.com/n8n-ollama-node/)

## Nodes used

- `chainLlm`
- `lmChatOllama`
- `manualTrigger`
- `set`
- `stickyNote`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
