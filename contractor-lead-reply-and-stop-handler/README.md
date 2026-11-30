# Contractor leads: inbound text reply handler with STOP keywords

n8n workflow template: [`contractor-lead-reply-and-stop-handler.json`](contractor-lead-reply-and-stop-handler.json)

**Setup guide:** [Automated Lead Follow Up for Contractors: A 4-Touch Sequence That Knows When to Stop](https://autopilotever.com/automated-lead-follow-up-for-contractors/)

## Nodes used

- `googleSheets`
- `if`
- `set`
- `slack`
- `twilioTrigger`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
