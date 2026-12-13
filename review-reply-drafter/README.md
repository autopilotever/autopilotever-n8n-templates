# Customer review reply drafter: Gemini Message a Model with JSON output and a human check

n8n workflow template: [`review-reply-drafter.json`](review-reply-drafter.json)

**Setup guide:** [n8n Google Gemini Node: Free Key Limits, Hidden Defaults, Invoice Reader](https://autopilotever.com/n8n-google-gemini-node/)

## Nodes used

- `code`
- `googleGemini`
- `googleSheets`
- `if`
- `manualTrigger`
- `slack`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
