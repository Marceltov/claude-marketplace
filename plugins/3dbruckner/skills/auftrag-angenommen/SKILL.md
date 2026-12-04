---
name: auftrag-angenommen
description: Close an accepted 3D Bruckner order: the quote approved in Invoice Ninja (by the customer in the portal, or by Marcel after an acceptance by email), the NoticeBox request closed as angenommen, and print-bridge's invoice draft checked. Use when Marcel says a customer accepted, confirmed or paid ("hat angenommen", "Auftrag bestätigt", "accepted"), or gets print-bridge's push about a new invoice draft.
---

# auftrag-angenommen: from accepted quote to waiting print

First read `../../references/rules.md`. Its rules hold for every step here.

1. Find the quote with `getQuotes` (number or client, `include: client`). Note `status_id` (2 sent, 3 approved by the
   customer, 4 converted into an invoice, which print-bridge does on approval) and `invoice_id`.
2. Not approved yet, and the customer accepted outside the portal (email, in person): say so and ask; only after Marcel's yes,
   `bulkQuotes` with action `approve`. Approved or converted already: the customer did it in the portal, nothing to do in Invoice Ninja.
3. Close the request: the submission id is the last part of the NoticeBox URL in the quote's `private_notes`. `get_submission`;
   if it's still open, `decide` it `to: "angenommen"`, reason `Angebot <number> angenommen.` Already closed: leave it.
   (print-bridge#54 will do this step on its own; once it does, only check.)
4. The invoice draft: print-bridge makes it within a minute of the approval (`getInvoices`, the one from this quote, or the
   quote's `invoice_id`). Check Druckstatus `custom_value2` is `wartet` and the lines match the quote. Missing after a few
   minutes: say so, don't make one.
5. Payment: the client's `paid_to_date` or the invoice's `balance` says whether the customer already paid (PayPal adds its fee).
6. Report: quote and invoice with admin links, request closed, paid or not, and the reminder that the print's name must start
   with the quote's or invoice's number (`3D-AN-2026-0017 Clips`), or print-bridge can't follow it.
