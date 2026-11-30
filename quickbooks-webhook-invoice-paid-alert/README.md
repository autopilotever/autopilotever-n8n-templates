# QuickBooks Online webhook: Slack alert when an invoice is paid

n8n workflow template: [`quickbooks-webhook-invoice-paid-alert.json`](quickbooks-webhook-invoice-paid-alert.json)

**Setup guide:** [n8n QuickBooks Integration: Invoices, Reminders and Paid Alerts](https://autopilotever.com/n8n-quickbooks-integration/)

## Nodes used

- `if`
- `quickbooks`
- `slack`
- `splitOut`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
