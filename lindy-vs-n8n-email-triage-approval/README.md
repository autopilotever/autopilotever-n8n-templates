# AI email triage with Slack approval

n8n workflow template: [`lindy-vs-n8n-email-triage-approval.json`](lindy-vs-n8n-email-triage-approval.json)

**Setup guide:** [Lindy vs n8n: An AI Assistant or a Workflow You Own](https://autopilotever.com/lindy-vs-n8n/)

## Nodes used

- `chainLlm`
- `gmail`
- `gmailTrigger`
- `if`
- `lmChatOpenAi`
- `outputParserStructured`
- `slack`
- `stickyNote`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
