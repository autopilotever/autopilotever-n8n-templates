# Salesforce lead status alert (Trigger + full record)

n8n workflow template: [`salesforce-lead-update-follow-up.json`](salesforce-lead-update-follow-up.json)

**Setup guide:** [n8n Salesforce Integration: Lead Sync Without Duplicates and a Trigger That Tells the Truth](https://autopilotever.com/n8n-salesforce-integration/)

## Nodes used

- `filter`
- `removeDuplicates`
- `salesforce`
- `salesforceTrigger`
- `slack`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
