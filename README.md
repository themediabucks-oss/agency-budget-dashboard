# TMB Finance

A responsive, self-contained, no-build agency finance dashboard written in plain HTML/CSS/JavaScript. The pie, grouped-bar and line charts use an inline SVG renderer. There are no canvas charts, CDN dependencies, external fonts or required chart libraries. Signed out, records remain in this browser's localStorage. Optional email-account sync uses Firebase Authentication and Firestore REST APIs via plain fetch, with no SDK or runtime CDN. No real financial data or account credentials are included in this package.

## Run
Serve `index.html` on any static HTTPS host. No installation or build step. Load fictional sample data with the footer button. Clear all data removes records after confirmation. A new browser starts empty; sample data is opt-in.

## Overview records and phone layout
Overview includes selected-month income and expense tables, with date, source/category, amount and total. Tracked received retainers are included once. These tables use the same month and currency as the summary cards. At phone widths, tables become labeled stacked record cards without horizontal scrolling; forms and Meta cards stack, and controls have comfortable touch heights.

## Local JSON backups
Export data downloads a single TMB-Finance-backup-YYYY-MM-DD.json file containing income, expenses, retainer clients and receipts, savings goals and contributions, and currency settings. Keep backups private. Import data selects this file locally, validates its format and records (5 MB limit), then presents a Replace current data confirmation. Cancel leaves existing records unchanged. Confirmation replaces the current dashboard's records; export first if needed. When signed in, that replacement also syncs to the current account. Exported JSON excludes session tokens and secrets. Signed-out backups can be moved between devices manually. Exported currency is restored; the reporting month defaults to the current month when the app opens.

## Display currency
The header's Display currency selector supports USD ($), INR (₹), EUR (€) and GBP (£). Switching updates amounts, form labels, chart axes/titles, category totals, Meta ads tracking, goal plans and copied summaries. It changes display labels and symbols only: no exchange-rate conversion. The selected currency is saved with local records.

## Features
- Overview: monthly income, expenses, remaining balance; Meta ads spend and reimbursements; spending pie, six-month revenue/expense bars, cumulative savings line; text equivalents and copyable monthly summary.
- Income: date, client/source, payment type, category, amount and notes; monthly totals. Choose Regular client / project income or Meta ads reimbursement. Fixed retainers use the dedicated received toggles, not manual income.
- Fixed client retainers in Income: add, edit and remove clients; monthly amount, synchronized month selector, due date on the 10th, received toggles, and frosted red overdue rows after the 10th. Received retainers count once toward income. Expense summary includes retainers due, received and outstanding.
- Expenses: table with date, expense type, category, amount and notes; category totals; statement import with editable review. Choose Regular agency expense or Meta ads spend.
- Savings: named goals, target amounts, deadlines, recorded contributions, progress percentage, monthly target plan and remaining pace.

## Meta ads budgets
Overview sums the selected month's expenses tagged Meta ads spend and income tagged Meta ads reimbursement. Net difference = tagged spend minus tagged reimbursements. A positive difference is the agency's out-of-pocket amount; a negative difference means clients have reimbursed more than recorded spend. These entries remain included in ordinary income/expense totals and charts, not counted twice. This is an aggregate monthly tracker, not per-client invoice matching or a lifetime receivable ledger. Changing months changes this card's scope.

Fictional sample data has 1,200 Meta ads spend and 900 reimbursed per month, showing 300 out of pocket. Sample clients are Atlas Creative (3,000 received) and Northstar Studio (2,000 unpaid): retainers due 5,000, received 3,000, outstanding 2,000. Total income including reimbursement is 3,900. Other expenses total 1,250, giving total expenses 2,450 and remaining balance 1,450. Select the previous month to see Northstar's red overdue row; the current month is not overdue on the 10th itself.

## Retainer accounting
Mark a retainer received in Income for the selected month. A single receipt per client/month is derived into income dated the 10th; unchecking removes that income. Received name and amount snapshots are preserved when the client template changes. Editing an unpaid client's amount changes its scheduled amount for selected historical or future months too; this is a simple fixed schedule, not a versioned invoicing ledger. Removing a client archives it from unpaid schedules while preserving received history. The remove button asks for a second confirmation click.

Manual categories containing “retainer” are blocked for new income. Existing manual records are retained. If an existing manual retainer has the same client/source name and selected month, the toggle asks for that record to be removed first. Mislabelled or differently named legacy records cannot be automatically reconciled: review those before marking received. Income totals, bars and monthly summaries include tracked receipts once. Retainer month and header reporting month are synchronized. Due date is always the 10th; unpaid rows turn red only when the local current date is later than that date.

