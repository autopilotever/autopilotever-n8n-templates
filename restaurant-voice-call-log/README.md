# Restaurant voice agent: log calls to Google Sheets and alert the manager

n8n workflow template: [`restaurant-voice-call-log.json`](restaurant-voice-call-log.json)

**Setup guide:** [AI Voice Agent for Restaurants: What It Costs and an n8n Table Check](https://autopilotever.com/ai-voice-agent-for-restaurants/)

## Nodes used

- `googleSheets`
- `if`
- `noOp`
- `removeDuplicates`
- `set`
- `slack`
- `stickyNote`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
