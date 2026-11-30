# AI agent with memory, guardrails and an order status tool

n8n workflow template: [`ai-agent-memory-guardrails.json`](ai-agent-memory-guardrails.json)

**Setup guide:** [OpenAI Agent Kit vs n8n: What to Use Now That Agent Builder Is Closing](https://autopilotever.com/openai-agent-kit-vs-n8n/)

## Nodes used

- `agent`
- `chat`
- `chatTrigger`
- `guardrails`
- `lmChatOpenAi`
- `memoryBufferWindow`
- `toolHttpRequest`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
