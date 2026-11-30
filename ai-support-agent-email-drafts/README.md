# AI customer support agent: Gmail to reply drafts

n8n workflow template: [`ai-support-agent-email-drafts.json`](ai-support-agent-email-drafts.json)

**Setup guide:** [Build an n8n Customer Support Agent That Drafts Replies for You](https://autopilotever.com/n8n-customer-support-agent/)

## Nodes used

- `agent`
- `gmail`
- `gmailTrigger`
- `googleSheetsTool`
- `if`
- `lmChatOpenAi`
- `outputParserStructured`
- `slack`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
