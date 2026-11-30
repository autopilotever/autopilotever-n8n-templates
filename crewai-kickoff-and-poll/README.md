# Run a CrewAI crew from n8n: kickoff, poll the status, use the result

n8n workflow template: [`crewai-kickoff-and-poll.json`](crewai-kickoff-and-poll.json)

**Setup guide:** [n8n vs CrewAI: Which One Should Run Your AI Agents?](https://autopilotever.com/n8n-vs-crewai/)

## Nodes used

- `httpRequest`
- `if`
- `set`
- `slack`
- `switch`
- `wait`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
