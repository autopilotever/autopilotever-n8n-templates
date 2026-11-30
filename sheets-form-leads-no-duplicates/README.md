# Website form leads to Google Sheets without duplicates

n8n workflow template: [`sheets-form-leads-no-duplicates.json`](sheets-form-leads-no-duplicates.json)

**Setup guide:** [n8n Google Sheets Integration: Connect, Append Without Duplicates, Trigger on New Rows](https://autopilotever.com/n8n-google-sheets-integration/)

Also used in: <https://autopilotever.com/make-com-vs-n8n/>, <https://autopilotever.com/make-vs-zapier/>

## Nodes used

- `googleSheets`
- `set`
- `slack`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
