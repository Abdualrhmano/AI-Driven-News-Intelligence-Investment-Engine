# AI-Driven News Intelligence & Investment Workflow

An n8n workflow export for monitoring news, generating AI-assisted analysis, recording results in Google Sheets, and sending notifications through Telegram.

## Workflow concept

The checked-in workflow is built around these stages:

1. A schedule trigger starts a news-monitoring run.
2. An HTTP Request node retrieves articles from a news provider.
3. An AI Agent uses a configured Gemini model to prepare an analysis and a structured investment-related signal.
4. Results are appended to a Google Sheets destination.
5. A Telegram node sends a notification.

The workflow JSON is an automation definition, not a standalone Python or Node.js application. It requires a working n8n instance and separately provisioned provider credentials.

## Import and configure

1. Start a compatible n8n instance.
2. Import the workflow file `My workflow.json`.
3. Configure NewsAPI, Gemini, Google Sheets, and Telegram credentials using n8n's credential manager.
4. Select your own spreadsheet destination and notification chat from your private environment.
5. Review the workflow schedule, query scope, output mapping, and notification content.
6. Test with a private spreadsheet and test chat before enabling scheduled execution.

Example CLI import:

```bash
n8n import:workflow --input="My workflow.json"
n8n start
```

## Data and decision safeguards

- AI-generated news analysis and investment signals may be incomplete, outdated, or incorrect. They are not financial advice and must not be used as an autonomous trading instruction.
- Verify every article against its original source and preserve the source URL and publication timestamp.
- Add human review, confidence calibration, duplicate detection, audit history, and a stale-news check before relying on outputs.
- Respect the licensing, rate limits, and terms of the news provider and each destination platform.

## Credential hygiene

Workflow exports may include spreadsheet identifiers, chat identifiers, endpoint URLs, or credential references. Keep exported identifiers private when they reveal account destinations. Never commit API keys or tokens. Store credentials in n8n, use least-privilege accounts, rotate exposed credentials, and review the JSON before sharing it.

## Project status

This repository contains a workflow export and a Dockerfile, not a verified hosted service. No end-to-end production operation, provider authorization, financial performance, or investment accuracy is claimed.

## License

No license file is currently present.