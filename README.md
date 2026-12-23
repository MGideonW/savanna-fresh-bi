# Savanna Fresh BI — GitHub Pages Edition

This is the static, browser-based conversion of Savanna Fresh BI Version 3.2. It is designed to run on GitHub Pages without Python, Flask, SQLite, Visual Studio, or a server installation.

## Publish on GitHub Pages

1. Create a **public** repository on GitHub, for example `savanna-fresh-bi`.
2. Upload the contents of this folder to the repository root. Make sure `index.html`, `.nojekyll`, `static/`, and `data/` are at the top level.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. Its URL will be shown in Settings → Pages.

## Features retained

- Savanna Fresh executive dashboard and responsive layout.
- Revenue, gross profit, margin, units and transaction KPIs.
- Monthly revenue/profit chart and category contribution chart.
- Inventory reorder monitoring.
- 14-day browser-based sales projection and holdout error estimates.
- Data-quality checks.
- Financial impact, ROI, payback, scenarios and illustrative Monte Carlo simulation.
- CSV, XLSX and XLS import; automatic or manual dataset selection; append/update and replace modes.
- JSON export/backup and restore of original sample data.

## Important architectural differences

This is a static website. It does not run the original Flask APIs, Python pipeline, SQLite database, scikit-learn Linear Regression/Random Forest models, or server-side ETL audit process. Data calculations and imports run in the visitor's browser. Forecasting uses a lightweight JavaScript linear-trend baseline; it is not equivalent to the original Python Random Forest comparison.

Imported data is saved in the visitor's own browser using `localStorage`. It is **not shared** with other visitors, browsers or devices. Clearing browser data can remove those changes. Use **Export current data (JSON)** to back up local changes. The original sample CSV files remain the public starting dataset for each new browser profile.

The public repository exposes its source code and included demonstration data. Do not upload confidential customer information, personal data, passwords, API keys or commercially sensitive records. This edition has no user accounts or server-side access control.

## File structure

- `index.html` — dashboard page.
- `static/style.css` — original dashboard styling.
- `static/app.js` — browser-based analytics and import logic.
- `data/raw/*.csv` — original demonstration datasets.
- `.nojekyll` — tells GitHub Pages to publish the static files directly.

## Dependencies

Chart.js, Papa Parse and SheetJS are loaded from public CDNs. Visitors need an internet connection to load these libraries. No local package installation is required.
