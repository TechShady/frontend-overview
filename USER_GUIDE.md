# Frontend Overview — User Guide

## Overview

Frontend Overview is a Dynatrace App that gives you a fleet-wide view of every RUM-instrumented web application in your tenant. Instead of investigating one application at a time, you see the entire fleet side by side — outliers are immediately obvious without drilling into individual apps. Each tab answers a different question about your fleet's health, and the web app filter in the header scopes every tab simultaneously to any application or set of applications you care about.

## Getting Started

### Prerequisites

- Dynatrace SaaS or Managed environment with RUM (Real User Monitoring) enabled and at least one web application instrumented.
- To use **Dynatrace Intelligence**, the `davis-copilot:conversations:execute` OAuth scope must be granted to the app.
- The app is installed via the Dynatrace App Store or deployed as a custom app from this repository.

### Installation

1. Clone this repository and run `npm install` in the repo root.
2. Copy `app.config.template.json` to `app.config.json` and fill in your tenant URL and app ID.
3. Run `npm run build` to build, or `npm start` to launch in development mode.
4. For production deployment, use `npm run deploy`.

> **Note:** Always set `NODE_OPTIONS=--max-old-space-size=32768` before any build or deploy command — the app requires a 32 GB Node.js heap for compilation.

---

## Interface Overview

### Header Controls

| Control | Description |
|---|---|
| **Web App Filter** | Type an app name to scope all tabs to that application. Leave blank for the full fleet view. Multiple apps can be selected. |
| **Timeframe** | Data window for every query in the app. Options: 2 hours to 90 days. |
| **Time-Lapse** | Replays activity bucket-by-bucket. Rank tables animate with movement indicators to show exactly when a ranking shift happened. |
| **Metric-Stream** | Auto-refresh cadence. Set to 0 for manual refresh only; 300,000 ms (5 min) for a hands-free watch view. |
| **AI Assist** | Appears when enabled in Settings → AI Features. Rule-based contextual analysis for the active tab — instant, offline, no external calls. |
| **Dynatrace Intelligence** | Appears when enabled in Settings → AI Features. Generative analysis via Davis CoPilot. Re-fires automatically when you switch tabs. |
| **Settings (⚙)** | Opens the settings panel for tab visibility, AI features, budgets, grade weights, industry benchmarks, and role presets. |
| **Help (?)** | Opens this guide. The **📄 User Guide** download button appears at the top of the Help panel header. |

### KPI Cards

KPI cards appear across multiple tabs and show per-metric values for each web application. Each card shows the current value, a sparkline trend, and a color-coded status indicator. Click the metric label or the "⋯" button to open the metric dropdown.

**Metric Dropdown Options:**
- **Open with…** — launches the relevant Dynatrace app (Frontend, Sessions, Notebooks, Dashboards) with the metric pre-selected
- **Heatmap** — day-of-week × hour-of-day heatmap for when this metric runs worst across 7 days of history
- **Forecast** — projects this metric forward using 6 forecasting algorithms (Linear, Holt-Winters, Triple Exp, Prophet, ARIMA, SARIMA) with confidence bands
- **Related Metrics** — finds other metrics that correlate with this one using Pearson correlation
- **Dimension** — breaks down the metric by geo, browser, OS, or user action with pie charts
- **Baseline Compare** — overlays current period against the previous equivalent period
- **Cost Impact** — estimates what this metric's degradation is costing in RUM event volume
- **Diagnose** — runs structured checks and surfaces CRITICAL / REVIEW / OK findings with recommended next steps

---

## Settings Reference

Open Settings from the ⚙ button in the header. All settings are persisted per-user in Dynatrace user state.

### AI Features

The AI Features section controls two independent AI capabilities. Both are disabled by default.

#### AI Assist

AI Assist is a rule-based, deterministic analysis engine computed instantly from live Dynatrace data. It produces a summary, color-coded insights (good / warning / critical / info), and prioritized recommendations for the currently active tab. Because it is purely rule-based — no machine learning inference, no external API calls — it works offline, has zero added latency, and produces the same output for the same data every time.

When enabled, the **AI Assist** button appears in the app header. Click it to open the AI Assist panel below the header. The content adapts automatically to whichever tab is active. To disable the button from appearing entirely, toggle AI Assist off in this section.

#### Dynatrace Intelligence (tab-aware)

Dynatrace Intelligence provides generative analysis powered by Davis CoPilot. When you open the panel it sends a focused prompt — specific to the active tab and sub-tab — to Davis CoPilot and streams back a structured response (summary, insights, recommendations).

**Requirements:** The `davis-copilot:conversations:execute` OAuth scope must be granted to this app. Each analysis call adds 2–5 seconds of latency.

**Tab awareness:** Dynatrace Intelligence automatically re-fires with a distinct, focused prompt whenever you switch tabs or sub-tabs. Each of the 9 main tabs has its own prompt. The Navigation & Flows sub-tabs (Navigation Paths, Sankey, Geo Heatmap, Maps, Session Replay) each have their own dedicated prompt as well — giving a total of 13 unique analysis contexts.

