# Construction bid invite intake: PDF to bid board with AI

n8n workflow template: [`construction-bid-invite-intake.json`](construction-bid-invite-intake.json)

**Setup guide:** [How to Automate Construction Bidding With AI (and Keep Pricing Human)](https://autopilotever.com/how-to-automate-construction-bidding-with-ai/)

## Nodes used

- `code`
- `extractFromFile`
- `gmailTrigger`
- `googleSheets`
- `if`
- `informationExtractor`
- `lmChatOpenAi`
- `noOp`
- `slack`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
