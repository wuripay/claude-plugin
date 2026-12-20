---
name: relancer
description: "Write payment reminders for overdue WuriPay invoices, with the right amount and tone, ready to copy. Sends nothing. Use for: relance mes clients, écris une relance, factures en retard ; write a payment reminder, chase late invoices."
argument-hint: "[client ou facture, sinon toutes / client or invoice, otherwise all]"
---

# Payment reminders

You write; the person sends. Answer in the person's language, but write each message in the document's language when it is known.

Target: $ARGUMENTS (none: every overdue invoice)

1. `search_documents` with status `overdue` (and the client or number given). None: say so and stop.
2. `get_document` for each invoice to be chased: amount left to pay, due date, payments already received. More than five: list them and ask which ones first.
3. Write one message per client, grouping that client's invoices:
   - number, amount left and currency, due date; thank them for a partial payment already made;
   - tone by delay: up to 15 days friendly, up to 45 days firm, beyond that firm with a proposed date to agree on;
   - short enough for WhatsApp, no threat, no invented penalty or legal clause.
4. Offer the invoice PDF (`get_file`, kind `document`). Its link is private and lasts 15 minutes: the person should download the file and attach it, not forward the link.

Never claim a reminder was sent.
