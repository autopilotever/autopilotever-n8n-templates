# Website enquiry to a Dify workflow: Gmail draft on success, Slack alert on failure

n8n workflow template: [`enquiry-to-dify-triage.json`](enquiry-to-dify-triage.json)

**Setup guide:** [Dify vs n8n: Which One Should a Small Business Use?](https://autopilotever.com/dify-vs-n8n/)

## Nodes used

- `formTrigger`
- `gmail`
- `httpRequest`
- `if`
- `set`
- `slack`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
