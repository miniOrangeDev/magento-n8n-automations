# 📊 Daily store report

File: [`workflows/magento-daily-store-report.json`](../workflows/magento-daily-store-report.json)

**Plan → Collect → Analyse → Decide → Report.** A team of 4 AI agents explains live store data. Code does the maths and checks the AI.

## What it does
1. **Plan:** the report day defaults to yesterday in the store `timezone`, the last complete trading day. It is compared with the same weekday last week, and the last 7 days with the 7 days before. Override it with `?date=YYYY-MM-DD` on the webhook or `report_date` in Config.
2. **Collect:** 8 MCP tool calls go out in parallel from one HTTP node, so the total wait is the slowest call:
   - 🟢 Sales: sales comparison (day vs same weekday, 7 vs 7 days), best-selling products, plus `sales_summary` per day for the trend
   - 🔵 Inventory: restock candidates, out-of-stock products
   - 🔴 Operations: orders needing attention, search terms (including zero-result searches), indexer status
3. **Analyse:** each result goes only to the lane that needs it (🔗 inputs → 🗂️ prep → agent → parse). Each lane has its own data check and fallback. The Sales, Inventory and Operations agents each see only their own data. The Ops agent can drill into individual orders with the `investigate_order` MCP tool.
4. **Decide:** 📊 Health score and key numbers are computed in code, with cross-lane consistency checks. A section with a failed source scores 0. A Chief of Staff agent turns the three reports into a prioritised action plan. Code guards in Parse Chief enforce the rules: stock under 3 days of cover is P1, wins are kept separate from risks, and the plan makes no indexer claims. An indexer in `working` state counts as normal.
5. **Report:** a branded HTML report (white document style with numbered sections and "Today at a glance" tiles), and optional Jira tasks for P1 actions. An appendix lists every consistency check.

## MCP tools the token's agent must allow
`sales_comparison`, `sales_summary`, `best_selling_products`, `find_restock_candidates`, `find_out_of_stock_products`, `find_orders_needing_attention`, `admin_search_terms_report`, `admin_get_indexer_status`, `investigate_order`

## Credentials
| Credential | Used by | Value |
|---|---|---|
| Header Auth | `⚡ MCP · 8 tools in parallel`, `📆 MCP · sales_summary (per day)`, the `Magento MCP` tool | Name `Authorization`, value `Bearer <MCP token>` |
| OpenAI | `🧠 Nemotron #1–#4` | API key, or base URL + key for an OpenAI-compatible endpoint (default model `nvidia/nemotron-3-nano`) |

The webhook `🌐 Run Daily Report (Webhook)` ships **without authentication**. Turn on Basic Auth before you activate it on a public n8n.

## Config (`⚙️ Config`)
| Field | Default | Meaning |
|---|---|---|
| `mcp_url`, `store_name` | placeholders | Your store |
| `report_date` | empty | Fixed date for back-filling; empty = yesterday |
| `timezone` | `Asia/Kolkata` | Store timezone used for "yesterday" |
| `low_stock_threshold` | 10 | Stock level for restock candidates |
| `enable_jira`, `jira_base`, `jira_project`, `jira_email`, `jira_api_token` | off | Jira tasks for P1 actions |

## Limits
- n8n runs one node at a time, so the three agent lanes sit side by side on the canvas but execute one after another.
- Review data from the MCP server has no star ratings, so reviews are not part of the report.
- There is no schedule trigger by default. Add one (for example daily 08:00) if you want the report delivered automatically.
