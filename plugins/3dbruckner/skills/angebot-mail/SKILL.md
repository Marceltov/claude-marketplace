---
name: angebot-mail
description: Draft the email for a 3D Bruckner quote from Invoice Ninja's quote template, with one paragraph for this order, ready for Marcel to paste into Invoice Ninja's Email Quote screen. Use when a quote is ready to go out ("schreib die Mail", "Angebotsmail", "email for the quote", "give email"), or when Marcel wants the wording changed.
---

# angebot-mail: the quote's email, never sent

First read `${CLAUDE_PLUGIN_ROOT}/references/rules.md`. Its rules hold for every step here.

1. Find the quote (number, client, or the one just filled) with `getQuotes`; read the order from its `public_notes` and
   `private_notes`.
2. `showCurrentCompany`: take `settings.email_subject_quote` and `settings.email_template_quote`.
3. Write the template's text as plain text, one paragraph per `<p>`, keeping every `$` variable (`$contact.first_name`,
   `$amount`, `$number`, `$quote.valid_until`, `$view_button`) exactly as written. Leave out the signature: Invoice Ninja adds it.
4. Add one paragraph after the first, for this order only: an open question (colour, quantity), how it reaches the customer
   (pickup, delivery, "fast Nachbarn, ich bringe sie vorbei"), anything Marcel asked to say. Short, German, du.
5. Give it in one code block, ready to paste, and below it: select `$amount` and `$number` and press ⌘B again, since pasting
   drops the bold.
6. Change the wording as Marcel asks and give the whole text again each time.
7. Never send: no `actionQuote`/`bulkQuotes` email, no mark-sent. Marcel presses "Send Email" himself.

A follow-up after the quote (print started, delivery time) goes as a reply in the customer's thread: draft it in MailFlow's
3D Bruckner account with `create_draft` (`reply_to_message_id` of the customer's last email, `alias_id` of the
`marcel@3dbruckner.de` alias: Marcel answers from that address), show it with `preview_only`
first, save once Marcel agrees, and give him the link. MailFlow cannot send; Marcel sends it there.
