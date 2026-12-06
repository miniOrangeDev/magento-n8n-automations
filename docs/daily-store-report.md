# 📊 Daily store report

File: [`workflows/magento-daily-store-report.json`](../workflows/magento-daily-store-report.json)

## What it does
1. At 08:00 every day (n8n instance time zone) it reports on **yesterday (UTC)**. Magento stores order times in UTC and the MCP sales tools filter by UTC date.
2. Pulls sales vs the same weekday last week, the last 7 days vs the prior 7, a per-day trend, bestsellers, restock candidates, out-of-stock products, orders needing attention, search terms and indexer status.
3. **Paid basis:** orders in `exclude_statuses` (unpaid, on hold, cancelled) are subtracted from revenue, order count, AOV, bestseller units and stock velocity, and shown separately.
4. Splits late orders into **paid, not shipped → ship** and **unpaid → chase payment or cancel, never ship**.
5. Computes a rules-based health score (sales momentum, weekday comparison, stock, fulfilment, platform). Components without data or with a small sample are not scored; the score is rescaled to 100.
6. Four AI agents (sales, inventory, ops, chief of staff) explain the numbers and propose up to five prioritised actions.
7. **Fact-check:** each agent's output is validated. Statements with numbers that are not in the data, SKUs/orders that don't exist, or advice to ship unpaid orders are removed. Rule-based text is used when the AI fails.
8. Slack summary, optional Jira tasks for verified P1 actions, HTML report.

## MCP tools the token's agent must allow
`sales_comparison`, `sales_summary`, `best_selling_products`, `find_restock_candidates`, `find_out_of_stock_products`, `find_orders_needing_attention`, `admin_search_orders`, `admin_get_order`, `admin_get_product_reviews`, `admin_search_terms_report`, `admin_get_indexer_status`

The report still works if search terms or indexer status are denied; those sections show as unavailable and are not scored.

## Credentials
| Credential | Used by | Value |
|---|---|---|
| Header Auth | all `MCP ·` nodes | Name `Authorization`, value `Bearer <MCP token>` |
| OpenAI | `🧠 AI Chat Model #1–#4` | API key or OpenAI-compatible endpoint |
| Basic Auth | `🌐 Run Daily Report (Webhook)` | Team login for the report |
| Basic Auth (optional) | `🎫 Jira · Create Task` | Jira email + API token |

## Config
| Field | Default | Meaning |
|---|---|---|
| `mcp_url`, `store_name` | placeholders | Your store |
| `report_date` | empty | Fixed date for back-filling; empty = yesterday. The webhook also accepts `?date=YYYY-MM-DD` |
| `low_stock_threshold` | 10 | Stock level for restock candidates (ranked by days of cover) |
| `exclude_statuses` | `pending,pending_payment,payment_review,holded,canceled` | Not counted as revenue |
| `small_sample_orders` | 5 | Below this many orders a daily % change is not scored or used for advice |
| `slack_webhook_url`, `report_url` | empty | Slack summary with a link to the report |
| `enable_jira`, `jira_base`, `jira_project` | off | Jira tasks for P1 actions |

## Limits
- Up to 200 orders per excluded status and 25 itemised unpaid orders per 7-day window; the report shows a banner when the adjustment is partial.
- Review data from the MCP server has no star rating, so only review counts are shown.
