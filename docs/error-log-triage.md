# 🛠️ Error log triage

File: [`workflows/magento-error-log-triage.json`](../workflows/magento-error-log-triage.json)

**Read → Count → Explain → Alert → Report.** Code counts and ranks. An AI agent explains. Rules have the final say.

## What it does
1. **Read:** every 10 minutes it reads only the new log entries through the MCP tool `admin_get_logs`, making one request per file × level (`EMERGENCY`, `ALERT`, `CRITICAL`, `ERROR`). A timestamp cursor per file, kept in the workflow's static data, marks where the last run stopped. No log folder needs to be mounted.
2. **Count:** normalises each message (numbers, IDs and paths removed) into a fingerprint and groups lines into error types. Each type is classified as **NEW**, **SPIKE** (≥ `spike_min_count` and ≥ `spike_factor` × its moving baseline) or ongoing.
3. **Explain:** an AI agent runs once per new error type, at most `max_ai_per_run` times per run. It returns root cause, module, severity, customer impact and fix. When needed, it looks things up with read-only MCP tools: `admin_get_logs` (full stack trace), `admin_get_indexer_status` (indexer, search, price and stock errors) and `admin_get_cache_status` (cache, config and generated code). Diagnoses are cached, so the same error is never explained twice.
4. **Rules have the final say:** checkout, payment and database errors are always P1, and the AI can't lower that.
5. **Alert:** on live runs only, for a NEW type, a SPIKE or any P1. It sends a Slack alert and opens one Jira bug per error type, and a spike adds a comment on the existing bug. A cooldown of `alert_cooldown_hours` stops alert storms, and the report still goes out if Slack or Jira fails.
6. **Report:** an HTML report on the webhook that covers the last 24 hours, with an hourly chart, items that need attention, and known errors.

## Run modes
| Trigger | Mode | Remembers state | Sends alerts |
|---|---|---|---|
| ⏰ Every 10 min (active workflow) | live | yes | yes |
| 🌐 Webhook `/webhook/error-triage-report` (Basic Auth) | preview + report | no | no |
| ▶️ Manual | preview | no | no |

The first live run learns the last `bootstrap_hours` (24) silently, so you don't get a flood of alerts for old errors.

## MCP tools the token's agent must allow
`admin_get_logs` (needs the `system.logs.read` capability), `admin_get_indexer_status`, `admin_get_cache_status`

## Credentials
| Credential | Used by | Value |
|---|---|---|
| Header Auth | `🔌 MCP · admin_get_logs` and the `Magento MCP` tool | Name `Authorization`, value `Bearer <MCP token>` |
| OpenAI | `🧠 NVIDIA Nemotron (self-hosted)` | API key, or base URL + key for an OpenAI-compatible endpoint (default model `nvidia/nemotron-3-nano`) |
| Basic Auth | `🌐 Run Triage (Webhook)` | Team login for the report |

## Config (`⚙️ Config`)
| Field | Default | Meaning |
|---|---|---|
| `mcp_url`, `store_name` | placeholders | Your store |
| `log_files` | `exception.log,system.log` | Files read through `admin_get_logs` |
| `mcp_max_entries` | 1000 | Maximum entries per MCP request |
| `report_url` | placeholder | Link in the alerts, `https://<n8n>/webhook/error-triage-report` |
| `bootstrap_hours` | 24 | Silent learning window on the first live run |
| `spike_min_count` / `spike_factor` | 20 / 5 | Spike rule |
| `max_ai_per_run` | 6 | Maximum AI diagnoses per run |
| `alert_cooldown_hours` | 6 | Per error type |
| `slack_webhook_url` | empty | Slack incoming webhook; empty = off |
| `enable_jira`, `jira_base`, `jira_project`, `jira_email`, `jira_api_token` | off | Jira bugs and spike comments |

## Limits
- Each publish restarts the 10-minute timer, so republishing often delays scheduled runs.
- Small models answer only the first error of a batch, so the agent gets one item per new error type.
