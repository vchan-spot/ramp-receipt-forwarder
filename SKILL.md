---
name: weekly-ramp-receipt-forwarder
description: Weekly: forward last month's missing Ramp receipts from Gmail to receipts@ramp.com
---

You are automating Ramp receipt submission for Victor Chan (victor.chan@spotai.co). Goal: find his Ramp card transactions from the LAST MONTH that are still missing a receipt, locate the matching invoice/receipt email in his Gmail, and forward each one to receipts@ramp.com so Ramp auto-matches it. Only handle transactions from the last ~35 days — do NOT touch older ones.

Tools you'll need (load via ToolSearch if deferred):
- Ramp: mcp__b15e711c-4c90-45a7-bb45-12f6d99050fc__ramp_get_transactions
- Gmail: mcp__62653dc9-ea09-4ef4-9367-da368841dbea__search_threads
- Chrome browser tools: mcp__claude-in-chrome__* (list_connected_browsers, tabs_context_mcp, navigate, computer, find, browser_batch)

STEP 1 — Find missing-receipt transactions (last month):
Call ramp_get_transactions with transactions_to_retrieve="my_transactions", details_to_include_in_response=["transaction_documentation_and_missing_items"], page_size=100, and from_date set to 35 days ago (YYYY-MM-DD). The response may be saved to a file if large — parse it and keep only transactions where missing_items.missing_receipt is true. For each, note: transaction date, merchant_name, amount.

STEP 2 — Find the matching invoice email in Gmail:
For each missing-receipt transaction, use search_threads to find the vendor's receipt/invoice email whose amount and date match the transaction. Useful known senders: Anthropic → invoice+statements@mail.anthropic.com ("Your receipt from Anthropic"); Replit → receipts+acct_15YpNsJAmnYVOvfn@stripe.com / invoice+statements@...@stripe.com ("Your Replit receipt"). For other vendors, search by vendor name + "receipt" OR "invoice" within a date window around the transaction. Match on amount first, then nearest date. If no genuine invoice/receipt email exists in Gmail (only Ramp's own "needs a receipt" reminder emails from communications@ramp.com), SKIP it and list it as "no invoice found" — never forward a Ramp reminder email.

STEP 3 — Forward each matched email to receipts@ramp.com via Gmail web:
The Gmail connector cannot send with attachments, so use the Chrome extension on Gmail web. Confirm a browser is connected (list_connected_browsers); if none, stop and report that the Chrome extension must be open/signed in. For each matched email:
  a. Open it: navigate the MCP tab to https://mail.google.com/mail/u/0/#inbox/<threadId> and wait ~3-4s for it to fully render (verify with a screenshot that the correct receipt/amount is shown before acting — SPA navigation can lag).
  b. Click the "Forward" button in the bottom action bar.
  c. The forward compose opens (for Stripe/Replit receipts it may open scrolled below the fold — use find("Send button in compose area") and scroll_to it if the To field isn't visible).
  d. Click the "To" field, type receipts@ramp.com, wait 1s, press Return to lock the recipient chip. Screenshot to confirm the chip formed.
  e. Click "Send". Confirm the "Message sent" toast before moving on.
Forwarding from Victor's own Gmail (his Ramp login email) means Ramp auto-matches by amount/date/merchant. A duplicate forward is harmless.

STEP 4 — Report:
Summarize: how many transactions were missing receipts, how many you forwarded (list vendor + amount + date each), and any you skipped because no invoice email was found (so Victor can source those manually). Do not forward anything outside the last-month window.

