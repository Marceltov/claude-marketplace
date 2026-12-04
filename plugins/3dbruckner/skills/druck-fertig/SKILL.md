---
name: druck-fertig
description: Finish a printed 3D Bruckner order: check print-bridge's invoice draft against what was printed and draft its email from Invoice Ninja's "Dein Druck ist fertig" template, sent only after Marcel's yes. Use when a print is done ("Druck ist fertig", "print finished", print-bridge's push), or when Marcel wants a finished order invoiced or the pickup email.
---

# druck-fertig: from finished print to invoice email

First read `${CLAUDE_PLUGIN_ROOT}/references/rules.md`. Its rules hold for every step here.

1. Find the invoice: the number Marcel names, or `getInvoices` drafts with Druckstatus (`custom_value2`) `fertig`. Several:
   list them and ask.
2. Compare: print-bridge's line `Gedruckt am …: X h Y min, Z g` in `private_notes` against the quote's material and time lines.
   Differences: show both and ask whether to keep the quoted price (the usual: the quote is what the customer accepted) or
   change a line. Never change lines on your own.
3. Already paid (the invoice's own `paid_to_date` at least its `amount`; never `balance`, a draft always has 0, and never the
   client's totals): the email is a thank-you and the handover, no payment part.
4. The email: from `settings.email_subject_custom1` and `settings.email_template_custom1`, as plain paste-ready text with the
   `$` variables kept, adapted:
   - pickup (the default): keep the booking link block;
   - delivery by Marcel ("ich bringe sie vorbei") or shipping: replace the pickup block with that, ask for the time if not set;
   - paid: drop the payment block, say thanks for the payment.
5. Show it. Only after Marcel's yes, and only if the text is the template unchanged: `bulkInvoices` with
   `action: "send_email"`, `email_type: "custom1"` and this invoice's id (it sends the stored template, not your text).
   Changed anything (delivery, paid, a sentence of your own): Marcel pastes it in Invoice Ninja's Email Invoice screen, with
   template "Benutzerdefiniert 1", and sends it there. Never mark sent or paid on your own.
6. Report with the admin link `https://rechnungen.3dbruckner.de/invoices/<id>/edit`. Druckstatus after handover
   (`abgeholt`, `verschickt`, `angekommen`) is Marcel's to set; offer it.
