# Salesforce lead intake without duplicates (search first)

n8n workflow template: [`salesforce-safe-lead-intake.json`](salesforce-safe-lead-intake.json)

**Setup guide:** [n8n Salesforce Integration: Lead Sync Without Duplicates and a Trigger That Tells the Truth](https://autopilotever.com/n8n-salesforce-integration/)

## Nodes used

- `code`
- `if`
- `noOp`
- `salesforce`
- `set`
- `slack`
- `switch`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
