# PDF to text with an OCR fallback

n8n workflow template: [`pdf-to-text-with-ocr-fallback.json`](pdf-to-text-with-ocr-fallback.json)

**Setup guide:** [n8n Extract Text From PDF: Read the Text Layer First, OCR Only the Scans](https://autopilotever.com/n8n-extract-text-from-pdf/)

## Nodes used

- `extractFromFile`
- `formTrigger`
- `if`
- `mistralAi`
- `set`

## How to use

1. In n8n, create a new workflow and choose **Import from File**.
2. Add your own credentials and replace any placeholder values. No credentials are included.
3. Read the setup guide linked above, then test with sample data before you publish the workflow.
