# Stripe failed invoice payment alert

n8n workflow template: [`stripe-failed-invoice-alert.json`](stripe-failed-invoice-alert.json)

**Setup guide:** [n8n Stripe Integration: Connect Stripe, Catch Payments, Automate the Rest](https://autopilotever.com/n8n-stripe-integration/)

## Nodes used

- `gmail`
- `set`
- `slack`
- `stripeTrigger`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