## Import format
One expense per line: `YYYY-MM-DD, description, amount` (or tabs). No currency symbols or thousands separators. Negative values become positive expenses. Dates, descriptions, categories, amounts and expense tags can be edited before saving; individual lines can be skipped. Descriptions mentioning Meta, Facebook or Instagram suggest Meta ads spend; review this suggestion. Enter credits under Income. Invalid lines are reported and skipped. Reimporting a line creates a duplicate: no reconciliation or deduplication is implemented.

## Calculation notes
Budget remaining = monthly income minus monthly expenses. Savings contributions are tracked separately and do not reduce that balance. The savings chart sums recorded contributions cumulatively, not interest or market value. Goal months = ceil(days until deadline / 30.4375), minimum one for future deadlines. Plan = target / months; remaining pace = max(target - contributions, 0) / months. Overdue unfinished goals show a warning instead of division by zero. Charts redraw when data, month, display currency or viewport size changes. Hovering graphic marks on desktop gives native tooltips; text totals accompany the charts.

## Privacy and durability
There is no bank connection or app analytics. Optional sync uploads the signed-in user's dashboard to Firebase. localStorage, including the signed-in session tokens, is not encrypted. Avoid shared devices: sign-out removes this browser's active session, but its per-user offline records remain stored. Clearing site data removes local records and session tokens; unsynced changes are lost. Signed-out guest records are separate on each device. Existing local records use the same storage key as earlier versions and are retained; older untagged entries are treated as regular entries for Meta totals. Assigning Meta tags does not retroactively classify older records.

## Optional email-account sync
Choose **Sign up or sign in**, enter an email and a unique secret (password, at least six characters), then **Create account**. On another device choose **Sign in** with the same email and secret. This is a separate email/password Firebase account, not Google social sign-in. **Reset secret by email** requests Firebase's password-reset email. The app does not keep the typed secret; Firebase ID/refresh tokens are kept in localStorage for the active account and refreshed automatically.

Any visitor can create their own account. A new account starts empty, even when the guest dashboard has records. Load sample data is opt-in. Each UID has a separate local offline copy and one Firestore document at `users/{uid}/data/dashboard`. Sign-out restores the browser's guest dashboard, not another user's data. To deliberately migrate existing guest records: export while signed out, sign in, then import and confirm. Never import another person's records into an account without permission.

Authentication uses the official Identity Toolkit `accounts:signUp`, `accounts:signInWithPassword`, `accounts:sendOobCode` and Secure Token refresh REST endpoints. Firestore GET/PATCH calls carry a Firebase ID token. The public web API key identifies the Firebase project; it is not an administrator credential. No Firebase SDK, external script, analytics SDK or runtime CDN is required by the app. The hosting provider may add its own platform scripts independently.

The document stores a JSON payload, schema version and client updatedAt milliseconds. The newest timestamp wins for the entire dashboard, not individual entries: simultaneous edits can replace one another. PATCH uses Firestore updateTime/exists preconditions and retries conflicts after re-reading. Keep device clocks accurate. Local edits are retained offline and retried when connectivity/focus returns, every 60 seconds while visible, or with **Sync now**. The app itself must already be loaded; this is not an installable offline PWA. Check the sync status before closing. Signing out before a pending save reaches Firebase leaves that change only in the account's offline copy until a later sign-in on this browser.

Cloud payloads are limited by the app to 850,000 UTF-8 bytes; larger dashboards remain local and show a warning. Export JSON backups regularly. Cloud access failures never intentionally erase local records. Clearing data while signed in syncs an empty dashboard to that account on other devices. Do not treat sync as versioned backup.

