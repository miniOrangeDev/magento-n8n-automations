# 🛡️ Fraud & order risk screening

File: [`workflows/magento-fraud-order-risk.json`](../workflows/magento-fraud-order-risk.json)

## What it does
1. Loads open orders (`pending` + `processing`) inside the lookback window and your 30-day AOV.
2. Fetches full order detail and computes an explainable risk score from these signals:
   - order value ≥ `high_value_multiple` × 30-day AOV (and guest checkout on a high-value order)
   - billing vs shipping state, phone or name mismatch
   - unusual quantity of one item (reseller / card-testing pattern)
   - disposable email domain
   - several orders from the same customer within minutes, shipping to different states
   - payment status (unpaid) and SLA age for paid orders
3. Sends only flagged orders to the AI fraud analyst, which returns `HOLD`, `REVIEW`, `APPROVE` or `EXPEDITE` with reasons.
4. Guardrails: an unpaid order can never be `APPROVE` or `EXPEDITE` (it becomes `REVIEW` with "confirm payment first"); if the AI fails or returns invalid JSON, the rule verdict is used.
5. Optional Jira task per `HOLD` / `REVIEW` order. HTML report in the browser.

## MCP tools the token's agent must allow
`admin_get_analytics`, `admin_search_orders`, `admin_get_order`

## Credentials
| Credential | Used by | Value |
|---|---|---|
| Header Auth | all `MCP ·` nodes | Name `Authorization`, value `Bearer <MCP token>` |
| OpenAI | `🧠 AI Chat Model` | API key (or base URL + key for an OpenAI-compatible endpoint) |
| Basic Auth | `🌐 Run Fraud Screen (Webhook)` | Username/password your team uses to open the report |
| Basic Auth (optional) | `🎫 Jira · Create Task` | Jira email + API token |

## Config
| Field | Default | Meaning |
|---|---|---|
| `mcp_url` | placeholder | `https://<store>/index.php/mcp/index/index` |
| `store_name` | `My Magento Store` | Shown in the report |
| `lookback_days` | 30 | Older open orders are treated as cleanup, not fraud |
| `high_value_multiple` | 3 | Flag orders above N × 30-day AOV |
| `sla_hours` / `sla_min_value` | 48 / 300 | SLA risk for paid orders above this value |
| `enable_jira`, `jira_base`, `jira_project` | off | Jira tasks for HOLD / REVIEW |

## Limits
- Runs on demand. If you add a schedule together with Jira, add de-duplication first, or the same order will be ticketed on every run.
- Customer PII arrives masked from the MCP server; signals use what is available.
