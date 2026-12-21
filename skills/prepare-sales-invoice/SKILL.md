---
name: prepare-sales-invoice
description: "Prepare a draft sales invoice in Nouh. Use when the user asks for an invoice for an existing customer. A draft is not posted and does not affect stock or accounting."
---

1. Find the customer and the items with the search tools and take their ids. Do not create a customer implicitly.
2. Call sales_options for the sale type, payment method and warehouse ids. Ask the user if more than one option fits.
3. Confirm the lines and quantities with the user. Quantities and prices are decimal strings such as "12" or "45.50". If the user gave no price, leave unit_price out so the item's own price is used.
4. Call sales_invoice_create_draft once with a stable request key. If the connection saves drafts directly, the draft is saved at once and returned to you. Otherwise it waits for the user's approval in Nouh. Give the user the review link or the invoice link.
5. Confirming the invoice and recording a payment are separate requests the user approves (see the request-approval skill). To discard a draft, the user deletes it from the Sales screen in Nouh.

Rules: use Nouh tools only. Give figures and dates exactly as the tools return them, and never estimate a missing figure. If a permission is missing, say which one is needed. Reply in the user's language.
