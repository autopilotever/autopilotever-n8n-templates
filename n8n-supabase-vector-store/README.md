# Supabase Vector Store: insert and answer

n8n workflow template: [`n8n-supabase-vector-store.json`](n8n-supabase-vector-store.json)

**Setup guide:** [n8n Supabase Node: Safe Row Updates, the Vector Store and the New Grants](https://autopilotever.com/n8n-supabase-node/)

## Nodes used

- `agent`
- `chatTrigger`
- `documentDefaultDataLoader`
- `embeddingsOpenAi`
- `lmChatOpenAi`
- `manualTrigger`
- `memoryBufferWindow`
- `set`
- `textSplitterRecursiveCharacterTextSplitter`
- `vectorStoreSupabase`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
