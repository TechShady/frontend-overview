# Frontend Overview — Design & Architecture

## Tech Stack

| Layer | Technology |
|---|---|
| App framework | Dynatrace App SDK (`@dynatrace-sdk/*`) |
| UI component library | Strato Design System (`@dynatrace/strato-components`, `@dynatrace/strato-components-preview`) |
| View layer | React 18 + TypeScript |
| Build tooling | Vite (via Dynatrace App CLI) |
| Data visualisation | D3.js, Recharts, custom canvas/SVG |
| Query layer | DQL via `@dynatrace-sdk/client-query` (`queryExecutionClient`) |
| State persistence | `useUserAppState` / `useSetUserAppState` from `@dynatrace-sdk/react-hooks` |

---

## Tab Structure

### ALL_TABS Constant

Defined in `ui/app/SettingsContext.tsx`. This is the single source of truth for tab ordering throughout the application:

```ts
export const ALL_TABS: string[] = [
  "Executive Summary",
  "Performance Overview",
  "Opportunity Matrix",
  "Errors & Reliability",
  "Navigation & Flows",
  "Cost & Ranking",
  "Perf Budgets",
  "Hyperlyzer",
  "Action Backlog",
];
```

`App.tsx` maps each tab name to its component via `TAB_COMPONENTS: Record<string, React.FC>`, then renders only those tabs whose `tabVisibility` entry is `true`.

### NAV_FLOWS_SUB_TABS Constant

Also in `SettingsContext.tsx`, defines the five sub-tabs within Navigation & Flows:

```ts
export const NAV_FLOWS_SUB_TABS: { id: string; label: string }[] = [
  { id: "paths",  label: "Navigation Paths" },
  { id: "sankey", label: "Sankey" },
  { id: "geo",    label: "Geo Heatmap" },
  { id: "maps",   label: "Maps" },
  { id: "replay", label: "Session Replay" },
];
```

`NavigationFlowsTab` renders these as icon+text pill buttons (not Strato Tabs) and exposes an `onSubTabChange` callback so the parent can track the active sub-tab key for Dynatrace Intelligence prompting.

---

## SettingsContext and User State Persistence

### SettingsContext

`ui/app/SettingsContext.tsx` exports a `SettingsProvider` wrapping the full app. It holds all user-configurable state and exposes it via the `useSettings()` hook. Key fields:

| Field | Type | Default | Description |
|---|---|---|---|
| `timeframeDays` | `number` | 1 | Current data window in days |
| `webAppFilter` | `WebAppFilter` | `{ selected: null }` | Active application filter |
| `refreshIntervalMs` | `number` | 0 | Auto-refresh cadence (0 = off) |
| `budgets` | `PerfBudgets` | `DEFAULT_PERF_BUDGETS` | Custom performance thresholds |
| `gradeWeights` | `GradeWeights` | `DEFAULT_GRADE_WEIGHTS` | Composite score metric weights |
| `industry` | `string` | `""` | Selected industry for benchmarks |
| `tabVisibility` | `Record<string, boolean>` | all true | Per-tab show/hide state |
| `subTabVisibility` | `Record<string, boolean>` | all true | Per-sub-tab show/hide state |
| `dtIntelligenceEnabled` | `boolean` | `false` | Whether DTI button appears in header |

### useUserAppState Persistence

Settings are persisted to Dynatrace user state using three keys:

| Key | Contents |
|---|---|
| `fo-tab-visibility` | `tabVisibility` object (JSON) |
| `fo-subtab-vis` | `subTabVisibility` object (JSON) |
| `fo-prefs-v1` | All other prefs: timeframeDays, refreshIntervalMs, budgets, gradeWeights, industry, dtIntelligenceEnabled, webAppFilter |

On mount, each `useUserAppState` hook loads the stored value; a corresponding `useEffect` parses the JSON and hydrates local state. Saves are triggered by calling `useSetUserAppState().execute(...)` whenever a setting changes.

---

## AI Features Architecture

Frontend Overview has two independent AI layers, each serving a different use case.

### AI Assist — Rule-Based Analysis

**Component:** `ui/app/components/AIAssist.tsx`

AI Assist is a deterministic, rule-based analysis engine. It evaluates live Dynatrace data already loaded in the current tab against a set of heuristic rules (CWV threshold comparisons, error rate checks, trend direction, fleet ranking) and generates structured output:

```ts
type AIAssistData = {
  summary: string;
  insights: InsightItem[];       // severity: "good" | "warning" | "critical" | "info"
  recommendations: RecommendationItem[];  // impact: "high" | "medium" | "low"
};
```

Key properties:
- **No external calls** — all computation is local, in-browser.
- **Zero latency** — output is synchronous from already-fetched data.
- **Offline capable** — works without internet access or CoPilot scope.
- **Deterministic** — same input data always produces the same output.
- **Visibility controlled by Settings** — when `aiAssistEnabled` is false (default), the AI Assist button does not appear in the header at all.

The `AIAssistPanel` component (also in `AIAssist.tsx`) renders the shared panel UI — header, insights list, recommendations list — and is reused by Dynatrace Intelligence for its output display.

### Dynatrace Intelligence — Generative Analysis via Davis CoPilot

**Component:** `ui/app/components/DynatraceIntelligence.tsx`

Dynatrace Intelligence uses the Davis CoPilot API (`@dynatrace-sdk/client-davis-copilot`) to generate natural-language analysis of the active tab's data. Each call sends a focused prompt (built by the calling tab component) plus optional structured context data, and receives a JSON response matching the `AIAssistData` schema.

