---
name: facturer
description: "Prepare a WuriPay invoice, proforma, quote, purchase order or delivery note from a request, a price list or a file. Use for: fais une facture, un devis, une proforma, un bon de commande, un bordereau ; make an invoice, a quote ; turn this quote into an invoice."
argument-hint: "[client, articles, prix / client, items, prices]"
---

# Prepare a document

Answer in the person's language. Everything you create is a DRAFT: the person reviews and sends it from WuriPay.

Request: $ARGUMENTS

1. **Type.** Invoice only if the person says "facture" / "invoice". Otherwise a proforma. A quote or proforma the client has accepted becomes an invoice with `convert_to_invoice`, never by retyping it. A delivery note comes from an existing invoice with `create_delivery_note`.
2. **Client.** `search_clients`. Several close names: ask which one. None: say so, and ask before `create_client`; for a company, ask for its trade, country, legal identifiers and contact person in a single question.
3. **Lines.** Take descriptions, quantities, units and prices exactly as given. From a file, read it and pass every line; never drop, merge or round one. A missing price or quantity is asked for, never guessed.
4. **Preview.** Call `preview_document`. WuriPay computes margin, discounts, tax and totals: never compute them yourself. Show the lines, the tax and the total with its currency, plus any warning or similar document it returns.
5. **Agreement.** Wait for a clear yes to this preview. If anything changes, preview again.
6. **Create.** `create_document` with exactly the previewed parameters. Give the number, the total and the link. Offer the PDF (`get_file`, kind `document`).

If WuriPay refuses, pass on its reason and let the person decide. Sending, recording a payment, deposit invoices and deletion are done in WuriPay: say so instead of trying.
If the write tools are missing, access is view-only: tell the person to reconnect WuriPay and allow preparation of documents.
