---
name: enter-supplier-invoice
description: Enter a received supplier invoice (or credit note) in the accounting software (Acomba) through Conexio, with a preview the user confirms before anything is written. Use when the user gives a supplier invoice to enter - typed, from a PDF or from a file - or says in French « entre la facture de <fournisseur> », « facture fournisseur », « compte à payer ».
---

# Enter a supplier invoice (facture fournisseur)

Writes go through the `conexio` MCP server, always in two steps: a preview, then the write after the user's yes.
Reply in the user's language.

1. Call `conexio_list_connections` first and pick the accounting connection. Several candidates: ask.
2. Read what the write expects: `conexio_search_capabilities` (query "supplier invoice"), then
   `conexio_describe_capability` on the supplier invoice creation. Never guess a field.
3. Gather only what the user alone knows: the supplier, the invoice number, the date, the lines (what, and the amount
   BEFORE taxes), the total on the paper invoice. If the invoice is a file, read it and show what was read.
4. Identify the supplier in its record (`conexio_query_records` on `Supplier`). Several candidates: name them and ask
   which one. A general ledger account is a business choice: take the one the supplier's record or the user gives,
   never a guess.
5. Call `conexio_prepare_create`. It writes nothing. Show the preview as returned: supplier, lines, accounts, taxes,
   total. If the total differs from the paper invoice, say it and stop.
6. Call `conexio_commit_change` ONLY after the user's explicit yes to that preview. Then give the number returned by the
   accounting software.

Rules the server enforces, to explain rather than work around: a duplicate invoice is refused; nothing is deleted or
modified after the write (a mistake is corrected with a credit note); the user's own Conexio permissions apply.
