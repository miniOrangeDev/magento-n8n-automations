# Changelog

## 1.0.0 — 2026-12-06
- Fraud & order risk screening: unpaid orders can never be approved or expedited; data-load failures show an error banner (HTTP 502) instead of an all-clear.
- Error log triage: incremental, rotation-safe log scanning; NEW / SPIKE detection with cached AI diagnosis; Slack + Jira with cooldown; preview and demo modes.
- Daily store report: paid-only revenue, unpaid vs paid late orders, small-sample handling, AI fact-check, daily schedule and Slack summary.
