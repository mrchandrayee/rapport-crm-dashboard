# rapport — CRM & Revenue Workspace

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/rapport-crm-dashboard/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A responsive, standalone frontend reconstruction of the uploaded 17.17-second screen recording (720 × 1280, 30 fps).

## Run locally
1. Extract `rapport-crm-dashboard.zip`.
2. Open `index.html` in a modern browser.
3. No npm install, build step, API key or server is required.

Optional local server:
```bash
python3 -m http.server 8000
```
Open `http://localhost:8000`.

## Screens reconstructed from the recording

### Overview / Sales Overview
- rapport brand and top navigation: Overview, Pipeline, Customers, Schedule, Finance, Growth, Projects.
- KPI row: $112,560 won this month, $1,139,100 open pipeline, 75% win rate.
- Revenue chart: $1,014,640 won in 12 months, 12M/6M controls, monthly target line.
- Hot deals cards: Fleet licence expansion, Integration build, Premium SLA, Annual renewal, Seat true-up, Regional expansion.
- Team quota: 24% of Q4 quota.
- Stage mix bar for Qualification, Proposal, Negotiation and Closing.

### Pipeline / Deal Pipeline
- KPIs: $1,139,100 open pipeline, $713,157 weighted forecast, 12 deals closing this month ($363.3K).
- Search, Board/List view, New deal and CSV export.
- Three visible kanban stages: Qualification, Proposal and Negotiation.
- Cards display close date, deal name, company, value and probability.
- Drag cards between stages. The recording also shows won/lost drop zones; this reconstruction shows those zones as visual targets.

### Customers
- Customer list and search.
- Customer profile detail with role, company, email, phone, won revenue, deal count and interaction history.
- Create customer dialog.

### Schedule
- November 2026 calendar, sample event markers, upcoming meetings and a create-event dialog.

### Finance
- KPIs: $166,310 collected this month, $26,540 outstanding not yet due, $73,400 overdue (3 late).
- Cash flow chart: $405,090 collected in 6 months, 81% of $500K invoiced.
- Aging chart for 0–30, 31–60, 61–90 and 90+ days.
- Invoice list with All, Draft, Due, Overdue, Paid filters and search.
- Invoice detail drawer/modal with Mark paid, Download and Copy link actions.
- Create invoice dialog.

### Growth / Growth Reports
- 18 new customers, $22,239 average won deal, 26-day average sales cycle.
- Revenue by segment, lead sources, new customers per month and win rate trend.
- Export CSV.

### Projects
- Project list with client, status and progress.
- Create project dialog.

## Interactions included
- Top navigation and floating quick-action rail.
- Deal search, Board/List toggle, create deal, drag-and-drop between stages.
- Customer search, customer detail and create customer.
- Calendar and event creation.
- Invoice search/filter, invoice detail, mark paid, create invoice and CSV download.
- Growth and pipeline CSV exports.
- Create project, theme toggle and quick action menu.

## Source extraction note
The uploaded recording shows the running rapport UI and user interactions. It does not show a readable source-code editor or legible original source files. Therefore this project is a visual/behavioral frontend reconstruction; no original application source code is claimed to have been extracted.

## Data and backend limitations
All names, amounts, deals, invoice rows, charts and calendar entries are demo data matching the visible screen style and key readable figures. Actions are browser-local simulations. There is no live CRM database, authentication, email/calendar integration, payment gateway, invoice service, accounting sync or backend API. CSV downloads are generated locally.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
