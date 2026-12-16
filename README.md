# Sinapi v0.2.1
Replace index.html in the existing GitHub Pages repository after exporting a JSON backup. Same storage key; older backups gain an empty bills array.

Analytics: monthly income, expenses, category breakdown and recorded net-worth chart. Bills: manual recurring reminders, monthly equivalents and advance due date (no automatic posting). Reconciliation: optional transaction-account link, with reversal on edits/deletion. Link only transactions not already included in balances. Transfers and principal payments are unsupported. Do not use real financial data; local storage is unencrypted.

Test with fictional data: create asset $100, link $20 expense (balance $80), edit to $30 ($70), delete ($100). Check analytics, bills, snapshots, refresh and backup import. Browser testing remains pending.
