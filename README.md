# Transaction Record Sheet — Century 21 In Town Realty

A fillable, browser-based version of the transaction record sheet. Lives as a single static HTML file, so any hosting that serves a file will work — GitHub Pages is the easy default.

## What's in the box

- Click-to-fill fields with auto-grow on long entries (names, addresses, legal description).
- Date pickers on every date; setting Possession auto-fills Adjustment and Completion if they're empty.
- Sale price and deposit format as currency live (`$1,234,567.89`).
- Commission calculator with the BCREA standard pre-loaded:
  - Gross 7% / 2.5%
  - Listing brokerage 3.78% / 1.35%
  - Cooperating brokerage 3.22% / 1.15%
  - All six rates are editable per deal.
  - GST auto-calculates at 5% in each agent row.
- Mode toggle (Listing side / Buying side / Both) to dim fields you don't have info for.
- Auto-saves a draft locally every keystroke. Nothing leaves your machine.
- "Agent profile" stores your name, brokerage, and default rates.
- Download PDF (one click) or Print → Save as PDF (system dialog) for cleaner output.
- SVG favicon shows in the browser tab.

## Run locally

Double-click `index.html`. That's it.

## Deploy to GitHub Pages

You'll need a GitHub account.

1. Create a new repository on GitHub. Call it whatever you like, e.g. `transaction-sheet`. Make it **Public** (Pages requires it on free accounts) or use a Pro account for private Pages.
2. Upload `index.html` to the repo root. Easiest path: on the repo page, click **Add file → Upload files**, drag `index.html` in, commit.
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, pick **Deploy from a branch**.
5. Set **Branch** to `main` and folder to `/ (root)`. Save.
6. Wait 30–60 seconds. GitHub will publish at `https://<your-username>.github.io/<repo-name>/`.

To update the form later, edit `index.html` in the repo (or upload a new copy) and commit. Pages redeploys automatically.

### Optional: custom domain

In **Settings → Pages**, add a custom domain (e.g. `transactions.yourdomain.com`), then point a `CNAME` record at `<your-username>.github.io` from your DNS host.

## File map

- `index.html` — the form. Drop this into any static host.
- `transaction-record-sheet.html` — identical file, more descriptive filename. Use it for local desktop use.
- `README.md` — this file.

## Notes

- Drafts and your agent profile are stored in `localStorage`, scoped to the URL. A draft saved on `file://` won't appear on the GitHub Pages URL and vice versa.
- If the downloaded PDF ever looks cramped, use the **Print / Save as PDF** button instead — it uses the browser's print engine and tends to handle edge cases more gracefully.