Required Firestore rules (configured outside this app):
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```
Email/password must be enabled for Firebase project `tmb-dashboard`. These rules also protect REST requests. The implementation never uses open/public rules or an administrator key. Testing covered own-account write/read success and unauthenticated/other-UID write denial; this is not a comprehensive security audit. Password-reset email delivery is not part of the automated test. Test credentials and tokens are never included in this source package.

Official references: https://firebase.google.com/docs/reference/rest/auth and https://firebase.google.com/docs/firestore/use-rest-api

## Recurring invoice generation
In Income > Fixed client retainers, each client has a Recurring invoice on/off toggle and a Day of month (1–31, default 1). Existing clients start off. Schedules are stored on the retainer row in the current user's data, including private sync and JSON backups. Archived clients are excluded.

In Invoices, select the service month and click **Generate recurring**. This is a manual one-click action, not a background scheduler. For the current month, only enabled clients whose recurring day is no later than today's local day are eligible. Past months include all enabled clients; future months generate nothing. A day such as 31 does not arrive in a shorter current month; that month can be generated after it becomes a past month.

Each generated invoice uses the client's fixed retainer as a single editable-in-draft service description snapshot, requests the full amount, is postpaid and due on the 5th of the following month, and advances the invoice number while avoiding numbers already in history. Saved recurring invoices appear in history for View / reprint and separate PDF saving, with the usual `[client]_Invoice_[MonYYYY]` filename. Existing client/month history is skipped (client ID where available, otherwise trimmed case-insensitive client name), including invoices made manually or by the older batch action. The result lists generated and skipped clients/reasons. A second click does not create duplicates in the current history. Last-write-wins whole-dashboard sync is unchanged; concurrent offline devices are not a transactional invoicing system. Nothing is sent by email, Telegram or any other channel.

Save a sender name in Invoice settings before generating. Review client details and amounts in history before printing; recurring generation does not add income or mark a retainer received. Automated checks used two fictional clients with days 1 and 20: on December 11 only day 1 generated; November generated both with December 5 due dates; repeat clicks generated none. Phone layout was checked at 390px.

## Invoices
The Invoices tab creates postpaid service invoices without marking income received. First open Invoice settings, enter and save the sender/contact/address and payment information, and choose the next positive invoice number. These fields start blank; no real payment details from the reference PDFs are in this source. Settings, invoice history and optional images are part of the current user's private synced dashboard and JSON backups. Guest settings remain local-only. A new account does not inherit guest invoice details.

Select a client and service month, then Load client income. Matching income entries for that client/month become editable lines. When none exist, the active client's fixed retainer is used instead. Add, edit or remove service lines and extras such as travel. Review Bill To name/address, invoice date and number. Payment due defaults to the 5th of the following month (December 2026 becomes 5 January 2027) and is editable. Payment Requested defaults to the full service total; a smaller amount shows Total Payable, Balance and an optional payment note. This is an invoice snapshot, not a receivables or tax ledger.

Preview invoice does not save history. Download PDF saves the numbered snapshot and increments the counter, then opens the browser's native print dialog. Choose A4 / Save as PDF, disable browser headers and footers, and enable background graphics for the dark THANK YOU footer. On iPhone use the system Print / Share controls to save the PDF. The document title suggests `[client]_Invoice_[MonYYYY]`, for example `Northstar_Studio_Invoice_Dec2026.pdf`; browser/system save dialogs may allow changing the filename. Back to dashboard restores the app title. View / reprint in history reuses the saved snapshot without advancing the counter.

Generate all for the month creates review cards for every active client with a positive retainer. It uses the retainer amount, postpaid due date and sequential numbers. Review Bill To addresses, due dates, descriptions and requested amounts, then Save all reviewed invoices. Each saved history entry has its own View / reprint action and separately named PDF. Nothing is emailed, and batch generation does not open many print dialogs automatically. Avoid generating the same month twice without reviewing existing history; no automatic duplicate-month reconciliation is implemented.

Optional logo and signature inputs accept PNG/JPEG/WebP up to 10 MB. Images are decoded and compressed locally: logo up to 400 pixels wide, signature up to 600 pixels wide, with an individual data-URL limit of 45,000 characters. Compressed images are stored once in the account's invoiceAssets dictionary and reused by invoice snapshots. Removing an image from new invoices preserves old saved invoices. Historical image versions remain in backups; use restrained image sizes and monitor the existing 850,000-byte cloud payload limit. Export backups regularly.

The A4 layout follows the supplied references: INVOICE and date at right, Bill To at left, Description/Amount columns, right-aligned totals, payment information, sender/signature block and dark THANK YOU footer. Reference branding/QR codes and private details are not copied. Roboto regular (400) and bold (700) are embedded as compact WOFF2 data URLs inside index.html. Both the dashboard and invoice layout use `Roboto, Arial, sans-serif`, with no runtime font/CDN request. The embedded subset covers basic Latin letters, numbers, common punctuation and the rupee symbol; characters outside that subset can use the sans-serif fallback. Both embedded weights were loaded and checked in the published browser page. The complete index.html remains well below the 500,000-character publishing cap. Long invoices can span more than one printed page; review print preview before sending. Desktop A4 and a 390px-wide browser layout were checked; physical iPhone PDF saving was not tested.

## Optional GitHub Pages deployment
GitHub publishing is deferred at the owner's request. This package is not a GitHub repository or enabled Pages site. When ready, create public `agency-budget-dashboard`, upload index.html and README.md to main, then Settings > Pages > Deploy from a branch > main > /(root) > Save. Allow a few minutes for deployment.
