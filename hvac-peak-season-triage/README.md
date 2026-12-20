# HVAC peak-season service triage

n8n workflow template: [`hvac-peak-season-triage.json`](hvac-peak-season-triage.json)

**Setup guide:** [AI for HVAC Companies: Fill the Slow Months, Sort the Heat Wave](https://autopilotever.com/ai-for-hvac-companies/)

## Nodes used

- `chainLlm`
- `gmail`
- `googleSheets`
- `if`
- `lmChatOpenAi`
- `outputParserStructured`
- `set`
- `stickyNote`
- `switch`
- `twilio`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
