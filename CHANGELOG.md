# Changelog

## 1.1.0 — 2026-12-14
- Fraud & order risk screening: new AI Fraud Investigator (agent + 4 read-only MCP tools) checks each rule for the top risky orders; "Validate Evidence & Final Score" accepts a finding only if the tool was really called and its numbers appear in the output; AI can move a score by ±25 at most. Report redesigned in the shared document style.
- Error log triage: logs are read over MCP `admin_get_logs` (no log folder mount needed); the AI agent gets one item per new error and can call `admin_get_logs`, `admin_get_indexer_status`, `admin_get_cache_status`; demo mode removed; report webhook is `/webhook/error-triage-report` with a 24 h view and hourly chart.
- Daily store report: 8 MCP calls sent in parallel from one node; per-agent lanes with their own data checks and fallbacks; Ops agent can drill into orders with `investigate_order`; health score and cross-lane consistency guards in code; new branded HTML report with "Today at a glance" tiles.
- All three now default to a self-hosted `nvidia/nemotron-3-nano` (OpenAI-compatible) model.

## 1.0.0 — 2026-12-06
- Fraud & order risk screening: unpaid orders can never be approved or expedited; data-load failures show an error banner (HTTP 502) instead of an all-clear.
- Error log triage: incremental, rotation-safe log scanning; NEW / SPIKE detection with cached AI diagnosis; Slack + Jira with cooldown; preview and demo modes.
- Daily store report: paid-only revenue, unpaid vs paid late orders, small-sample handling, AI fact-check, daily schedule and Slack summary.
