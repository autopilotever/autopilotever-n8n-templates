# AI lead qualification: form, extract, score, route

n8n workflow template: [`ai-lead-qualification-form.json`](ai-lead-qualification-form.json)

**Setup guide:** [AI Lead Qualification: Let the AI Read, Let Your Rubric Decide](https://autopilotever.com/ai-lead-qualification/)

## Nodes used

- `code`
- `formTrigger`
- `gmail`
- `googleSheets`
- `informationExtractor`
- `lmChatOpenAi`
- `noOp`
- `slack`
- `stickyNote`
- `switch`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
