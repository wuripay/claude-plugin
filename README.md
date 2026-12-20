# WuriPay for Claude

Your invoices, quotes, clients and public tenders, directly in Claude. Ask in your own words: Claude prepares, you review, and nothing is sent without you.

*[Version française plus bas](#en-français)*

## Install

In Claude Code:

```
/plugin install wuripay --marketplace wuripay/claude-plugin
```

Or from your terminal:

```bash
claude plugin install wuripay --marketplace wuripay/claude-plugin
```

Then run `/mcp`, pick **wuripay** and choose **Authenticate**. Your browser opens WuriPay, where you choose what Claude may do. There is no key to copy.

You need a WuriPay account with an active subscription, yours or your company's. The 7-day free trial includes 15 view-only requests.

## What you can do

| Skill | Use it to |
|---|---|
| `/wuripay:facturer` | Prepare an invoice, proforma, quote, purchase order or delivery note, from a request or a file |
| `/wuripay:bilan` | See what you collected, what you are owed and what is overdue |
| `/wuripay:relancer` | Write payment reminders, ready to copy |
| `/wuripay:marches` | Find open public tenders that fit your company and read the official notice |
| `/wuripay:resultats` | See who won a tender, at what price, with the official ranking |

There are no commands to memorize: Claude picks the right skill from your request.

```
> A proforma for Sahel Énergie: 10 panels at 95,000
> Who owes me money, and since when?
> Which solar tenders close this month in Burkina Faso?
> Who won the latest borehole contracts, and at what price?
```

Tender results currently cover Burkina Faso.

## Your data

- You sign in on wuripay.com. Claude never sees your password.
- You choose between **view only** and **view and prepare**. Everything Claude creates is a draft.
- Claude cannot send a document, record a payment or delete anything.
- A team member only reaches what their role allows in the company.
- Download links are private and expire after 15 minutes.
- Disconnect an assistant at any time in WuriPay, under **API › Connected agents**. It takes effect immediately.

[Help](https://wuripay.com/en/assistants-ia) · [Privacy policy](https://wuripay.com/confidentialite) · Questions: hello@wuripay.com

## En français

Vos factures, vos devis, vos clients et les appels d'offres, directement dans Claude. Demandez avec vos mots : Claude prépare, vous relisez, rien ne part sans vous.

**Installer**, dans Claude Code :

```
/plugin install wuripay --marketplace wuripay/claude-plugin
```

Tapez ensuite `/mcp`, choisissez **wuripay** puis **Authenticate** : votre navigateur ouvre WuriPay, où vous choisissez ce que Claude peut faire. Il n'y a aucune clé à copier. Il faut un compte WuriPay avec un abonnement actif, le vôtre ou celui de votre société. L'essai gratuit de 7 jours comprend 15 demandes, en consultation.

| Commande | Pour |
|---|---|
| `/wuripay:facturer` | Préparer une facture, une proforma, un devis, un bon de commande ou un bordereau |
| `/wuripay:bilan` | Voir ce qui est encaissé, ce qu'on vous doit et ce qui est en retard |
| `/wuripay:relancer` | Écrire les relances de vos clients, prêtes à copier |
| `/wuripay:marches` | Trouver les marchés ouverts qui vous correspondent et lire l'avis officiel |
| `/wuripay:resultats` | Savoir qui a gagné un marché, à quel prix, avec le classement officiel |

Claude ne peut ni envoyer un document, ni enregistrer un paiement, ni supprimer. Vous coupez l'accès quand vous voulez dans WuriPay, rubrique **API › Agents connectés**. Les résultats de marchés couvrent pour l'instant le Burkina Faso.

[Aide complète](https://wuripay.com/assistants-ia) · [Politique de confidentialité](https://wuripay.com/confidentialite)
