# Smart Supply Chain & Inventory Management

**Exercise 19 · Intermediate · n8n** | [Workflow JSON](workflow.json) · [Test the calculation](#test-the-calculation) · [Check the log](#check-the-log)

At 08:00 each day, n8n reads inventory from Google Sheets and asks OpenAI for a seven-day demand forecast. A JavaScript node calculates a purchase order (PO) quantity and estimated cost. The workflow can log sufficient stock, email a supplier or alert a manager in Slack.

> **Start with one product and a test mailbox.** The calculation reads only the first inventory item and first forecast. A reorder costing exactly $5,000 qualifies for automatic supplier email.

![n8n inventory workflow with logging, supplier email and manager notification branches](screenshots/workflow-diagram.png)

## Set up a dry run

1. Import [workflow.json](workflow.json) into n8n. Keep the schedule inactive. Disconnect the supplier email and Slack nodes in your test copy before running the routing test.
2. Connect Google Sheets credentials to **Fetch Current Inventory** and **Log PO to Database**. Replace `YOUR_GOOGLE_SHEET_ID` in both nodes with the same test spreadsheet ID.
3. Create the tabs below. Paste each tab-separated block into cell A1. Keep stock, lead time and unit cost numeric.
4. For live forecasts, connect OpenAI credentials to **AI Demand Forecasting**. The export selects `gpt-4`. Use the pinned output below for a repeatable calculation.

**Inventory** — the example uses 30-day sales, lead time in days and unit cost in dollars.

```text
product_name	current_stock	historical_sales	seasonality	lead_time	unit_cost	supplier_email
Circulation pump	10	80	1.0	4	250	supplier@example.com
```

**PurchaseOrdersLog** — start with just the header row.

```text
po_number	product_name	current_stock	reorder_point	order_quantity	estimated_cost	is_urgent	status	generated_at
```

## Test the calculation

Run **Fetch Current Inventory** and confirm the pump row appears. Pin this sample output on **AI Demand Forecasting** in a manual execution. The code expects a JSON string inside `message.content`.

```json
{
  "message": {
    "content": "{\"predicted_demand_7days\":20,\"safety_stock_recommended\":3,\"reorder_point\":10,\"is_urgent\":false,\"supplier_risk_note\":\"Test forecast\"}"
  }
}
```

Run through **Route by PO Amount**. Stock equal to the reorder point triggers a reorder. The code rounds up 1.5 times the forecast, then subtracts the stock on hand. For the pump, that gives 30 − 10 = **20 units** at $250 each, or **$5,000**. The safety stock recommendation and urgency flag do not change the calculation.

Change the first inventory row and refresh the Sheets input for each case. Keep the forecast pinned.

| Stock | Unit cost | Order quantity | Estimated cost | Expected route |
| ---: | ---: | ---: | ---: | --- |
| 11 | $250 | 0 | $0 | Log sufficient stock |
| 10 | $250 | 20 | $5,000 | Supplier email |
| 10 | $251 | 20 | $5,020 | Manager alert |
| 6 | $250 | 24 | $6,000 | Manager alert |

For the first case, verify that the Switch stops at the first matching rule. The zero cost also satisfies the automatic approval amount condition. Unpin the forecast after testing.

## Check the log

To test delivery, configure SMTP with a test sender and a mailbox you control. Replace the sample supplier address and `procurement@yourcompany.com`. Connect Slack to a private test channel in place of `#procurement-alerts`, then reconnect the two branches.

- **Sufficient stock** goes straight to the log. The code generates a PO number even for zero units, so counting PO numbers overstates actual orders.
- **Automatic email** and **manager alert** both lead to the log after delivery. If columns are empty, inspect the notification output. Map missing values directly from the calculation node, for example `{{ $('Calculate Reorder & Generate PO').first().json.po_number }}`.
- **Status** starts as `pending_approval` for every reorder. The workflow does not record approval, rejection or dispatch. The Slack message asks for review in an ERP system, but the export has no ERP integration.

## Before scheduling real orders

- Process each product with its own forecast instead of using `.first()` for both inputs.
- Validate numeric inputs and block zero or negative quantities before supplier email. A high reorder point combined with low predicted demand can produce this case.
- Check for open orders before sending another one. The daily run does not reconcile outstanding purchases or update stock.
- Confirm the timezone for `0 8 * * *` and review the $5,000 limit against your purchasing policy.

## License and contributions

This workflow is provided as-is for educational and commercial use. Forks and improvements are welcome.

Created by **Koroosh** for [agentic-automation-lab](../) · 2026
