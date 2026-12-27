# Manohar Chai: WhatsApp Chai Ordering Bot with UPI Payment Links (n8n)

Built by **Nihal Singh Rai**, Automation Developer · [Portfolio](https://nihalsinghrai.github.io) · [GitHub](https://github.com/nihalsinghrai) · [LinkedIn](https://www.linkedin.com/in/nihalsinghrai/)

Demo: https://manohar-chai-dashboard-demo.vercel.app
Password: chai-demo-2026

An n8n workflow that takes chai orders over WhatsApp, calculates delivery charges by distance, sends a secure UPI payment page to the customer, verifies payment with the customer's UTR, and lets the shop admin confirm orders from a dashboard. Google Sheets is the database. Telegram receives error alerts.

**Keywords:** n8n workflow, WhatsApp ordering bot, chai shop automation, UPI payment link, WhatsApp Business API, Google Sheets database, order management, delivery fee calculator, n8n error handling

## What is included

| File | Purpose |
|---|---|
| `workflows/Manohar_Chai_Ordering_Full.json` | Main workflow (47 nodes): WhatsApp ordering, admin actions, payment page, admin orders API |
| `workflows/Manohar_Chai_Error_Handler.json` | Error workflow (4 nodes): logs failures to Google Sheets and sends a Telegram alert |
| `LICENSE` | MIT |

## Features

- **WhatsApp ordering flow:** customers order by message, with customer details saved to Google Sheets
- **Delivery fee by distance:** calculated from the shop location (`Shop_Lat`, `Shop_Lng`) using settings in the Settings tab
- **Minimum order value** enforced from settings
- **UPI payment page:** served from an n8n webhook (`/pay`). It shows the fixed amount and a `upi://pay` deep link, and only works with a valid per-order token
- **Rate limiting** on the payment page, both globally and per order
- **UTR verification:** customers send the 12-digit UTR after paying; the order moves to `PAYMENT_VERIFIED`
- **Admin actions webhook** (`/admin/action`): confirm, prepare, ready, deliver, reject or cancel orders. Protected by header auth
- **Admin orders API** (`/admin/orders`): returns orders and a daily/monthly summary for a dashboard
- **Error handling:** a separate error workflow logs to the `Error` sheet and alerts on Telegram

## Architecture

```
Customer (WhatsApp)
   │
   ▼
WhatsApp Incoming → Process Message → Google Sheets (Customers, Products, Orders, Settings)
   │                                       │
   │                                       ▼
   │                         Pay Link (/pay) → UPI deep link page
   │                                       │
   ▼                                       ▼
Notify Admin → Admin Action Webhook (/admin/action) → Update Order Status → Notify Customer
                       ▲
                       │
Dashboard  ──────────► Admin Orders Webhook (/admin/orders)
```

## Google Sheet

Create a sheet with these tabs: **Customers**, **Products**, **Orders**, **Order_Items**, **Payments**, **Settings**, and **Error**. Then add these keys to the `Settings` tab (Key and Value columns):

| Key | Example |
|---|---|
| `Merchant_UPI_ID` | `yourname@upi` |
| `Merchant_Name` | `Your Shop Name` |
| `Admin_Number` | Admin WhatsApp number, digits only (no +) |
| `Shop_Lat`, `Shop_Lng` | Shop coordinates |
| `Delivery_Free_Km`, `Delivery_Max_Km`, `Delivery_Road_Factor` | Delivery settings |
| `Delivery_Charge_Near_...`, `Delivery_Charge_Beyond_...` | Delivery charges |
| `Minimum_Order_Value` | `50` |

> **Important:** n8n stores each sheet tab by its numeric `gid`. After importing into your own copy of the sheet, re-select each tab in every Google Sheets node, or the workflow will read the wrong tab.

## Setup

1. **Import the workflows** into n8n: **Workflows > Import from file**. Import both files.
2. **Replace placeholders.** Search each file for `{{` and fill in:

| Placeholder | Replace with |
|---|---|
| `{{GOOGLE_SHEET_ID}}` | Your Google Sheet ID |
| `{{DASHBOARD_URL}}` | Your dashboard URL, e.g. `https://your-dashboard.vercel.app` (used in the payment page links) |
| `{{WHATSAPP_PHONE_NUMBER_ID}}` | Your WhatsApp Business phone number ID (Meta) |
| `{{WA_TEST_DISPLAY_NUMBER}}` | Your WhatsApp display number (if used) |
| `{{SAMPLE_PHONE_E164_NO_PLUS}}`, `{{SAMPLE_WA_USER_ID}}`, `{{UNIX_TS}}` | Sample values from testing; not needed in production |
| `{{TELEGRAM_CHAT_ID}}` | Your Telegram chat ID for error alerts |
| `{{CREDENTIAL_ID}}` | Re-select each credential in n8n after import |
| `{{WEBHOOK_ID}}`, `{{WORKFLOW_ID}}`, `{{INSTANCE_ID}}`, `{{VERSION_ID}}` | Let n8n generate these, or leave as is |

3. **Set credentials:**
   - Google Sheets OAuth2
   - WhatsApp Business Cloud API and WhatsApp Trigger
   - Telegram Bot API (error workflow)
   - Header auth named **Admin Api Key** for `/admin/action` and `/admin/orders`
4. **Set the error workflow.** In the main workflow's settings, select the error workflow you imported.
5. **Activate** both workflows.

## Security notes

- The payment page `/pay` checks a per-order token (`Pay_Token`) with a constant-time comparison, and it rejects orders not in `PAYMENT_PENDING` status.
- Admin endpoints require header authentication.
- Do not commit real phone numbers, UPI IDs, sheet IDs, API keys or Telegram chat IDs. Keep them in n8n credentials and your private sheet.

## Known notes

- The workflow contains two payment page builders, `Build Pay Page` and `Build Pay Page - Fixed`. Keep the one connected to `Send Page` and remove the other to avoid confusion.
- The dashboard frontend is not part of this repo. The `/admin/orders` endpoint returns JSON that any dashboard can use.

## Disclaimer

Test with dummy orders and a test UPI ID before going live. Payment verification here is based on the customer's UTR. Check your payments before you deliver an order.

## License

MIT. See [LICENSE](LICENSE).
