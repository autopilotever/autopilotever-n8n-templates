# Property management: late rent reminders with Slack approval before the second notice

n8n workflow template: [`pm-rent-late-reminders.json`](pm-rent-late-reminders.json)

**Setup guide:** [Property Management Workflow Automation: Maintenance, Renewals and Late Rent in n8n](https://autopilotever.com/property-management-workflow-automation/)

## Nodes used

- `code`
- `gmail`
- `googleSheets`
- `if`
- `scheduleTrigger`
- `set`
- `slack`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
