# AI chat agent with document lookup and human approval (Flowise style, in n8n)

n8n workflow template: [`n8n-ai-chat-agent-docs-and-approval.json`](n8n-ai-chat-agent-docs-and-approval.json)

**Setup guide:** [Flowise vs n8n: What to Build On Now That Flowise Is Sunsetting](https://autopilotever.com/flowise-vs-n8n/)

## Nodes used

- `agent`
- `chatTrigger`
- `documentDefaultDataLoader`
- `embeddingsOpenAi`
- `gmailTool`
- `lmChatOpenAi`
- `manualTrigger`
- `memoryBufferWindow`
- `set`
- `slackHitlTool`
- `textSplitterRecursiveCharacterTextSplitter`
- `vectorStoreInMemory`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
