# Residential PM Dashboard

A dark-theme single-page project management dashboard for tracking residential development progress, budget status, and construction programme.

Designed for property developers and project managers tracking construction milestones, cost commitments, and site activity.

## Live Demo

[https://PolarisFJ.github.io/residential-pm-dashboard](https://PolarisFJ.github.io/residential-pm-dashboard)

## Features

- **KPI Summary Bar** — Forecast Final Cost, Paid to Date, Unpaid Amount, Budget Variance
- **Construction Programme (Gantt)** — Stage-by-stage programme with planned vs actual bars and live today marker
- **Project Period Progress** — Dual donut charts for calendar year and project period elapsed/remaining
- **Facility Status** — Budget donut showing paid, unpaid, variance, and remaining breakdown
- **Site Photo Panel** — Latest site photo with date, weather, and work description
- **Current Stage Summary** — Active construction stage with progress bars and key dates
- **Attention Required** — Upcoming payment due dates with amounts
- **Upcoming Milestones** — Next key inspection and survey dates
- **Action List** — Outstanding next actions for the project manager

## Usage

Open `index.html` directly in a browser, or deploy via GitHub Pages.

No build step required. All dependencies are loaded via CDN:
- [Chart.js 4.4.0](https://cdn.jsdelivr.net/npm/chart.js)
- [Inter font](https://fonts.google.com/specimen/Inter) (Google Fonts)

## Data

All project data shown in this demo is anonymised and representative.
It does not reflect any real project, organisation, or individual.

Regulatory references (BUN, EPA, BCO) are replaced with placeholder values.
Contractor and supplier names are replaced with generic labels (Contractor A, Supplier A).

## Sources

No external data files are required. All demo data is hardcoded in `index.html`.

## License

MIT License — see [LICENSE](LICENSE)
