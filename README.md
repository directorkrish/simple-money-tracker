# Simple Money Tracker

A free, single-file personal money tracker. Open `index.html` in any browser. No sign-up, no server, no tracking: your data stays in your own browser.

## Features
- Income and expense entries by month
- Category budgets with 80% and over-budget warnings
- Add and delete bills, with due-date status
- Spending by category chart
- "Hide amounts" button for privacy
- Export to CSV
- Sample data is fictional; **Reset demo data** restores it

## Use
1. Download ZIP (green **Code** button) and unzip.
2. Double-click `index.html`.
3. Add entries; click a budget limit to change it.

Optional: host free on GitHub Pages (Settings > Pages > Deploy from branch `main`).

## Notes
Data lives in `localStorage` of one browser; clear browser data and it is gone, so use **Export CSV** to back up. Currency symbol is ₹; change `money()` in the script for others.

## License
MIT. Contributions welcome (more languages, charts, bill editing).
