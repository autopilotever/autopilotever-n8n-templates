# Telegram AI assistant bot with memory

n8n workflow template: [`telegram-ai-assistant-bot.json`](telegram-ai-assistant-bot.json)

**Setup guide:** [How to Build an n8n Telegram Bot (AI Assistant + Command Bot)](https://autopilotever.com/n8n-telegram-bot/)

## Nodes used

- `agent`
- `if`
- `lmChatOpenAi`
- `memoryBufferWindow`
- `telegram`
- `telegramTrigger`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
