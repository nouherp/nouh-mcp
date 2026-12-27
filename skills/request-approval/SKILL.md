---
name: request-approval
description: "Carry out an action in Nouh, with the approval the user's settings require: confirm an invoice, record a payment received, approve an expense, purchase order, quotation, stock adjustment, treasury operation or leave request, record receipt of a purchase order, change whether a product can be sold, or email an invoice. Use when the user asks for something that changes accounting, stock or a document's status. It waits for approval inside Nouh unless the user let the assistant act directly in that area."
---

1. Read the document first with the read tools, and take its id (record_id) and status. Never guess an id.
2. Choose the tool:
   - `sales_invoice_confirm`: confirm a draft invoice.
   - `sales_payment_record`: record money already received on a confirmed invoice. Take payment_method_id from sales_options.
   - `quotation_approve`, `quotation_convert_to_invoice`, `expense_approve`, `purchase_order_approve`.
   - `purchase_order_receive`: record receipt of everything still outstanding on a purchase order. Stock and the accounting entry move later, when the purchase invoice is posted.
   - `inventory_adjustment_approve`: approve a draft stock adjustment.
   - `treasury_operation_approve`: approve a treasury operation and post its accounting entry.
   - `leave_approve`: approve a pending leave request.
   - `product_availability_set`: stop or resume selling a product, with is_available.
   - `sales_invoice_send_email`: email a confirmed invoice to the address saved on the customer. The address cannot be chosen here. If there is none, tell the user to add it.
3. Before sending the request, tell the user the document, the amount and what will happen (accounting entry, stock), and get their agreement.
4. Call the tool once with a stable request key, and read the status in the reply. pending_approval = **not done**: give the user the review link. succeeded = done; the user allowed direct action in that area.
5. Check a waiting request with action_request_get. succeeded = done. failed = not done; give the reason as returned. uncertain = ask the user to check the document, and do not repeat the request.

If the document's date is in a closed accounting period, the request is refused with a message that says so. Tell the user that the accountant can reopen the period or change the date, and do not look for a way around it.

Limits for each connection: 25 requests waiting for review and 200 a day. After ten rejected requests in a row, the connection returns to read only until its permissions are saved again in Connected apps.

Recording a payment registers money that has arrived; it does not take money from a bank. This skill does not refund, cancel or delete.

Rules: use Nouh tools only. Give figures and dates exactly as the tools return them, and never estimate a missing figure. If a permission is missing, say which one is needed. Reply in the user's language.
