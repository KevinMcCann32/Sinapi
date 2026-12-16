# Sinapi — Foundation v0.1.0
Small seeds. Lasting wealth.

## Deploy to GitHub Pages
1. Extract the ZIP. Create a GitHub repository named `sinapi`.
2. In the repository choose Add file > Upload files. Upload the extracted contents, keeping `index.html` at the repository root and the `assets` directory intact. Commit to main.
3. Open Settings > Pages. Choose Deploy from a branch, main, / (root), and Save.
4. Open the published URL displayed by GitHub Pages when deployment completes.

## Local testing
Open index.html in a modern browser, or run `python -m http.server 8000` from the extracted directory and visit http://localhost:8000. HTTP localhost is preferred because file URL storage behavior varies.

## Features
Manual accounts, transactions, journal entries and savings goals with create/edit/delete; dashboard with computed net worth and current-month cash flow; daily reflection prompts; local storage; JSON backup/import/reset; responsive layout. USD only. Account balances and transactions are independent manual records. Goal balances do not automatically affect accounts. Initial data is fictional. No historical net-worth tracking or bank integration yet.

## Security
Public prototype only. Do not enter actual financial information. Local storage and JSON exports are not encrypted. No authentication or cloud sync. Clearing browser data can erase records. Never commit exports, credentials or personal records to GitHub. Hosting eligibility and settings depend on your GitHub plan.

## Next steps
Authentication, database access policies, secure data persistence, automated tests, accessibility review, and historical snapshots before real financial use.
