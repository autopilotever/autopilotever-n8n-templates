# Gmail inbox triage with AI labels

n8n workflow template: [`email-inbox-triage-ai.json`](email-inbox-triage-ai.json)

**Setup guide:** [n8n Email Automation: Sort Your Inbox and Send Follow-Ups (2 Free Workflows)](https://autopilotever.com/n8n-email-automation/)

## Nodes used

- `gmail`
- `gmailTrigger`
- `lmChatOpenAi`
- `slack`
- `textClassifier`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
