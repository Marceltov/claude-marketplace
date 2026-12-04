---
name: angebot-erstellen
description: Turn a 3D Bruckner print request from NoticeBox into a filled draft quote in Invoice Ninja, from the slicer values Marcel gives. Use when Marcel asks about new requests ("neue Anfragen?", "was ist reingekommen", "new order"), wants a request's files, gives grams and print time for a request ("7 g, 1 h 29 min, PLA"), or wants a request declined ("lehne ab").
---

# angebot-erstellen: request to draft quote

First read `${CLAUDE_PLUGIN_ROOT}/references/rules.md`. Its rules hold for every step here.

## 1. Find the request

- `list_submissions` for form `3dbruckner-order`, open ones. One in `new`: take it. Several: list them (name, date, one line of
  what), ask which. Marcel named one (name, id, link): take that.
- `get_submission`. Summarise in a few lines: what is to be printed, how many, material and colour wishes, multicolour, model
  source (files, a link in `modellink`, or to be modelled), pickup or delivery address.
- For each file, `get_file` and give Marcel its download link (valid 15 minutes; fetch again if he needs it later). Download
  nothing yourself. No files and only a link: give the link. Neither: say so, it needs modelling or a question to the customer.
- Then wait. Marcel slices himself and comes back with the values.

## 2. Decline instead

If Marcel says no: suggest a short German reason, `decide` the submission `to: "abgelehnt"` with it once he agrees. Offer to
draft a reply to the customer; send nothing.

## 3. The values

Ask for what's missing, never guess: total grams (slicer total, flush included), total print time, material (PLA or PETG),
colour, multicolour yes/no, number of sets. For more than one set, ask whether the values are per set or for the plate;
per-set values are multiplied by the number of sets before they go into the lines. Parts in different materials or colours:
grams per material or colour, each its own material line.

## 4. Hand over to the bridge

- Still in `new`: `decide` the submission `to: "angebot"`, reason e.g. `Angebot wird erstellt: 7 g PLA, 1 h 29 min.`
  Already in `angebot` (a re-run, new values): don't decide again, the bridge already made its draft; go to finding it.
- `showCurrentCompany` and check it (rules 1).
- Find the bridge's draft: the client by the request's email (`getClients` with `email`), then `getQuotes` with its
  `client_id`, `sort: ["id|desc"]`, and take the one whose `private_notes` contain the submission's URL. Nothing else counts
  as the request's quote. Not there yet: wait about 20 seconds and look again, up to three times. Still missing: tell
  Marcel the bridge hasn't delivered and stop (rules 6). A quote for that submission that is already sent: stop and ask.

## 5. Fill the draft

`getProducts` for the current `cost` of each product, and set `cost` on **every** line: the API doesn't fill it from
`product_key`, so a line without it is 0 €. `updateQuote` on the draft, keeping everything the bridge wrote and adding:

- `line_items`, `product_key` exactly the product's:
  - material, one line per material or colour: `PLA (pro Kilo)` or `PETG (pro Kilo)`, `quantity` grams / 1000, `notes` e.g. `Material PLA, schwarz (1 Satz Bügel-Clips, zusammen ca. 7 g)`.
  - `Druckzeit (pro Stunde)`, `quantity` hours to two decimals (1 h 29 min = 1.48), `notes` with the time and the settings that matter.
  - multicolour only: a line `Mehrfarb-Aufschlag` with `cost` = 10 % of (material + time line totals), quantity 1.
  - `Auftragspauschale`, quantity 1, once.
- `public_notes` (German, du, HTML paragraphs): what is printed and from which files, material and colour with a one-line why,
  pickup in Kempten or delivery as the request says; when the fee is most of the price and more sets were possible, a tip that
  each further set costs only material and time (give the figure).
- `private_notes`: keep the bridge's lines, add the slicer values and the calculation in one line
  (`0,007 kg × 50 € + 1,48 h × 2 € + 6 € = 9,31 €`).
- Keep it a draft: no `mark_sent`, no email.

## 6. Report

Total, the lines in one short table, and the admin link `https://rechnungen.3dbruckner.de/quotes/<id>/edit`. Offer the
email next (skill `angebot-mail`).
