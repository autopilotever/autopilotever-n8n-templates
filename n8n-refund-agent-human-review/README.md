# Refund agent with human review (Slack approval)

n8n workflow template: [`n8n-refund-agent-human-review.json`](n8n-refund-agent-human-review.json)

**Setup guide:** [LangGraph vs n8n: One Approval Agent Built in Both, Plus Real Costs](https://autopilotever.com/langgraph-vs-n8n/)

## Nodes used

- `agent`
- `chatTrigger`
- `googleSheetsTool`
- `httpRequestTool`
- `lmChatOpenAi`
- `memoryBufferWindow`
- `slackHitlTool`
- `stickyNote`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
