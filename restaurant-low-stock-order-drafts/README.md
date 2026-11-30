# Restaurant: weekday low-stock check, supplier order drafts in Gmail, Slack summary

n8n workflow template: [`restaurant-low-stock-order-drafts.json`](restaurant-low-stock-order-drafts.json)

**Setup guide:** [AI Automation Restaurant Inventory Management: Stock Sheet to Supplier Orders](https://autopilotever.com/ai-automation-restaurant-inventory-management/)

## Nodes used

- `code`
- `gmail`
- `googleSheets`
- `scheduleTrigger`
- `set`
- `slack`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
