# Shopify abandoned checkout email after 1 hour

n8n workflow template: [`shopify-abandoned-checkout-email.json`](shopify-abandoned-checkout-email.json)

**Setup guide:** [Abandoned Cart Email Automation: When to Send, When to Stop, Free n8n Template](https://autopilotever.com/abandoned-cart-email-automation/)

## Nodes used

- `code`
- `gmail`
- `if`
- `noOp`
- `removeDuplicates`
- `shopify`
- `shopifyTrigger`
- `wait`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
