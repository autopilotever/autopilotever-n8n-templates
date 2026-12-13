# Parameterised Postgres query

n8n workflow template: [`n8n-postgres-parameterised-query.json`](n8n-postgres-parameterised-query.json)

**Setup guide:** [n8n Postgres: Upserts You Can Rerun, Safe Queries and the SQLite Move](https://autopilotever.com/n8n-postgres/)

## Nodes used

- `if`
- `manualTrigger`
- `postgres`
- `set`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
