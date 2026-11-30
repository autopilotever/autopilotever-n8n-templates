# OpenAI: classify sheet rows in small batches (rate limit safe)

n8n workflow template: [`openai-batch-classifier.json`](openai-batch-classifier.json)

**Setup guide:** [n8n OpenAI Integration: Key Setup, JSON Answers and 2 Free Templates](https://autopilotever.com/n8n-openai-integration/)

## Nodes used

- `googleSheets`
- `manualTrigger`
- `noOp`
- `openAi`
- `set`
- `splitInBatches`
- `wait`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
