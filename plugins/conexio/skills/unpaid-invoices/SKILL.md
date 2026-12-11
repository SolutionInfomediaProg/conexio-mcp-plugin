---
name: unpaid-invoices
description: Unpaid customer invoices and receivables from the accounting software (Acomba, Avantage, Sage 50) through Conexio - who owes what, by customer and by age, and the follow-up list. Use when the user asks which invoices are unpaid, what a customer owes, for an aged receivables summary, or in French for « factures impayées », « comptes à recevoir », « qui nous doit quoi ».
---

# Unpaid invoices (comptes à recevoir)

Answer from the live accounting data, through the `conexio` MCP server. Reply in the user's language.

1. Call `conexio_list_connections` first. Pick the accounting connection (Acomba, Avantage, Sage 50). Several
   candidates: ask the user which one. Follow the instructions each connection carries.
2. If the question names a customer, identify the customer first: `conexio_query_records` on `Customer`, by exact name
   or number, or a word that starts the same. Several candidates: name them and ask which one. Add nothing up before
   that. Keep the customer's key and search by the key afterwards.
3. Read the parameters of the invoices report with `conexio_describe_capability` (`report:invoices`), then run it with
   `conexio_run_report`: unpaid only, with no period, and the summary when the user wants the balance by age and by
   customer.
4. Totals come from the server. Do not recompute them. Quote invoice numbers and dates as returned.
5. Say what was retained: the connection, the customer and its number, the date of the reading.
6. Nothing found: say so and offer to widen the search. Never invent an invoice, an amount or a customer.

If the user then wants to record a payment received on one invoice, Conexio offers it as a write: show the preview
(`conexio_prepare_action`), and write (`conexio_commit_change`) only after the user's explicit yes to that preview.

If the server answers that the Conexio agent is offline, explain it (the Windows service next to the accounting
software does not answer), give the help links returned, and do not retry in a loop.
