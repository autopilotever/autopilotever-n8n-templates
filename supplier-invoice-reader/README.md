# Supplier invoice reader: form upload to Gemini Analyze Document to Google Sheets

n8n workflow template: [`supplier-invoice-reader.json`](supplier-invoice-reader.json)

**Setup guide:** [n8n Google Gemini Node: Free Key Limits, Hidden Defaults, Invoice Reader](https://autopilotever.com/n8n-google-gemini-node/)

## Nodes used

- `code`
- `formTrigger`
- `gmail`
- `googleGemini`
- `googleSheets`
- `if`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