```ts
// Core API call inside useDTIntelligence hook
davisCopilotClient.recommenderConversation({
  body: {
    text,                           // The focused tab prompt
    context: [{ type: "supplementary", value: contextData }],
    annotations: { "origin-app": "my.frontend.overview.app" },
  },
})
```

Key properties:
- **Requires scope:** `davis-copilot:conversations:execute`
- **Latency:** 2–5 seconds per analysis
- **Generative:** output varies; identical inputs may produce different wording
- **Visibility controlled by Settings** — when `dtIntelligenceEnabled` is false (default), the button does not appear in the header

#### DTIntelligenceContext

The context carries the state needed to coordinate the panel across tab changes:

```ts
export const DTIntelligenceContext = React.createContext<{
  open: boolean;
  close: () => void;
  activeTabKey: string;      // composite key: "TabName" or "TabName:subTabId"
}>({ open: false, close: () => {}, activeTabKey: "" });
```

`activeTabKey` is a composite string. For top-level tabs it is just the tab name (e.g., `"Executive Summary"`). For Navigation & Flows sub-tabs it is `"Navigation & Flows:paths"`, `"Navigation & Flows:sankey"`, etc.

#### Tab-Aware Re-fire Pattern

The `useDTIntelligence` hook implements a `prevTabKeyRef` pattern to detect tab changes and re-fire analysis:

```ts
const prevTabKeyRef = useRef<string>("");

useEffect(() => {
  if (!open) { fetchedRef.current = false; prevTabKeyRef.current = ""; /* reset */ return; }
  if (fetchedRef.current && activeTabKey === prevTabKeyRef.current) return; // same tab, already fetched
  fetchedRef.current = true;
  prevTabKeyRef.current = activeTabKey;
  // ... fire Davis CoPilot call with buildPromptRef.current()
}, [open, activeTabKey]);
```

When `activeTabKey` changes (because the user switched tabs), the effect re-runs, resets state, and fires a new CoPilot call with the prompt built for the new context.

#### buildDTPrompt Switch

Each tab component that supports Dynatrace Intelligence implements a `buildDTPrompt` function (or `buildPrompt` callback) with a `switch` on `activeTabKey` to return a tab-specific `{ text, contextData }` pair. For the 9 main tabs and 5 Navigation & Flows sub-tabs, this gives 13 distinct focused prompts.

Example prompt routing (simplified):
```ts
function buildPrompt(): { text: string; contextData: string } {
  switch (activeTabKey) {
    case "Executive Summary":       return buildExecSummaryPrompt(data);
    case "Performance Overview":    return buildPerfOverviewPrompt(data);
    case "Navigation & Flows:paths": return buildNavPathsPrompt(data);
    case "Navigation & Flows:sankey": return buildSankeyPrompt(data);
    // ...
  }
}
```

#### Nav Flows Sub-Tab Surfacing

`NavigationFlowsTab` accepts an `onSubTabChange?: (subTabId: string) => void` prop. When the user clicks a sub-tab pill, it calls this callback. `App.tsx` handles the callback by updating `activeTabKey` in the `DTIntelligenceContext` value to the composite string `"Navigation & Flows:<subTabId>"`, triggering the re-fire mechanism.

---

## DQL Query Patterns

All DQL queries are executed via the `useDql` custom hook (`ui/app/useDql.ts`), which wraps `queryExecutionClient.queryExecute()` and returns `{ data, loading, error, refetch }`.

Queries are constructed in `ui/app/queries.ts` and tab-specific query files. The `periodClause()` helper (from `SettingsContext`) generates the correct DQL `from:` clause from the current `timeframeDays` setting, including support for shifted time windows (time-lapse mode).

Common patterns:
- Fleet-wide queries: `fetch dt.rum.web.session | summarize ... by app.name`
- Per-app drill-down: same query filtered by `app.name == "<selectedApp>"`
- Timelapse queries: `sharedTimelapseMetricsQuery` fetches bucketed metrics for the active timelapse window

---

## Grade and Score Calculation

The 0–100 composite score used in Executive Summary and Opportunity Matrix is computed client-side from the fetched CWV, error rate, and Apdex values using the `GradeWeights` from `SettingsContext`.

Each metric is normalised to 0–100 using its CWV threshold (defined in `SettingsContext.CWV`) or the equivalent budget threshold, then weighted and summed:

```
compositeScore = Σ (metricScore_i × weight_i) / Σ weight_i
```

Where `metricScore_i` is 100 when the metric is at its "Good" threshold, 50 at "Needs Improvement", and 0 at "Poor" (with linear interpolation between thresholds). The final score is clamped to [0, 100] and mapped to a letter grade (A = 90+, B = 75–89, C = 60–74, D = 45–59, F < 45).

Industry benchmarks (from `INDUSTRY_BENCHMARKS` in `SettingsContext`) replace the generic Google CWV thresholds when an industry is selected in Settings.

---

## Persona Presets

Persona presets are defined in `App.tsx` as two parallel constants:

```ts
const FO_PERSONAS: PersonaDef[]
const FO_PERSONA_TABS: Record<string, Record<string, boolean>>
```

`FO_PERSONA_TABS` maps each persona ID to a `tabVisibility` object. Applying a preset calls `setTabVisibility()` with the preset's map, which is then persisted to user state. Individual tabs can be toggled independently afterward.
