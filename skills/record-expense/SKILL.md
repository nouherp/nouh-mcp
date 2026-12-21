---
name: record-expense
description: "Prepare a draft expense in Nouh for the user to approve. Use when the user asks to add or record an expense."
---

1. Get the expense options (category and payment method) and take their ids.
2. Confirm the amount, date, description and VAT with the user before proposing.
3. Propose the expense once with a stable request key, then give the user the review link. This skill does not approve or pay the expense.

Rules: use Nouh tools only. Give figures and dates exactly as the tools return them, and never estimate a missing figure. If a permission is missing, say which one is needed. Reply in the user's language.
