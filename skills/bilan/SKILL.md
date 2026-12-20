---
name: bilan
description: "Business overview from WuriPay: collected, still owed, overdue, unanswered quotes, and what to do first. Read-only. Use for: fais le point, combien on me doit, mes impayés, mon chiffre ; how is my business doing, who owes me money."
argument-hint: "[période, ex. ce mois-ci / period, e.g. this month]"
---

# Business overview

Read-only. Answer in the person's language.

Period requested: $ARGUMENTS (none: since the beginning)

1. `get_business_summary`, with `from` and `to` when a period is given. State the period in the answer.
2. `search_documents` with status `overdue`, then `unpaid`.
3. Report, in this order:
   - collected, still owed, overdue: one amount per currency, never added across currencies;
   - who owes the most and since when, as a short table: client, number, amount left, due date;
   - quotes and proformas with no answer.
4. End with at most three concrete actions, most urgent first.

Use WuriPay's figures as returned; do not recompute them. If the list is longer than what was returned, say how many are not shown. If a figure is refused because of the person's rights in the company, say so.
