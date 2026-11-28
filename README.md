# One-Number Planning System
**One Sunday forecast drives orders, staffing and 106 menu items: a weekly demand management process for a quick-service restaurant that had none.**

> *"The simpler and more transparent the planning system, the less uncertainty we carry into the future."*

- **60-second interactive walkthrough:** https://bharathvelagandula.github.io/one-number-planning-system/
- **Executive deck:** `One_Number_Planning_System.pptx`
- **Operational workbook:** `Demand_Planning_.xlsx` (6 tabs · 7,410 formulas · 0 errors)

## The problem
The store (anonymized as "House") had no demand management process. Inventory was ordered every Sunday for a Wednesday-morning delivery that had to last until the following Tuesday, with no forecast, no record of assumptions and no way to tell whether planning judgment helped.

I designed a weekly process that answers three questions from one approved number:
1. How many units will we sell each day?
2. How many staff do we need on each shift?
3. How many of each menu item should we plan for?

## Design philosophy: simplify the complexity
**People → Process → Tools.** I start with the people who plan, order and staff, then design the process, and only then choose tools.

Think of a hammer. The best hammer in the world is worthless without a carpenter, and a skilled carpenter with a hammer makes wonders. Excel, AI and planning software are the hammer. Understanding how demand works is the craft.

Demand planning is more than forecasting numbers. It is collecting, testing and managing the assumptions behind the numbers.

## The framework
The process follows the four demand management processes from Crum & Palmatier's *Demand Management Best Practices*, run as a weekly **Plan–Do–Check–Act** loop.

| Demand management process | How it works in this model |
| :--- | :--- |
| **Plan demand** | 7-day seasonal `FORECAST.ETS` baseline on daily POS history, frozen as values every Sunday, plus documented assumptions for the Wed–Tue week |
| **Communicate demand** | One approved number feeds daily staffing tiers, category and item forecasts, and a forecast sheet the store team can read at a glance |
| **Influence demand** | Promotions and limited-time offers are removed from the baseline (e.g. Sep 18 promo: 546 → 463 units) and come back in as explicit assumptions |
| **Manage & prioritize demand** | ABC–XYZ segmentation decides where stock protection goes; labor tiers put staff on Peak days |

**PDCA inside every week:**
- **Plan:** on Sunday, freeze the ETS baseline and add assumptions.
- **Do:** place the order and set shifts.
- **Check:** compare actuals with the frozen plan (accuracy, bias, FVA).
- **Act:** next Sunday, keep the kinds of assumptions that added value.

## Assumptions under governance
Every adjustment to the baseline carries a written reason: weather, local events (high school football), school and federal holidays, commuter patterns. The forecast log scores each one with **Forecast Value Added (FVA)** against the frozen baseline, so judgment is measured on what was known at order time.

## Key results (first logged cycle, Oct 7–13, 2026)

| Metric | ETS baseline | Final plan | Change |
| :--- | :--- | :--- | :--- |
| Unit accuracy (1 − WAPE) | 85.1% | **93.5%** | **+8.3 pts FVA** |
| Sales accuracy (1 − WAPE) | 87.0% | **95.1%** | +8.2 pts |
| Total unit error | 328 units | **144.4 units** | **−56%** |
| Weekly bias | −5.0% (−110 units) | **−0.6%** (−13.9 units) | Tracking signal −0.7 (within ±4) |
| Adjusted days that beat the baseline | — | **6 of 6** | Saturday deliberately held at 0% |
| Plan and staffing | 2,098 units · 34 shifts | **2,194 units · 35 shifts** | Thursday moved from Medium (4) to High (5) |

These results cover one logged week. The log is built to add a week every Sunday, and the 4-week scorecard fills in as history grows.

## Workbook (`Demand_Planning_.xlsx`)
- **Forecast:** KPI cards, active Wed–Tue ETS forecast, saved ETS vs actual chart, accuracy scorecard, staffing tiers (Low 3 · Medium 4 · High 5 · Peak 6 staff, thresholds from sales history) and the Sunday forecast and FVA log.
- **Regular sales:** auto-expanding Excel Table (`Sales`) with 360 cleaned days of daily POS sales (Oct 4, 2025 – Oct 3, 2026; 96,020 units; $690,709 net sales).
- **Item Sales History:** weekly POS item exports stacked by week-ending date (4 weeks, Sep 9 – Oct 6, 2026), with an exclude list for promos and curbside service rows.
- **Inventory planning:** approved weekly units × 4-week item mix → forecast units for 15 categories and each of 106 menu items.
- **ABC-XYZ analysis:** 106 items by 4-week sales rank (A ≤ 80%, B ≤ 95%) and weekly variability (X ≤ 25% CV, Y ≤ 50%): 31 AX steady top sellers, 38 CZ small erratic items. The top 6 categories are 82.9% of $58,666 in 4-week sales.
- **How to Use:** the 5-step Sunday routine in plain English.

Built with `FORECAST.ETS`, `XLOOKUP`, `SUMIFS` and dynamic arrays.

## Workbook previews
![Forecast tab](./forecast-tab.png)
![Inventory planning tab](./inventory-tab.png)
![ABC-XYZ analysis tab](./abc-xyz-tab.png)

## Data decisions
- Sep 18, 2026: $3.50 cheeseburger promo removed from daily units (546 → 463).
- Jun 20 (free-shake day) and Jan 25 (3 units) excluded; closed days (Nov 27, Dec 25, Jan 26) are not in the data.
- Item mix uses 4 weeks instead of 1 to smooth promos and limited-time offers.

## How AI was used
AI was my hammer: it sped up formula engineering and checking. The process design, the assumptions and every adjustment decision are mine. The time saved goes to strategic planning and what-if thinking.

## Roadmap
1. **Recipes (bill of materials) and Sunday on-hand counts** to turn item units into ingredient orders:
   `Order = (Wed–Tue need + safety stock) − (Sunday on-hand − Sun–Tue usage)`, rounded up to full cases.
2. **Assumptions register** with inputs from sales, marketing and customer processes (source, expected impact, FVA per assumption), plus low / base / high scenarios each Sunday.
3. More weeks of FVA history, then Python demand models and enterprise tools such as SAP IBP.
