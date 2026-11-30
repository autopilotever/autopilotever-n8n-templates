# AI voice agent calls to Google Sheets with agent alert

n8n workflow template: [`retell-call-to-sheets-alert.json`](retell-call-to-sheets-alert.json)

**Setup guide:** [AI Voice Agent for Real Estate: The Rules, the Real Costs and an n8n Call Log](https://autopilotever.com/ai-voice-agent-for-real-estate/)

## Nodes used

- `googleSheets`
- `if`
- `noOp`
- `removeDuplicates`
- `set`
- `slack`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
