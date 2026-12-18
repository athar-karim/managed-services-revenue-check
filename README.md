# Managed-Services Revenue Check

Checks monthly managed-services revenue: what was billed against what should have been billed, by service and by client, with a rule-derived status for every client-service pair, one reason for every unbilled item, trends and self-checks.

<p align="center">
  <a href="https://athar-karim.github.io/managed-services-revenue-check/"><img src="https://img.shields.io/badge/Live%20Demo-Open%20in%20browser-0D9488?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0F766E?style=for-the-badge" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Data-Synthetic-115E59?style=for-the-badge" alt="Data: Synthetic">
  <img src="https://img.shields.io/badge/JavaScript-No%20dependencies-134E4A?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript, no dependencies">
  <img src="https://img.shields.io/badge/RevOps-Portfolio-0F766E?style=for-the-badge" alt="Portfolio area: RevOps">
</p>

<p align="center">
  <a href="https://athar-karim.github.io/managed-services-revenue-check/"><img src="https://athar-karim.github.io/img/managed-services-revenue-check.png" alt="Managed-Services Revenue Check live demo preview" width="100%"></a>
</p>
<p align="center">
  <b><a href="https://athar-karim.github.io/managed-services-revenue-check/">Try the Live Demo →</a></b><br>
  <sub>Runs in your browser on synthetic data · no install needed</sub>
</p>

## Why This Exists

Managed-services billing can fall short of what the contract and the month's activity say should have been billed, and a monthly total cannot show which client, service or reason is behind the gap. This report compares net billed with should-have-been-billed for every client-service pair, gives each pair a status worked out by rules, gives every unbilled item a reason, and separates timing, top-ups and credits from gaps that have no explanation yet.

## What It Covers

| Module | What It Shows |
| --- | --- |
| **Overview** | The month in one screen: service-line revenue, should-have-been-billed, the gap and the unexplained gap, active pairs, new and stopped services, a billed-against-should-have-been chart by service, a Needs a Decision list ranked by money at stake, a 13-month trend and the status mix. |
| **By Service** | Every service with clients billed, volume, revenue, change, period revenue, period should-bill, period gap and status counts, plus one driver sentence per service naming the billing code, the volume line and the client with the largest change. |
| **Status Grid** | Every client in scope × every service, each cell given a status by rule (subscribed, new subscription, bundled, no usage, stopped billing, not availed), with an overall status per client. |
| **Client View** | One client's services month by month, each cell the rule result for that month, with the rule trace and working behind it; without a pick, the client with the largest unexplained gap opens. |
| **Not-Billed Reasons** | Every unbilled item and billed line with a gap, each with one reason taken from the settings lists in a fixed order, and the items that read “unknown” listed as findings at contract rates. |
| **New and Stopped** | New, restarted and stopped client-service pairs, each a question for billing or the account owner, with tier moves shown as new on the new tier and stopped on the old one. |
| **Trends** | Monthly revenue and should-have-been-billed over time, and the history of new and stopped services. |
| **Month in Review** | A written review of the month from the numbers on the page, with stopped lines, unexplained gaps, reason changes and code-check findings, each with what to do and a link to its rows. |
| **Weekly Review** | Stopped, no-usage and unexplained lines confirmed with the account owner before the report goes out: raised, confirmed and open at week end, by owner. |
| **Codes and Checks** | Checks before trusting the report, including a code-level table whose check row is the billed-revenue master for the line minus the listed codes. |
| **Settings and Definitions** | All rules live on one settings tab (tiers, exceptions, waivers, bundle-fee allocation and reason lists), so every status and reason traces back to a settings row or to the billing itself; Definitions explains each term. |

**Screens in the Demo:** Overview · By Service · Status Grid · Client View · Not-Billed Reasons · New and Stopped · Trends · Month in Review · Weekly Review · Codes and Checks · Settings · Definitions

## KPIs Covered

| KPI | What It Measures |
| --- | --- |
| **Service-Line Revenue** | Revenue billed for each service line in the month. |
| **Should-Have-Been-Billed** | The revenue that should have been billed under the service and tier rules. |
| **Billing Gap and Unexplained Gap** | The difference between billed and should-have-been-billed, and the part of it with no reason. |
| **Active, New and Stopped Client-Service Pairs** | Active pairs in scope, plus new, restarted and stopped client-service pairs. |
| **Weekly Review Status** | Stopped, no-usage and unexplained lines raised, confirmed and still open at week end, by owner. |

## How It Works

```text
managed-services-revenue-check/
├── index.html         # the whole demo: synthetic data, calculation logic, charts and interface
├── docs/
│   └── methodology.md # decision supported, walkthrough, data limits and technical notes
├── README.md          # this file
└── LICENSE            # MIT licence
```

- **One self-contained file.** All data, logic and charts live in `index.html`; there are no external scripts, packages or build tools.
- **Recalculates in the browser.** Changing an input or filter re-runs the logic on the page, so the method is open to inspection.
- **Built-in explanations.** The demo explains its inputs, rules and how to read each result, and flags exceptions for review. See [docs/methodology.md](docs/methodology.md) for the decision it supports, a walkthrough and its limits.
- **Only external request:** the Google Fonts stylesheet. No data is sent anywhere, and any browser storage stays local to your browser.

## Running Locally

```bash
git clone https://github.com/athar-karim/managed-services-revenue-check.git
cd managed-services-revenue-check
```

Serve the folder with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

