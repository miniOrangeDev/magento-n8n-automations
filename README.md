# Magento n8n Automations

Ready-to-import [n8n](https://n8n.io) workflows for Magento 2 / Adobe Commerce store owners, built on the **miniOrange MCP Server for Magento**.

| Workflow | What it does | Runs | Needs |
|---|---|---|---|
| [🛡️ Fraud & order risk screening](docs/fraud-order-risk.md) | Scores every open order for fraud signals; an AI analyst gives HOLD / REVIEW / APPROVE / EXPEDITE with guardrails (unpaid orders are never cleared to ship). Optional Jira tasks. | On demand (manual / webhook) | miniOrange MCP, OpenAI-compatible LLM |
| [🛠️ Error log triage](docs/error-log-triage.md) | Watches `exception.log` and `system.log`, detects new error types and spikes, AI explains root cause and fix, alerts Slack and opens one Jira bug per error type. | Every 10 min | Read access to Magento `var/log`, OpenAI-compatible LLM, Slack (optional Jira) |
| [📊 Daily store report](docs/daily-store-report.md) | Morning briefing: **paid** revenue vs same weekday last week, 7-day trend, stock cover, late paid orders vs unpaid orders, AI insights with a fact-check, Slack summary and HTML report. | Daily 08:00 | miniOrange MCP, OpenAI-compatible LLM (optional Slack, Jira) |

## Design principles

- **Rules decide, AI explains.** Scores, severities, revenue figures and health scores are computed in code. The AI adds explanations and recommendations, and code-level guardrails override unsafe AI output.
- **No false all-clears.** If store data or logs can't be read, the report says so (and returns HTTP 502) instead of showing "everything is fine".
- **Read-only by default.** No workflow changes orders, stock or configuration in Magento.
- **Secrets in n8n credentials only.** Nothing sensitive is stored in workflow parameters.

## Quick start

1. In n8n: **Workflows → Import from File** and pick a JSON file from [`workflows/`](workflows/).
2. Follow the yellow **overview sticky note** in the workflow (also in the matching guide in [`docs/`](docs/)).
3. Create the credentials it asks for and fill in the **⚙️ Config** node.
4. Run it once manually, check the output, then activate it.

Tested on **n8n 2.47.7** (self-hosted).

## Requirements

- Magento 2.4.x / Adobe Commerce with the **miniOrange MCP Server for Magento** extension (fraud and daily report workflows). The MCP agent for your token must be allowed to call the tools listed in each guide.
- An OpenAI API key or any OpenAI-compatible chat endpoint (e.g. a self-hosted model). The defaults use `gpt-4o-mini`.
- Self-hosted n8n with the Magento log folder mounted (error triage only).

## Repository layout

```
workflows/   n8n workflow JSON files (import these)
docs/        setup guide per workflow
samples/     sample Magento exception.log for the triage demo mode
```

## Support

Questions and feature requests: open an issue in this repository or contact miniOrange support.

## License

[Apache License 2.0](LICENSE)
