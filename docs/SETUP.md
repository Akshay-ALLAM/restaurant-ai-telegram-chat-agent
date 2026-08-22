# Setup Guide

This workflow is a scrubbed public export. It will not run until you replace the placeholders with your own n8n credentials and Google Sheet IDs.

## Requirements

- n8n account or local n8n instance
- Telegram bot token from BotFather
- Google Gemini API credential
- Google Sheets OAuth credential
- Gmail OAuth credential
- A Google Sheet with the same three tabs used in the sample data

## 1. Create The Google Sheet

Create a Google Sheet with these tabs:

- `customers_sheet`
- `menu_sheet`
- `orders_sheet`

Import the CSV files from `sample-data/` into the matching tabs.

## 2. Import The Workflow

1. Open n8n.
2. Import `workflow.json`.
3. Review every node before running it.
4. Replace all `YOUR_...` placeholders.

## 3. Add Credentials

Connect credentials for:

| Service | Used By |
|---|---|
| Telegram | Telegram Trigger and Telegram reply node |
| Google Gemini | AI Agent model |
| Google Sheets | Menu, customer, and order tools |
| Gmail | Staff/owner notification tool |

## 4. Connect Sheet Tabs

Update the Google Sheets tool nodes with your real sheet and tab IDs:

| Tool Node | Sheet Tab |
|---|---|
| `menu items 1` | `menu_sheet` |
| `get customer details` | `customers_sheet` |
| `Order status` | `orders_sheet` |
| `adding order details` | `orders_sheet` |

## 5. Test The Workflow

Send a Telegram message such as:

```text
Can you show me the menu?
```

Then test an order status request:

```text
What is the status of order ORD-1001?
```

Then test an operational change:

```text
I want to change my order from pickup to delivery.
```

## 6. Validate The Output

Check that:

- Telegram receives a response.
- Google Sheets data is read correctly.
- New order details are added only when appropriate.
- Gmail notifications do not expose private customer data unnecessarily.
- The agent does not invent unavailable menu items or unknown order status.

## Important

Do not publish your real exported workflow without scrubbing credentials, sheet IDs, bot tokens, webhook IDs, and private emails first.
