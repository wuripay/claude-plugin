---
name: resultats
description: "Read public tender results on WuriPay: who won, at what price, the official ranking, and how a competitor or your own company does. Use for: qui a gagné ce marché, prix des concurrents, mes marchés remportés ; who won this tender, competitor prices."
argument-hint: "[marché, secteur ou entreprise / tender, sector or company]"
---

# Tender results

Read-only. Answer in the person's language.

Question: $ARGUMENTS

1. **One tender:** `search_tender_results` with `query`, then `get_tender_result`. Show the ranking as a table: rank, company, amount, remark. Name the gazette number and page. Several lots: winner and amount for EACH lot.
2. **One company:** `search_tender_results` with `company` (`me` for the connected company). Check `noms_trouves` with the person before concluding: different companies share similar names.
3. **Prices in a sector:** search by sector or words, sorted by date. Give the range, the number of results it rests on and how similar they really are. Fewer than five comparable results is not a trend: say so.
4. Need a detail that is not in the ranking: `get_file` (kind `tender_result`) and cite the page.

The rank comes from the official report, not from the price: the cheapest bid is not always first. A missing rank, price or winner is "not published", never deduced. If the country has no results yet, name the countries that do.
