# Lead intake: AI qualify, log to Google Sheets, alert Slack on hot leads

n8n workflow template: [`lead-intake-ai-qualify.json`](lead-intake-ai-qualify.json)

**Setup guide:** [Gumloop vs n8n: Credits, Executions and Which One Fits Your Business](https://autopilotever.com/gumloop-vs-n8n/)

## Nodes used

- `chainLlm`
- `googleSheets`
- `if`
- `lmChatOpenAi`
- `outputParserStructured`
- `set`
- `slack`
- `stickyNote`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
