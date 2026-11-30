# Restaurant: read supplier invoice PDFs with AI, approve in Slack, log deliveries

n8n workflow template: [`restaurant-invoice-to-deliveries-log.json`](restaurant-invoice-to-deliveries-log.json)

**Setup guide:** [AI Automation Restaurant Inventory Management: Stock Sheet to Supplier Orders](https://autopilotever.com/ai-automation-restaurant-inventory-management/)

## Nodes used

- `code`
- `extractFromFile`
- `gmailTrigger`
- `googleSheets`
- `if`
- `informationExtractor`
- `lmChatOpenAi`
- `noOp`
- `slack`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
