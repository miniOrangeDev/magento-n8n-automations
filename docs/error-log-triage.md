# 🛠️ Error log triage

File: [`workflows/magento-error-log-triage.json`](../workflows/magento-error-log-triage.json)

## What it does
1. Every 10 minutes reads only the bytes added to each log since the last run (cursor per file, rotation-safe).
2. Normalises each message (numbers, IDs, paths removed) into a fingerprint and groups lines into error types.
3. Classifies each type: **NEW** (never seen), **SPIKE** (≥ `spike_min_count` and ≥ `spike_factor` × its moving baseline) or ongoing.
4. Only undiagnosed types go to the AI (root cause, customer impact, fix, affected module). Diagnoses are cached, at most `max_ai_per_run` per run.
5. Severity is rule-based: checkout / payment / database errors and `EMERGENCY`/`ALERT` are P1; a spike lifts P3 to P2.
6. Slack alert and one Jira bug per error type (spikes comment on the existing bug), with `alert_cooldown_hours`.

## Run modes
| Trigger | Mode | Remembers state | Sends alerts |
|---|---|---|---|
| ⏰ Schedule (active workflow) | live | yes | yes |
| Manual / webhook | preview | no | no |
| Webhook `?source=demo` | demo (reads `demo_log_path`) | no | no |

The first live run learns the last `bootstrap_hours` (24) silently, so you don't get a flood of alerts for old errors.

## Setup
1. Mount Magento's log folder read-only into n8n, e.g. `-v /var/www/magento/var/log:/magento-logs:ro`, and make sure the n8n user can read the files.
2. Set `log_files` in Config (comma-separated paths inside the container).
3. Credentials: OpenAI for `🧠 AI Chat Model`, Basic Auth for the webhook, optional Basic Auth (Jira email + API token) for the Jira nodes.
4. Paste a Slack incoming-webhook URL into `slack_webhook_url`.
5. Activate the workflow.

For a demo, mount [`samples/exception.log`](../samples/exception.log) at `/demo-logs/exception.log` and open the webhook URL with `?source=demo`.

## Limits
- Self-hosted Magento only: n8n must be able to read the log files (not available on Adobe Commerce Cloud without log shipping).
- `max_mb_per_file` caps how much is read per run after long downtime.
- No MCP tools are needed.
