# Request form to Jira issue with a Slack alert

n8n workflow template: [`jira-request-to-issue.json`](jira-request-to-issue.json)

**Setup guide:** [n8n Jira Integration: Turn Requests Into Clean Jira Issues and Alerts](https://autopilotever.com/n8n-jira-integration/)

## Nodes used

- `jira`
- `set`
- `slack`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
