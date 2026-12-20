# HVAC plan renewals and tune-up reminders

n8n workflow template: [`hvac-renewal-tuneup-reminders.json`](hvac-renewal-tuneup-reminders.json)

**Setup guide:** [AI for HVAC Companies: Fill the Slow Months, Sort the Heat Wave](https://autopilotever.com/ai-for-hvac-companies/)

## Nodes used

- `chainLlm`
- `code`
- `gmail`
- `googleSheets`
- `lmChatOpenAi`
- `scheduleTrigger`
- `stickyNote`
- `switch`
- `twilio`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