When enabled, the **Dynatrace Intelligence** button appears in the app header. Click it to toggle the panel. The panel closes and resets between tab changes, then automatically fires a new analysis prompt for the new tab context.

### Role Presets

Apply a preset to show only the tabs relevant to your role. Available presets: All, Developer, SRE, Manager, Executive, Product Manager, FinOps. Presets are a starting point — you can still toggle individual tabs after applying one.

| Preset | Visible Tabs |
|---|---|
| All | All tabs |
| Developer | Performance Overview, Errors & Reliability, Navigation & Flows, Perf Budgets, Hyperlyzer, Action Backlog |
| SRE | Performance Overview, Opportunity Matrix, Errors & Reliability, Perf Budgets, Action Backlog |
| Manager | Executive Summary, Performance Overview, Opportunity Matrix, Errors & Reliability, Action Backlog |
| Executive | Executive Summary, Opportunity Matrix |
| Product Manager | Executive Summary, Navigation & Flows, Opportunity Matrix, Action Backlog |
| FinOps | Executive Summary, Cost & Ranking, Opportunity Matrix, Action Backlog |

### Tab Visibility

Toggle individual tabs on or off. Hidden tabs do not load data, which speeds up initial load time when you only care about a subset of views.

### Industry Benchmarks

Select your industry to compare against sector-specific benchmarks rather than generic Google thresholds. Available industries: E-commerce, Finance, Media / News, Technology / SaaS, Government, Healthcare, Travel, Education, Retail / B2B.

### Grade Weights

Adjust how much each metric contributes to the 0–100 composite score shown in Executive Summary. Default weights: Apdex 25%, Error Rate 22%, LCP 20%, INP 16%, CLS 10%, TTFB 7%. If your team prioritizes error rate over visual stability, increase its weight accordingly.

### Performance Budgets

Set custom thresholds for LCP, INP, CLS, TTFB, page load time, error rate, bytes/page, requests/page, and third-party resource percentage. These drive the pass/fail badges in the Perf Budgets tab and inform Action Backlog rankings.

---

## Tab Reference

### Executive Summary

Executive Summary grades every web application on a 0–100 composite score calculated from LCP, INP, CLS, TTFB, error rate, and Apdex — weighted according to your Grade Weights settings. Each app appears as a card showing its current score, a trend sparkline, and color-coded grade (A through F). Trend lines show whether each app is improving or degrading over the selected timeframe.

Use Executive Summary as your top-level health dashboard. Identify which apps need attention first, then switch to Performance Overview or Errors & Reliability to determine which metric is responsible. The score is reproducible — same data, same weights, same score every time.

### Performance Overview

Performance Overview shows fleet-wide Core Web Vitals (LCP, INP, CLS, TTFB) per application in a sortable rank table with color-coded pass/fail indicators. Each metric column is independently sortable so you can quickly find which apps have the worst LCP, or which are failing INP thresholds. KPI cards at the top show fleet-level aggregates.

This is the go-to tab for CWV regression triage. After Executive Summary identifies an outlier application, switch here and sort by the problematic metric to see where it ranks among the fleet and whether it's a fleet-wide pattern or an isolated issue.

### Opportunity Matrix

The Opportunity Matrix is a scatter plot of every web application positioned by traffic volume (x-axis) vs composite performance score (y-axis). A median crosshair divides the chart into four action quadrants:

- **Fix First** — high traffic, poor score: highest ROI for improvement effort
- **Protect** — high traffic, good score: maintain and monitor closely
- **Monitor** — low traffic, poor score: fix after Fix First apps are addressed
- **Maintain** — low traffic, good score: no immediate action required

Below the scatter plot a ranked Fix First table lists high-priority apps with their traffic, score, and the primary metric dragging the score down. A min/max session filter lets you exclude very low-traffic apps from the analysis.

### Errors & Reliability

Errors & Reliability ranks every web application by error rate, total error count, and sessions-with-errors across the selected timeframe. KPI cards show fleet-level totals. The lower panel surfaces the top JavaScript errors across your entire fleet with affected session counts and a direct link to investigate in Dynatrace.

Use this tab to identify which applications have reliability issues before users escalate them. The combination of error rate (percentage) and total count (absolute impact) prevents both low-traffic apps with catastrophic failure rates and high-traffic apps with low rates but huge raw numbers from being missed.

### Navigation & Flows

Navigation & Flows provides five specialized sub-tabs for deep analysis of how users navigate through your applications. Toggle individual sub-tabs on or off in Settings → Tab Visibility.

#### Navigation Paths

An interactive force-directed graph showing page transition patterns across the selected application(s). Nodes represent pages; edges represent navigation paths with edge weight proportional to transition frequency. Zoom and pan to explore the graph; click any node to highlight its incoming and outgoing connections. Useful for understanding where users go after key landing pages and where they drop off.

#### Sankey

A multi-format flow diagram showing the same navigation data in Sankey form. Each band width is proportional to session volume. Click any band to drill down into that specific path segment for detailed counts. The Sankey view is particularly effective for identifying the dominant flows through a funnel and where significant drop-off occurs between steps.

#### Geo Heatmap

