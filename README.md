# Conexio: ERP and accounting connector

Conexio by Solution Infomedia.

**Acomba, Avantage, Sage 50: your accounting software, right inside Claude Code.** Conexio is the ERP and accounting
connector that links your AI assistant to your live data: ask your questions and request your entries, without opening
your accounting software or re-entering anything.

What you can do:

- **Create**: customer invoices and supplier invoices, customers, suppliers, products, orders, quotes, payments.
- **Look up**: customers, suppliers, products, invoices, receivables, payments, general ledger.
- **Automate your processes**: enter a received invoice, prepare a quote, invoice a customer, follow up on unpaid
  invoices.

Every creation shows a preview that you confirm before anything is written. Each person signs in with their own Conexio
account and only sees what their permissions allow.

Conexio connects accounting and ERP software to modern applications: Acomba, Avantage, Sage 50, and more systems added
with each release.

Conexio is also available as an API: your developers and automation tools connect to the same data, with the same
licence.

A Conexio subscription, a Conexio user account and the Conexio agent installed next to your accounting software are
required.

## Install in Claude Code

```
/plugin marketplace add SolutionInfomediaProg/conexio-mcp-plugin
/plugin install conexio@solutioninfomedia
```

Then run `/mcp`, choose `conexio`, and sign in with your Conexio account (see "Sign in" below).

## What the plug-in adds

| Component | What it is |
| --- | --- |
| MCP server `conexio` | `https://mcp.conexio.dev/mcp`: your live accounting data. Sign-in with your Conexio account (OAuth, in your browser). No key to copy. |
| MCP server `conexio-kb` | `https://mcp-kb.conexio.dev/api/mcp`: the public Conexio documentation (API guide, and what each accounting system supports, field by field). No sign-in. |
| Skill `/conexio:unpaid-invoices` | Who owes what: unpaid customer invoices, by customer and by age. |
| Skill `/conexio:enter-supplier-invoice` | Enter a received supplier invoice, with a preview you confirm. |
| Skill `/conexio:conexio-api` | For developers: write code against the Conexio API from the documentation, without guessing a field. |

## Sign in

1. Install the plug-in (above), then run `/mcp` in Claude Code.
2. Choose `conexio`, then **Authenticate**. Your browser opens the Conexio portal.
3. Sign in, check what the assistant will be able to do, choose your licence code if you have several, then click
   **Autoriser**.
4. Back in Claude Code, the server shows as connected.

To cut the access: **Applications connectées** in the [Conexio portal](https://app.conexio.dev/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia).

## Without the plug-in

One line adds the server alone:

```
claude mcp add --transport http --scope user conexio https://mcp.conexio.dev/mcp
```

## Examples

- Which invoices from "your customer" are unpaid?
- Create a customer in Acomba for the company "new customer".
- Enter invoice 4521 from "your supplier": $1,250 of office supplies, dated December 3.
- Invoice "your customer": 10 units of product "product code".
- Prepare a quote for "your customer": 10 units of product "product code".

## Help

- Documentation: https://docs.conexio.dev/guides/assistants-ia?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia
- Support: supportprogweb@solutioninfomedia.com, or https://conexio.dev/contact/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia
- Privacy policy: https://conexio.dev/politique-de-confidentialite/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia
- Terms of use: https://conexio.dev/conditions-dutilisation/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia

## Licence

The files of this plug-in are under the MIT licence (see `LICENSE`). Use of the Conexio service is governed by the
Conexio terms of use.

---

## En français

Conexio par Solution Infomedia.

**Acomba, Avantage, Sage 50 : votre logiciel comptable, directement dans Claude Code.** Conexio est le connecteur ERP et
comptable qui relie votre assistant IA à vos vraies données : posez vos questions et demandez vos écritures, sans ouvrir
votre logiciel comptable ni ressaisir quoi que ce soit.

- **Créer** : factures clients et factures fournisseurs, clients, fournisseurs, produits, commandes, soumissions,
  paiements.
- **Consulter** : clients, fournisseurs, produits, factures, comptes à recevoir, paiements, grand livre.
- **Automatiser vos processus** : entrer une facture reçue, préparer une soumission, facturer un client, faire le suivi
  des factures impayées.

Chaque création passe par un aperçu que vous confirmez avant l'écriture. Chaque personne se connecte avec son propre
compte Conexio et ne voit que ce que ses droits permettent.

Un abonnement à Conexio, un compte d'usager Conexio et l'agent Conexio installé près de votre logiciel comptable sont
requis.

Connexion : `/mcp` dans Claude Code, choisir `conexio`, puis **Authenticate** ; le portail Conexio s'ouvre dans votre
navigateur, vous cliquez **Autoriser**. Aucune clé à copier.
