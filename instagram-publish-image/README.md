# Publish an image to Instagram (Graph API, container flow)

n8n workflow template: [`instagram-publish-image.json`](instagram-publish-image.json)

**Setup guide:** [n8n Instagram Node: Post Images and Catch Comments (2026 Guide)](https://autopilotever.com/n8n-instagram-node/)

## Nodes used

- `facebookGraphApi`
- `manualTrigger`
- `set`
- `stickyNote`
- `stopAndError`
- `switch`
- `wait`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
