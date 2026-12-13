# Restaurant AI Telegram Chat Agent

An n8n automation that turns Telegram into a restaurant support and ordering assistant using Google Gemini, Google Sheets, Gmail, and simple conversation memory.

This portfolio project shows how a restaurant can answer menu questions, check customer/order data, record new order details, notify staff by email, and reply to customers through Telegram from one AI-assisted workflow.

> Portfolio note: this is a public demo project. The workflow export is scrubbed and uses placeholder credentials and placeholder sheet IDs.

## Demo

Narrated walkthrough (AI voice): [English](demo/walkthrough-en.mp4) | [Français, voix IA](demo/walkthrough-fr.mp4)

![Telegram restaurant AI agent demo](demo/telegram-agent-demo.gif)

The demo shows the Telegram assistant workflow being executed and connected across Telegram, Gemini, Google Sheets tools, Gmail notification, and Telegram response.

## What It Does

- Answers restaurant customer questions through Telegram.
- Uses Google Gemini as the AI reasoning layer.
- Reads menu, customer, and order data from Google Sheets.
- Adds new order details into the order sheet when required.
- Checks order status from existing records.
- Sends a Gmail notification to the restaurant owner for operational requests such as order modification.
- Sends a clean final response back to the customer in Telegram.

## Business Use Case

Restaurants often receive repetitive customer messages about menus, prices, order status, pickup, delivery changes, and special instructions. This workflow reduces manual checking by connecting the chat interface directly to structured restaurant data.

It is useful for:

| Team / Business | Why It Fits |
|---|---|
| Small restaurants | Handles common customer questions without manually checking sheets every time |
| Cloud kitchens | Supports order tracking, delivery changes, and menu questions |
| Takeaway counters | Helps staff manage pickup and delivery requests faster |
| Restaurant owners | Sends important operational updates by email |
| Automation portfolios | Demonstrates AI agent tool-calling with real workflow logic |

## Workflow Overview

![n8n workflow canvas](screenshots/n8n-workflow-canvas.png)

## Public-Safe Architecture

![Public-safe architecture diagram](screenshots/public-safe-architecture.svg)

## Evidence

### Gmail Staff Notification

![Redacted Gmail order modification notification](screenshots/gmail-order-modification-redacted.png)

### Google Sheet Data Used By The Agent

Customers sheet:

![Customers sheet preview](screenshots/customers-sheet-preview.png)

Menu sheet:

![Menu sheet preview](screenshots/menu-sheet-preview.png)

Orders sheet:

![Orders sheet preview](screenshots/orders-sheet-preview.png)

## Workflow Logic

| Step | Node | Purpose |
|---|---|---|
| 1 | Telegram Trigger | Receives the customer Telegram message |
| 2 | AI Agent | Interprets the message and decides what data or action is needed |
| 3 | Google Gemini Chat Model | Provides the language reasoning for the agent |
| 4 | Simple Memory | Keeps recent conversation context by Telegram user |
| 5 | Menu Sheet Tool | Reads menu items, prices, descriptions, and availability |
| 6 | Customer Sheet Tool | Reads customer details and preferences |
| 7 | Order Status Tool | Looks up existing order status by order ID |
| 8 | Add Order Details Tool | Appends new or updated order data into the order sheet |
| 9 | Gmail Tool | Sends staff/owner notification when escalation is required |
| 10 | Telegram Reply | Sends the final cleaned response back to the customer |

## Sample Data

The repository includes fabricated/test data exported from the workbook:

- [customers-sheet.csv](sample-data/customers-sheet.csv)
- [menu-sheet.csv](sample-data/menu-sheet.csv)
- [orders-sheet.csv](sample-data/orders-sheet.csv)

## Tech Stack

| Area | Tools |
|---|---|
| Automation | n8n |
| Chat channel | Telegram |
| AI model | Google Gemini |
| Data layer | Google Sheets |
| Notifications | Gmail |
| Memory | n8n Simple Memory |
| Documentation | Markdown, sanitized workflow export, sample CSV data |

## Repository Structure

```text
.
|-- demo/
|   `-- telegram-agent-demo.gif
|-- docs/
|   |-- SECURITY.md
|   `-- SETUP.md
|-- sample-data/
|   |-- customers-sheet.csv
|   |-- menu-sheet.csv
|   `-- orders-sheet.csv
|-- screenshots/
|   |-- gmail-order-modification-redacted.png
|   |-- n8n-workflow-canvas.png
|   |-- public-safe-architecture.svg
|   |-- customers-sheet-preview.png
|   |-- menu-sheet-preview.png
|   `-- orders-sheet-preview.png
|-- workflow.json
|-- .gitignore
|-- LICENSE
`-- README.md
```

## Setup

Full setup instructions are available in [docs/SETUP.md](docs/SETUP.md).

Short version:

1. Import `workflow.json` into n8n.
2. Replace all `YOUR_...` placeholders with your own Telegram, Gemini, Gmail, and Google Sheets credentials.
3. Create a Google Sheet using the CSV files in `sample-data/`.
4. Connect the three sheet tools to your real sheet tabs.
5. Test the workflow with a Telegram message.
6. Confirm the output in Telegram, Google Sheets, and Gmail.

## Security And Privacy

This public repository is sanitized for portfolio use:

- API keys are not included.
- OAuth tokens are not included.
- Telegram bot credentials are not included.
- Google Sheet IDs are replaced with placeholders.
- Gmail recipient details are replaced or redacted.
- Screenshots are redacted where private account details appear.

More detail is available in [docs/SECURITY.md](docs/SECURITY.md).

## Limitations

- This is a portfolio demo, not a production restaurant system.
- It depends on the quality of the menu, customer, and order data in the connected Google Sheet.
- Payment processing, delivery-provider integration, and human approval queues are not included.
- The AI agent should be tested carefully before using it with real customers.

## Future Improvements

- Add structured order confirmation before writing to the order sheet.
- Add human approval before sending operational emails.
- Add support for multiple restaurant branches.
- Add delivery ETA logic.
- Add WhatsApp or web chat as another customer channel.
- Add error handling for missing order IDs or unavailable menu items.

## What This Project Demonstrates

- Building an AI agent around real business data.
- Connecting Telegram, Google Sheets, Gmail, and Gemini inside n8n.
- Using multiple tools inside an AI agent workflow.
- Keeping conversation context with memory.
- Separating public portfolio exports from private credentials.
- Documenting an automation project in a recruiter-friendly way.

## Author

Built by **Akshay ALLAM**.

## License

MIT - free to use, modify, and share. See [LICENSE](LICENSE).
