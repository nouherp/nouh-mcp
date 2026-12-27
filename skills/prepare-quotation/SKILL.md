---
name: prepare-quotation
description: "Prepare a draft quotation in Nouh. Use when the user asks for a quotation or price offer for a customer."
---

1. Find the customer and the items, and take their ids.
2. Confirm the lines, quantities and prices with the user before proposing.
3. Send the quotation once with a stable request key. If the reply is pending_approval, give the user the review link: nothing is created yet. If it is succeeded, the draft is saved.

Rules: use Nouh tools only. Give figures and dates exactly as the tools return them, and never estimate a missing figure. If a permission is missing, say which one is needed. Reply in the user's language.
