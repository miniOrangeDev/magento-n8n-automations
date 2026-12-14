# 🛡️ Fraud & order risk screening

File: [`workflows/magento-fraud-order-risk.json`](../workflows/magento-fraud-order-risk.json)

**Collect → Score → Investigate → Decide → Report.** Code scores the rules. An AI investigator checks them against store data. Code then checks the AI.

## What it does
1. **Collect:** loads the 30-day AOV and open orders (`pending` + `processing`) within `lookback_days`, then the full details of each order.
2. **Score:** 9 fixed rules, each adding points:
   - order far above average value +25, guest buying big +10
   - billing vs shipping mismatch: state +20, phone +10, name +10
   - 5+ units of one item +15, throw-away email +15
   - same customer with many orders +20, many addresses +10

   70+ is high and 40+ is medium. Late and unpaid orders are flagged too. The same input always gives the same score.
3. **Investigate:** an AI agent with 4 read-only MCP tools checks each rule for the top `max_investigations` orders scoring 40+. Each rule is marked *Confirmed*, *Stronger*, *Weaker* or *Can't verify*.
4. **Validate evidence (code):** a finding only counts if the tool was really called and the numbers it quotes appear in the tool output. Hard signals such as a throw-away email can't be talked down. The AI can move a score by ±25 at most. An unpaid order is never approved.
5. **Report:** an optional Jira task per risky order, and an HTML report in the browser.

## MCP tools the token's agent must allow
- Collect: `admin_get_analytics`, `admin_search_orders`, `admin_get_order`
- AI investigator: `investigate_order`, `admin_get_product_sales`, `admin_get_inventory`, `admin_get_product`

## Credentials
| Credential | Used by | Value |
|---|---|---|
| Header Auth | `Fetch …` HTTP nodes and the `Magento MCP` tool | Name `Authorization`, value `Bearer <MCP token>` |
| OpenAI | `AI Chat Model` | API key, or base URL + key for an OpenAI-compatible endpoint |
| Basic Auth | `Webhook Trigger Fraud Screen` | Login your team uses to open the report |
| Jira Software Cloud (optional) | `Create Jira Tickets` | Jira email + API token |

The model is set to `nvidia/nemotron-3-nano` on a self-hosted OpenAI-compatible endpoint. To use another model, change it in `AI Chat Model`.

## Config (`Set MCP Configuration`)
| Field | Default | Meaning |
|---|---|---|
| `mcp_url` | placeholder | `https://<store>/index.php/mcp/index/index` |
| `store_name` | `My Magento Store` | Shown in the report |
| `lookback_days` | 30 | Older open orders count as cleanup, not fraud |
| `high_value_multiple` | 3 | Flag orders above N × the 30-day AOV |
| `sla_hours` / `sla_min_value` | 48 / 300 | SLA risk for paid orders above this value |
| `report_threshold` | 60 | Score from which an order is reported |
| `max_investigations` | 3 | How many orders the AI investigator checks per run (keeps runs about 30 s) |
| `enable_jira`, `jira_base`, `jira_project`, `jira_issue_type` | off | Jira tasks for risky orders |

## Limits
- Runs on demand (manual or webhook). If you add a schedule while Jira is on, add de-duplication first, or the same order gets a ticket on every run.
- The MCP server masks customer PII, so the rules work with what is available.