There is no install or build step. All data is embedded in `index.html`, so opening `index.html` directly in a modern browser also works.

## Data, Methodology, and Attribution

- **Synthetic data only.** Every figure is synthetic sample data generated for this demo. The companies, clients, people and amounts are invented, and nothing describes a real employer or real results.
- **How it was built.** My idea and method; an AI coding assistant helped execute, and I refined the result against the checks.
- **Scope.** This is a browser demonstration on synthetic data, not a production application or a release of any private workbook or service. A mismatch is an exception to investigate, not proof of leakage.
- **Methodology.** The decision this demo supports, a short walkthrough, data limits and technical notes are in [docs/methodology.md](docs/methodology.md).
- **Licence.** MIT. You can use and adapt this freely; please keep the copyright notice, which credits Athar Karim. See [LICENSE](LICENSE).

## More Systems by Athar Karim

| Repository | System | Live Demo |
| --- | --- | --- |
| [revenue-forecasting-engine](https://github.com/athar-karim/revenue-forecasting-engine) | Line-Level Revenue Forecaster | [Open](https://athar-karim.github.io/forecasting-engine/) |
| [revenue-flash-dashboard](https://github.com/athar-karim/revenue-flash-dashboard) | Monthly Revenue Flash | [Open](https://athar-karim.github.io/revenue-flash/) |
| [order-to-billing-revenue-assurance](https://github.com/athar-karim/order-to-billing-revenue-assurance) | Order to Billing Revenue Assurance Check | [Open](https://athar-karim.github.io/order-to-billing-check/) |
| [compensation-review-model](https://github.com/athar-karim/compensation-review-model) | Compensation Review Model (Hand-Built in Excel) | [Open](https://athar-karim.github.io/compensation-review/) |
| [workforce-analytics-dashboard](https://github.com/athar-karim/workforce-analytics-dashboard) | Workforce and Engagement Dashboard (Hand-Built in Excel) | [Open](https://athar-karim.github.io/workforce-dashboard/) |
| [acquisition-payback](https://github.com/athar-karim/acquisition-payback) | Acquisition Cost and Payback by Cohort | [Open](https://athar-karim.github.io/acquisition-payback/) |
| [attrition-cost](https://github.com/athar-karim/attrition-cost) | Attrition and Replacement Cost (Hand-Built in Excel) | [Open](https://athar-karim.github.io/attrition-cost/) |
| [benefits-toolkit](https://github.com/athar-karim/benefits-toolkit) | Benefits Design Toolkit (Hand-Built in Excel) | [Open](https://athar-karim.github.io/benefits-toolkit/) |
| [billing-code-and-uptake-map](https://github.com/athar-karim/billing-code-and-uptake-map) | Billing Code Tree and Uptake Map | [Open](https://athar-karim.github.io/billing-code-and-uptake-map/) |
| [c-steam-delegation](https://github.com/athar-karim/c-steam-delegation) | C-STEAM Task Delegation Kit | [Open](https://athar-karim.github.io/c-steam-delegation/) |
| [decision-split](https://github.com/athar-karim/decision-split) | Decision Split for Reports | [Open](https://athar-karim.github.io/decision-split/) |
| [executive-summary](https://github.com/athar-karim/executive-summary) | Client Revenue Executive Summary | [Open](https://athar-karim.github.io/executive-summary/) |
| [forecast-accuracy-scorecard](https://github.com/athar-karim/forecast-accuracy-scorecard) | Forecast Accuracy Scorecard | [Open](https://athar-karim.github.io/forecast-accuracy-scorecard/) |
| [invoice-variance-commentary](https://github.com/athar-karim/invoice-variance-commentary) | Invoice Variance Commentary | [Open](https://athar-karim.github.io/invoice-variance-commentary/) |
| [key-person-capacity](https://github.com/athar-karim/key-person-capacity) | Key-Person Capacity Check | [Open](https://athar-karim.github.io/key-person-capacity/) |
| [nine-box-talent-grid](https://github.com/athar-karim/nine-box-talent-grid) | Nine-Box Talent Grid with Budget Weights | [Open](https://athar-karim.github.io/nine-box-talent-grid/) |
| [position-priority-score](https://github.com/athar-karim/position-priority-score) | Position Priority Score | [Open](https://athar-karim.github.io/position-priority-score/) |
| [price-increase-impact](https://github.com/athar-karim/price-increase-impact) | Price-Increase Impact and Letter Campaign | [Open](https://athar-karim.github.io/price-increase-impact/) |
| [problem-register](https://github.com/athar-karim/problem-register) | Problem Register | [Open](https://athar-karim.github.io/problem-register/) |
| [revenue-ambition-bridge](https://github.com/athar-karim/revenue-ambition-bridge) | Revenue Ambition Planner | [Open](https://athar-karim.github.io/revenue-ambition-bridge/) |
| [task-board](https://github.com/athar-karim/task-board) | Month-End Task Board | [Open](https://athar-karim.github.io/task-board/) |
| [athar-karim.github.io](https://github.com/athar-karim/athar-karim.github.io) | Source for the Portfolio Site and All Live Browser Demos | [Open](https://athar-karim.github.io/) |

**Full Portfolio:** [athar-karim.github.io](https://athar-karim.github.io/) (26 systems) · [CV (PDF)](https://athar-karim.github.io/Athar-Karim-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/athar-karim/) · [GitHub Profile](https://github.com/athar-karim)
