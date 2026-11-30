# Social media queue: Google Sheets to LinkedIn, X and a Facebook Page with Slack approval

n8n workflow template: [`social-queue-linkedin-x-facebook.json`](social-queue-linkedin-x-facebook.json)

**Setup guide:** [n8n Social Media Automation: A Posting Queue With Approval](https://autopilotever.com/n8n-social-media-automation/)

## Nodes used

- `code`
- `facebookGraphApi`
- `googleSheets`
- `if`
- `limit`
- `linkedIn`
- `merge`
- `scheduleTrigger`
- `set`
- `slack`
- `twitter`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
