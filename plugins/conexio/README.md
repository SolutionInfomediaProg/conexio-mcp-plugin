<p align="center">
  <img src="https://raw.githubusercontent.com/SolutionInfomediaProg/conexio-mcp-plugin/main/images/schema-conexio-ia-en.png" alt="Claude, Claude Code, ChatGPT, Copilot, Grok, Cursor and your automations connected through Conexio to Acomba, Avantage, Sage 50, QuickBooks, Servicentre, Servex and SQL databases" width="100%">
</p>

# Conexio for Acomba

**Acomba, Avantage, Sage 50: your accounting software, right inside Claude Code.** Conexio is the ERP and accounting
connector that links your AI assistant to your live data: ask your questions and request your entries, without opening
your accounting software or re-entering anything.

Conexio by Solution Infomedia. [Français plus bas](#en-français--conexio-pour-acomba).

## Install in Claude Code

```
/plugin marketplace add SolutionInfomediaProg/conexio-mcp-plugin
/plugin install conexio@solutioninfomedia
```

Then run `/mcp`, choose `conexio`, and sign in with your Conexio account. Your browser opens the Conexio portal: check
what the assistant will be able to do, choose your licence code if you have several, and click **Autoriser**. No key
to copy.

Prefer the server alone, without the plug-in?

```
claude mcp add --transport http --scope user conexio https://mcp.conexio.dev/mcp
```

## What you can ask

Anything, in your own words. The assistant works with everything Conexio exposes for your accounting software, not
with a fixed list of commands:

- **Create**: customer invoices and supplier invoices, customers, suppliers, products, orders, quotes, payments.
- **Look up**: customers, suppliers, products, invoices, receivables, payments, general ledger.
- **Automate your processes**: enter a received invoice, prepare a quote, invoice a customer, follow up on unpaid
  invoices.

A few examples, with Acomba:

- Which invoices from "your customer" are unpaid?
- Create a customer in Acomba for the company "new customer".
- Enter invoice 4521 from "your supplier": $1,250 of office supplies, dated December 3.
- Invoice "your customer": 10 units of product "product code".
- Prepare a quote for "your customer": 10 units of product "product code".

Every creation shows a preview that you confirm before anything is written. Each person signs in with their own Conexio
account and only sees what their permissions allow.

Conexio connects accounting and ERP software to modern applications: Acomba, Avantage, Sage 50, and more systems added
with each release. What each system supports, entity by entity: [supported systems](https://docs.conexio.dev/systemes?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia).

## What the plug-in adds

| Component | What it is |
| --- | --- |
| MCP server `conexio` | Your live accounting data: every read and every write above goes through it. Sign-in with your Conexio account (OAuth, in your browser). |
| MCP server `conexio-kb` | The public Conexio documentation: the API guide, and what each accounting system supports, field by field. No sign-in. |
| Skills | Three ready-made recipes for frequent tasks. They are shortcuts, not the limit of what you can ask. |

The three skills:

- `/conexio:unpaid-invoices`: who owes what, by customer and by age.
- `/conexio:enter-supplier-invoice`: enter a received supplier invoice, with a preview you confirm.
- `/conexio:conexio-api`: for developers, write code against the Conexio API from the documentation, without guessing a
  field.

## Prefer to code against the API?

Conexio is also available as a REST API: your developers and automation tools connect to the same data, with the same
licence.

- Code examples: [conexio-showcase](https://github.com/SolutionInfomediaProg/conexio-showcase) and
  [code.conexio.dev](https://code.conexio.dev/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia)
- API documentation: [docs.conexio.dev](https://docs.conexio.dev/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia)

## What you need

A Conexio subscription, a Conexio user account and the Conexio agent installed next to your accounting software are
required. To cut the access of an assistant at any time: **Applications connectées** in the
[Conexio portal](https://app.conexio.dev/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia).

## Help

- [Documentation](https://docs.conexio.dev/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia)
- [Contact us](https://conexio.dev/contact/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia), or write to supportprogweb@solutioninfomedia.com
- [Privacy policy](https://conexio.dev/politique-de-confidentialite/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia)
- [Terms of use](https://conexio.dev/conditions-dutilisation/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia)
- [conexio.dev](https://conexio.dev/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia)

## Licence

The files of this plug-in are under the MIT licence (see `LICENSE`). Use of the Conexio service is governed by the
[Conexio terms of use](https://conexio.dev/conditions-dutilisation/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia).

---

## En français : Conexio pour Acomba

**Acomba, Avantage, Sage 50 : votre logiciel comptable, directement dans Claude Code.** Conexio est le connecteur ERP et
comptable qui relie votre assistant IA à vos vraies données : posez vos questions et demandez vos écritures, sans ouvrir
votre logiciel comptable ni ressaisir quoi que ce soit.

Conexio par Solution Infomedia.

<p align="center">
  <img src="https://raw.githubusercontent.com/SolutionInfomediaProg/conexio-mcp-plugin/main/images/schema-conexio-ia-fr.png" alt="Claude, Claude Code, ChatGPT, Copilot, Grok, Cursor et vos automatisations branchés par Conexio sur Acomba, Avantage, Sage 50, QuickBooks, Servicentre, Servex et vos bases SQL" width="100%">
</p>

### Installer dans Claude Code

```
/plugin marketplace add SolutionInfomediaProg/conexio-mcp-plugin
/plugin install conexio@solutioninfomedia
```

Tapez ensuite `/mcp`, choisissez `conexio` et connectez-vous avec votre compte Conexio : le portail Conexio s'ouvre dans
votre navigateur, vous cliquez **Autoriser**. Aucune clé à copier.

### Ce que vous pouvez demander

Tout, dans vos mots. L'assistant travaille avec tout ce que Conexio offre pour votre logiciel comptable, pas avec une
liste fixe de commandes :

- **Créer** : factures clients et factures fournisseurs, clients, fournisseurs, produits, commandes, soumissions,
  paiements.
- **Consulter** : clients, fournisseurs, produits, factures, comptes à recevoir, paiements, grand livre.
- **Automatiser vos processus** : entrer une facture reçue, préparer une soumission, facturer un client, faire le suivi
  des factures impayées.

Chaque création passe par un aperçu que vous confirmez avant l'écriture. Chaque personne se connecte avec son propre
compte Conexio et ne voit que ce que ses droits permettent.

Conexio relie les logiciels comptables et ERP aux applications modernes : Acomba, Avantage, Sage 50, et d'autres
systèmes qui s'ajoutent au fil des versions. Ce que chaque système supporte :
[systèmes supportés](https://docs.conexio.dev/systemes?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia).

Les trois skills du plug-in (`/conexio:unpaid-invoices`, `/conexio:enter-supplier-invoice`, `/conexio:conexio-api`) sont
des raccourcis pour des tâches fréquentes, pas la limite de ce que vous pouvez demander.

### Vous préférez coder avec l'API ?

Conexio existe aussi en API : vos programmeurs et vos outils d'automatisation se branchent aux mêmes données, avec la
même licence. Exemples de code : [conexio-showcase](https://github.com/SolutionInfomediaProg/conexio-showcase) et
[code.conexio.dev](https://code.conexio.dev/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia). Documentation : [docs.conexio.dev](https://docs.conexio.dev/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia).

### Ce qu'il faut

Un abonnement à Conexio, un compte d'usager Conexio et l'agent Conexio installé près de votre logiciel comptable sont
requis.

### Aide

[Documentation](https://docs.conexio.dev/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia) · [Nous joindre](https://conexio.dev/contact/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia) ·
[Politique de confidentialité](https://conexio.dev/politique-de-confidentialite/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia) ·
[Conditions d'utilisation](https://conexio.dev/conditions-dutilisation/?utm_source=claude-code&utm_medium=fiche-magasin&utm_campaign=magasins-ia)
