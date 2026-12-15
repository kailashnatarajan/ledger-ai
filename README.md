# NammaLedger — India-first small-business finance workspace

**A mobile-first Progressive Web App prototype for the FinTech & Commerce track.**

NammaLedger is an independent buildathon prototype that helps a small-business owner organise manually entered income and expenses, estimate GST on a supplied taxable value, prepare an invoice draft, preview receipt images, and learn basic UPI safety practices.

> **Honest scope:** This repository is a front-end MVP. It does not connect to banks, UPI rails, GSTN, the Income Tax Department, or an external AI model. Its “Namma CFO” is a deterministic, local rules-based explainer over the transactions saved in the browser. All ledger data is demo/user-entered data stored in local browser storage.

## Why it matters

Small businesses often keep sales, expenses, bills and tax references in separate places. NammaLedger puts a lightweight daily finance workflow in one phone-friendly interface, without asking users to connect a bank account or share payment credentials.

## Features

- **Business overview:** recorded income, expenses, net movement and recent entries.
- **Manual ledger:** add income/expense entries, categorise them, persist locally and export CSV.
- **GST quick estimator:** calculate a simple tax estimate, with CGST/SGST for intra-state and IGST for inter-state examples.
- **Income-tax reference:** displays a new-regime slab reference for FY 2026–27. This is not a full tax calculator.
- **Invoice draft:** create and print/save a basic invoice preview.
- **SmartScan receipt desk:** select/capture a receipt image and preview it locally. OCR is not implemented.
- **Namma CFO:** transparent rules-based responses about recorded income, expenses and net movement.
- **UPI Shield:** educational checklist and official safety links; it does not inspect or block transactions.
- **PWA basics:** installable manifest, app icon and offline shell cache.

## Run locally

No build tools or package installation are required.

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Start a local static server:

   ```bash
   python -m http.server 8000
   ```

4. Open `http://localhost:8000` in a browser.

You can also open `index.html` directly for most features. Service-worker/PWA installation requires `localhost` or HTTPS.

## Deploy with GitHub Pages

1. Create a GitHub repository, for example `namma-ledger`.
2. Upload `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `README.md` and `LICENSE` to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select `main` and `/(root)`, then save.
6. Wait for the Pages deployment to complete. Open the URL shown by GitHub Pages.
7. On a supported mobile browser, use **Add to Home screen / Install app**.

If deploying to a project subpath, keep the relative asset paths (`./manifest.webmanifest`, `./sw.js`, `./icon.svg`) unchanged.

## Demo flow for judges (2–3 minutes)

1. Open the app on a phone and introduce the problem: small-business money records are fragmented.
2. Add one income entry and two expense entries in **Ledger**.
3. Return to **Overview** and show how the business pulse and totals update.
4. Open **Namma CFO** and ask “Summarise my cash flow”.
5. Open **Tax tools**, calculate a sample GST estimate, and point out that official references are linked.
6. Create an invoice draft and use Print / Save PDF.
7. Show **SmartScan** receipt image preview and explain that OCR is a planned next milestone, not a claimed feature.
8. Finish with **UPI Shield** and its safety checklist.

Use only fictional sample business data in a public demo. Do not enter real customer personal data or confidential financial information.

## Tax and compliance limitations

- The GST tool performs arithmetic on the rate and taxable value entered by the user. It does not decide the legally correct classification or rate for a product/service.
- GST rates, exemptions, place-of-supply rules and invoice particulars must be checked against current official law and notifications.
- The income-tax slab display is a reference, not a final tax computation. Actual liability can depend on income type, deductions, rebate eligibility, surcharge, cess, special rates and the law applicable to the relevant period.
- Do not use this prototype to file returns, issue a legally compliant tax invoice, or make a payment.
- Official references:
  - Income Tax Department: https://www.incometax.gov.in/
  - CBIC GST: https://cbic-gst.gov.in/
  - GST Portal: https://www.gst.gov.in/
  - NPCI UPI overview: https://www.npci.org.in/what-we-do/upi/product-overview
  - National Cyber Crime Reporting Portal: https://cybercrime.gov.in/

## Privacy and security

- Transactions are stored in the browser's `localStorage` on the current device/browser profile.
- There is no authentication, encryption-at-rest layer, server database, backup or multi-device sync.
- Receipt images are previewed using a temporary browser object URL; they are not uploaded by this app.
- Never enter UPI PINs, OTPs, passwords, card details, bank credentials or sensitive customer information.
- Clear this browser's site data to remove locally stored demo transactions.

## Roadmap (not yet implemented)

1. OCR extraction from receipts with user confirmation and confidence indicators.
2. Source-grounded tax Q&A with retrieval, dated citations and official-source prioritisation.
3. Secure backend, authentication, database, audit logs and encrypted backups.
4. Optional authorised accounting/banking integrations with explicit consent and least-privilege access.
5. On-device intelligence for private categorisation and offline insights.
6. Multilingual voice interface with accessibility support.

These are proposed next steps, not current capabilities.

## Technology

- HTML, CSS and vanilla JavaScript
- Browser `localStorage`
- Web App Manifest and Service Worker
- No external runtime dependencies

## Disclaimer

NammaLedger is an independent prototype. It is not affiliated with iQOO, XYRA AI, NPCI, any bank, GSTN or any government department. It is not tax, legal, accounting, investment or financial advice. No qualification or competition outcome is guaranteed.

## License

MIT — see [LICENSE](./LICENSE).
