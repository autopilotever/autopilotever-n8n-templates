# Travel agency: chase suppliers for unconfirmed bookings, then alert the advisor

n8n workflow template: [`supplier-confirmation-chaser.json`](supplier-confirmation-chaser.json)

**Setup guide:** [Travel Agency Automation: 3 Back-Office Workflows for Small Agencies](https://autopilotever.com/travel-agency-automation/)

## Nodes used

- `filter`
- `gmail`
- `googleSheets`
- `if`
- `scheduleTrigger`
- `set`
- `stickyNote`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
