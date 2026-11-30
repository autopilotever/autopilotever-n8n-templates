# WhatsApp AI chatbot with memory

n8n workflow template: [`whatsapp-ai-chatbot.json`](whatsapp-ai-chatbot.json)

**Setup guide:** [n8n WhatsApp Integration: Connect the Cloud API and Build a Bot](https://autopilotever.com/n8n-whatsapp-integration/)

## Nodes used

- `agent`
- `if`
- `lmChatOpenAi`
- `memoryBufferWindow`
- `whatsApp`
- `whatsAppTrigger`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
