# PRASANNA GST BILLING

A mobile-friendly, single-page **GST Billing & Business Management Suite** built with HTML, Tailwind CSS, Chart.js, and Lucide Icons. Includes a Tamil Nadu e-Sevai application tracker (for service-centre reference only; official certificates are issued exclusively by TNeGA at `tnesevai.tn.gov.in`).

## Features
- **Unique Animated Splash Screen & Custom Brand Logo** (replayable from Settings)
- **Quick Bill (2-Step Mobile Flow):** Edit Bill & Live A4 Preview with sticky checkout bar
- **Boxed A4 Tax Invoice:** Supports both **Sample Bill / Film Trade Format** (12 columns) and **Standard GST Format** (7 columns) with print-safe grey headers, CGST/SGST/IGST breakdown, and amount in words
- **WhatsApp Bill Share & Copy Summary:** Share formatted invoice summaries directly via WhatsApp
- **Company Logo Upload:** Override the default logo directly from **Settings → Company Profile**
- **Vyapar-Style Business Modules:** Sales, Estimates/Quotations, Purchase Bills (auto stock-in + ITC), Cashbook/Daybook, Items/Inventory with Barcode/SKU scan, Parties, Expenses, and GST Reports
- **Local Storage + JSON Backup/Restore:** All data stays in your browser—use **Settings → Backup JSON** regularly

## Deploy on GitHub Pages (Free Live Link)
1. Create a new **Public** repository on GitHub (e.g. `prasanna-gst-billing`).
2. Extract `prasanna-gst-billing-github.zip` and upload all files (`index.html`, `logo.png`, `manifest.json`, `README.md`, `.nojekyll`) to the root of the repository.
3. Commit the changes.
4. Go to **Settings → Pages → Source**, choose **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
5. Within 1–2 minutes your live app URL (`https://<your-username>.github.io/<repo-name>/`) will be ready!

## Notes
- Data is stored locally in the browser (`localStorage`), with no backend server required.
- Tailwind CSS, Chart.js, and Lucide Icons load via CDN, so an internet connection is needed on first load.
