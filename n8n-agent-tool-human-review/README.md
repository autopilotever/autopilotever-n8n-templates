# Human in the loop: AI agent with a tool that needs approval

n8n workflow template: [`n8n-agent-tool-human-review.json`](n8n-agent-tool-human-review.json)

**Setup guide:** [n8n Human in the Loop: Make a Person Approve Before the AI Acts](https://autopilotever.com/n8n-human-in-the-loop/)

## Nodes used

- `agent`
- `chatTrigger`
- `gmailHitlTool`
- `googleSheetsTool`
- `lmChatOpenAi`
- `memoryBufferWindow`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
