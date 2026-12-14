# Magento n8n Automations

Ready-to-import [n8n](https://n8n.io) workflows for Magento 2 / Adobe Commerce store owners, built on the **miniOrange MCP Server for Magento**.

| Workflow | What it does | Runs | Needs |
|---|---|---|---|
| [🛡️ Fraud & order risk screening](docs/fraud-order-risk.md) | Scores every open order with 9 fixed fraud rules; an AI investigator checks the riskiest orders against live store data with read-only MCP tools, and code accepts only findings backed by tool output (unpaid orders are never cleared). Optional Jira tasks, HTML report. | On demand (manual / webhook) | miniOrange MCP, OpenAI-compatible LLM (optional Jira) |
| [🛠️ Error log triage](docs/error-log-triage.md) | Reads new `exception.log` / `system.log` errors over MCP (`admin_get_logs`), detects new error types and spikes, an AI agent diagnoses each one (looking up indexer / cache / stack traces via MCP), alerts Slack and opens one Jira bug per error type. 24 h HTML report. | Every 10 min | miniOrange MCP, OpenAI-compatible LLM (optional Slack, Jira) |
| [📊 Daily store report](docs/daily-store-report.md) | Multi-agent briefing: 8 MCP calls in parallel, Sales / Inventory / Ops agents in separate lanes, a Chief of Staff agent builds the action plan, code computes the health score and guards the AI. Branded HTML report, optional Jira tasks. | On demand (manual / webhook) | miniOrange MCP, OpenAI-compatible LLM (optional Jira) |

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

- Magento 2.4.x / Adobe Commerce with the **miniOrange MCP Server for Magento** extension (all three workflows). The MCP agent for your token must be allowed to call the tools listed in each guide.
- An OpenAI API key or any OpenAI-compatible chat endpoint. The workflows are set to `nvidia/nemotron-3-nano` on a self-hosted endpoint; change the model in the chat model nodes.

## Repository layout

```
workflows/   n8n workflow JSON files (import these)
docs/        setup guide per workflow
```

## Support

Questions and feature requests: open an issue in this repository or contact miniOrange support.

## License

[Apache License 2.0](LICENSE)