A tabular view of Apdex scores and session counts broken down by country. Color coding follows Apdex thresholds (Excellent / Good / Fair / Poor / Unacceptable). Quickly identify geographic performance disparities — a slow region might indicate a CDN gap, datacenter distance issue, or region-specific content problem.

#### Maps

An interactive world choropleth map and globe showing session volume and performance by country. The choropleth colors countries by Apdex. The globe view provides an intuitive at-a-glance overview of global reach and health. Hover any country for exact session counts and Apdex values.

#### Session Replay

A ranked list of user sessions scored by a composite impact score (combining error severity, session duration anomaly, navigation failures, and user frustration signals). Higher-scoring sessions are more likely to reveal genuine user experience problems. Each row shows the session ID, duration, action count, error count, and impact score, with a direct link to open the full session replay in Dynatrace.

### Cost & Ranking

Cost & Ranking applies a creative cost model to rank every web application by estimated infrastructure cost. The model assigns dollar estimates per byte transferred, per HTTP request, and per RUM event — giving every application a monthly cost estimate based on its actual load behavior. Rate assumptions ($ per KB, $ per request, $ per event) can be adjusted live using sliders so you can model the financial impact of optimization work.

Use Cost & Ranking alongside Opportunity Matrix: an app that ranks poorly in both cost and performance is the clearest candidate for optimization investment.

### Perf Budgets

Perf Budgets grades every web application pass or fail against the custom thresholds you define in Settings → Performance Budgets. Metrics covered: LCP, INP, CLS, TTFB, page load time, error rate, bytes/page, and requests/page. Each application gets a pass/fail badge per metric and an overall budget compliance score.

This tab is most effective when used by teams who have agreed on SLO thresholds — the budgets make those thresholds visible and actionable across the entire fleet at once.

### Hyperlyzer

Hyperlyzer is a multidimensional radial explorer for a single web application. It visualizes performance across four dimensions simultaneously — operating system, browser, geography, and user action — using a radial chart where each arm represents one dimension and the spoke length represents relative metric value. This reveals whether a performance problem is universal or dimension-specific (e.g., only on Safari, only in Germany, only on the checkout action).

Hyperlyzer requires a specific web application to be selected in the header filter — it cannot display fleet-wide data. Use it after Executive Summary or Performance Overview identifies an outlier application that needs deeper investigation.

### Action Backlog

Action Backlog generates a data-driven, cross-application list of recommended actions by evaluating every application against CWV, error rate, and Apdex thresholds, then ranking items by traffic × severity. This objective ranking ensures that high-traffic apps with critical failures always appear at the top, regardless of which tab you were looking at when you noticed the problem.

Each backlog item includes the affected application, the failing metric, the current value versus threshold, a severity label (Critical / Warning), an estimated user impact, and a recommended next step. Use Action Backlog at the start of sprint planning or weekly review to prioritize work objectively across the fleet.

---

## Core Web Vitals Reference

Google's Core Web Vitals define user experience quality thresholds. Frontend Overview displays all four for every application.

| Metric | Description | Good | Needs Improvement | Poor |
|---|---|---|---|---|
| **LCP** — Largest Contentful Paint | How long the largest visible element takes to load. Measures perceived load speed. | ≤ 2.5s | 2.5–4s | > 4s |
| **INP** — Interaction to Next Paint | Responsiveness to user interactions (clicks, taps, key presses). Replaced FID. | ≤ 200ms | 200–500ms | > 500ms |
| **CLS** — Cumulative Layout Shift | Visual stability — how much content unexpectedly moves during load. 0 = stable. | ≤ 0.1 | 0.1–0.25 | > 0.25 |
| **TTFB** — Time to First Byte | Server response time — how long before the first byte of a response arrives. | ≤ 800ms | 800ms–1.8s | > 1.8s |

---

## Glossary

| Term | Definition |
|---|---|
| **Apdex** | Application Performance Index. A 0–1 score derived from response time thresholds: Satisfied (fast), Tolerating (acceptable), Frustrated (slow). |
| **CWV** | Core Web Vitals — Google's set of user-experience metrics: LCP, INP, CLS, TTFB. |
| **Davis CoPilot** | Dynatrace's generative AI engine powering Dynatrace Intelligence in this app. Requires the `davis-copilot:conversations:execute` scope. |
| **DQL** | Dynatrace Query Language — SQL-like query language used to fetch RUM telemetry from Dynatrace Grail. |
| **Fleet** | All RUM-instrumented web applications visible to this Dynatrace tenant. |
| **Grail** | Dynatrace's unified data lakehouse; DQL queries run against it. |
| **Opportunity Matrix** | Scatter plot dividing apps into Fix First / Protect / Monitor / Maintain quadrants by traffic × score. |
| **Persona Preset** | A named tab visibility configuration matching a job role (Executive, SRE, Developer, etc.). |
| **RUM** | Real User Monitoring — Dynatrace's front-end telemetry capturing actual user sessions, page loads, actions, and errors. |
| **useUserAppState** | Dynatrace SDK hook that persists key-value state per user per app across sessions. Used to save all Settings preferences. |
