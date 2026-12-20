# Refresh YouTube descriptions without wiping tags

n8n workflow template: [`youtube-refresh-metadata.json`](youtube-refresh-metadata.json)

**Setup guide:** [n8n YouTube Automation: AI Titles, Slack Approval and Scheduled Uploads](https://autopilotever.com/n8n-youtube-automation/)

## Nodes used

- `chainLlm`
- `code`
- `lmChatOpenAi`
- `manualTrigger`
- `set`
- `stickyNote`
- `youTube`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
