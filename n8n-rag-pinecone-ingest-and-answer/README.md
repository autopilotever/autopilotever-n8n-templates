# RAG: ingest a price list and answer chat questions (Pinecone)

n8n workflow template: [`n8n-rag-pinecone-ingest-and-answer.json`](n8n-rag-pinecone-ingest-and-answer.json)

**Setup guide:** [n8n RAG: Answer Customer Questions From Your Own Documents](https://autopilotever.com/n8n-rag/)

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
- `vectorStorePinecone`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
