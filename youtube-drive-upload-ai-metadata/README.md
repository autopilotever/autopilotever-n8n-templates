# Drive to YouTube with AI metadata and approval

n8n workflow template: [`youtube-drive-upload-ai-metadata.json`](youtube-drive-upload-ai-metadata.json)

**Setup guide:** [n8n YouTube Automation: AI Titles, Slack Approval and Scheduled Uploads](https://autopilotever.com/n8n-youtube-automation/)

## Nodes used

- `chainLlm`
- `code`
- `googleDrive`
- `googleDriveTrigger`
- `googleSheets`
- `if`
- `lmChatOpenAi`
- `outputParserStructured`
- `set`
- `slack`
- `stickyNote`
- `youTube`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
