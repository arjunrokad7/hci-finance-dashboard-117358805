Code Structure
1) State + Persistence Layer (localStorage-driven)
* The dashboard is stateful using one main object: allData, loaded from localStorage('financeData'). 
      HCI_Dashboard
* It stores:
o Monthly buckets: YYYY-MM ? { transactions: [] }
o UI settings: allData.settings (theme, font, lastViewedMonth)
* The design is single source of truth: UI is always re-rendered from allData via loadMonthData() after any mutation.

2) Initialization Pipeline (boot sequence)
The entire app is bootstrapped by init() which orchestrates the full startup in a fixed order: 
HCI_Dashboard
* seed2025Data() ? creates realistic starter dataset
* initMonthSelector() ? month navigation setup
* initCharts() ? Chart.js instances + custom plugin registration
* apply stored settings ? setTextColor(), setFont()
* set default currency state ? ensures USD baseline
* loadMonthData() ? renders the month
* refreshRateAndInsights(false) ? loads insights & FX rate (without forcing fetch)
* chat greeting message injected
This is effectively the “controller” for app boot.

3) Transaction Engine (CRUD + derived metrics)
Core mutation functions:
* addTransaction(event, type) ? adds income/expense with category/date stamping
* deleteTransaction(id) and clearMonthData() ? destructive actions (with confirm)
* updateMonthlySalary(val) ? edits/replaces the salary transaction for that month
Every mutation follows the same pattern:
record state ? mutate state ? save ? re-render
Implemented using:
* recordState() (push snapshot)
* saveData() (persist + re-render + refresh insights)

4) Undo / Redo Architecture (state snapshots)
* Uses two stacks: historyStack and redoStack
* recordState() stores serialized snapshots of allData (bounded to 50)
* undoAction() pops from history and pushes to redo
* redoAction() pops from redo and pushes to history
* updateUndoRedoUI() toggles button disabled states
This is clean “time-travel state” implemented at app level.

5) Month Navigation + Time Scoping
* currentMonthKey drives which monthly dataset is active.
* Month selector updates state via:
o selectMonth(monthKey) updates allData.settings.lastViewedMonth, persists it, re-renders, then refreshes insights. 
HCI_Dashboard
* calculateYTDSavings() computes YTD totals by iterating months up to currentMonthKey.
This makes the dashboard time-scoped without needing a backend.

6) Currency + FX Conversion Model (button-driven refresh)
Currency conversion is implemented with a base/target FX cache:
* lastFX = { base:'USD', target, rate, ts }
* global display controls: displayCurrency, displayRate 
HCI_Dashboard
Key flow:
* refreshRateAndInsights(forceFetch) fetches FX (if needed) via fetchFX() and then:
o updates insight lines (rate, least spent, avg monthly)
o updates global displayCurrency/displayRate
o calls loadMonthData() so all displayed money values render in the chosen currency
Important: the file currently includes change listeners on the dropdown in multiple places; structurally, the intended design is “refresh-triggered conversion”. 
HCI_Dashboard

7) Rendering Layer (single re-render function)
loadMonthData() is the central rendering function. It:
* aggregates month totals (income/spent/category totals)
* updates KPI cards (income/spent/remaining)
* formats values through formatCurrency(convertAmount(...))
* builds transaction history HTML
* triggers chart updates:
o updateSpendingChart(categoryTotals)
o updateComparisonChart(categoryTotals)
* generates the monthly report: generateMonthlyReport(...) 
HCI_Dashboard
This is essentially a manual “render loop” typical of vanilla JS apps.

8) Visualization Module (Chart.js + custom plugin)
* initCharts() creates:
o doughnut chart (spendingChart)
o bar + line hybrid (comparisonChart)
* Registers a custom plugin arrowLabels to draw callout lines and labels around the doughnut chart after rendering.
* updateComparisonChart() computes historical category averages using all months except the current one.

9) Insights Computation (analytics helpers)
Analytics functions are isolated:
* computeLeastSpentCategoryThisMonth()
* computeAvgMonthlyExpense(year)
* getYearKeys(year)
These feed refreshRateAndInsights() and the insight panel.

10) Embedded Rule-based Chat Assistant
* No external AI; it uses deterministic intent matching:
o handleChat() parses the query (keyword rules)
o calls getThisMonthSummary() + computeAvgMonthlyExpense()
o produces responses from computed metrics
* appendChat() handles bubble rendering + escaping.
This is a lightweight “assistant layer” over the same shared state (allData).

