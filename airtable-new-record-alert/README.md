# Airtable: Slack alert for every new record (polling trigger)

n8n workflow template: [`airtable-new-record-alert.json`](airtable-new-record-alert.json)

**Setup guide:** [n8n Airtable Integration: Token Setup, Upsert and 2 Free Templates](https://autopilotever.com/n8n-airtable-integration/)

## Nodes used

- `airtableTrigger`
- `set`
- `slack`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
