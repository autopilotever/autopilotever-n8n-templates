# Chatbot lead capture with a checked email before saving

n8n workflow template: [`chatbot-lead-capture-checked.json`](chatbot-lead-capture-checked.json)

**Setup guide:** [n8n Chatbot: Build a Website Bot That Answers Questions and Captures Leads](https://autopilotever.com/n8n-chatbot/)

## Nodes used

- `agent`
- `chat`
- `chatTrigger`
- `googleSheets`
- `if`
- `lmChatOpenAi`
- `memoryBufferWindow`
- `outputParserStructured`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
