# AI lead reply agent with Slack approval before every email

n8n workflow template: [`n8n-lead-reply-ai-agent.json`](n8n-lead-reply-ai-agent.json)

**Setup guide:** [n8n vs Make vs Zapier for AI Agents: What One Agent Run Really Costs](https://autopilotever.com/n8n-vs-make-vs-zapier-for-ai-agents/)

## Nodes used

- `agent`
- `formTrigger`
- `gmailTool`
- `googleSheets`
- `googleSheetsTool`
- `lmChatOpenAi`
- `memoryBufferWindow`
- `slackHitlTool`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
