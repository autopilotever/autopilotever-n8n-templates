# Book a Google Calendar slot only if it is free

n8n workflow template: [`google-calendar-availability-booking.json`](google-calendar-availability-booking.json)

**Setup guide:** [n8n Google Calendar Integration: Connect, Trigger and Book Without Double Bookings](https://autopilotever.com/n8n-google-calendar-integration/)

## Nodes used

- `googleCalendar`
- `if`
- `respondToWebhook`
- `webhook`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
