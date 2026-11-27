# Last-Time Buy & End-of-Life Inventory Planning

**Power BI inventory decision-support model | Consumer electronics | Synthetic data**

A refresh-driven inventory planning prototype for discontinued products. It evaluates final purchase quantities, remaining demand coverage, receipt timing, stock depletion and financial exposure at end of life (EOL). Phase-in and replacement products are outside the scope.

![Portfolio Overview — signed Power BI screenshot](screenshots/01_Overview.png)

## Project overview

When a product is discontinued, replenishment may stop while demand continues. An inventory planner must cover remaining demand without committing unnecessary stock. Total lifetime supply alone is insufficient: a delivery that arrives too late can leave customers waiting even when enough units are purchased overall.

The model uses Excel inputs, Power Query (M) to generate weekly inventory plans and scenario summaries on refresh, and DAX measures to analyze the results in Power BI. The report is intended for inventory planners and supply chain analysts, not as an automated purchasing system.

| Dataset | Scope |
|---|---|
| Products | 12 discontinued consumer electronics SKUs |
| Distribution centres | Amsterdam, Rotterdam, Eindhoven (one stocking DC per SKU) |
| Example horizon | 12 weeks: 30 November 2026 to 21 February 2027 |
| Base weekly demand | 1,230–3,420 units per SKU |
| Total base demand | 277,630 units |
| Lifecycle stages | 6 LTB pending, 6 run-down |
| Scenarios | Low, Base, High demand |
| Buy policies | Base plan, Lean -10%, Protect +10%, No new buy |

All values are synthetic and represent modeled outcomes rather than actual company performance.

## Project objectives

1. Calculate a feasible final-buy quantity using usable inventory, confirmed receipts, residual requirements and supplier ordering constraints.
2. Project weekly inventory and identify when supply timing causes shortages.
3. Monitor inventory depletion against a frozen baseline and a calculated required-stock trajectory.
4. Quantify EOL excess stock and value, backlog and exceptions by SKU.
5. Compare demand and purchasing scenarios to support inventory decisions.

## Model methodology & decision logic

### Data and refresh workflow

`Excel inputs → Power Query planning engine → Semantic model / DAX → Power BI report`

The workbook contains Settings, SKU Master, Weekly Input and Frozen Baseline tables, plus documentation worksheets. Demand is supplied as an input, not forecast by the model. A new planning cycle requires the latest usable stock, demand, dated receipts and lifecycle parameters. The calculation horizon is derived from the approved SKU EOL dates, with one complete weekly input row per SKU through EOL. The original baseline is preserved separately.

### Weekly inventory balance

```text
PAB(t) = PAB(t-1) + confirmed receipts(t) + selected LTB receipt(t) - demand(t)
Physical stock(t) = MAX(0, PAB(t))
Backlog(t) = MAX(0, -PAB(t))
```

Negative net inventory means unmet demand, not negative physical stock. Backlog carries forward and is covered by later receipts.

### Final-buy recommendation

First calculate the cumulative net balance without any additional final buy. The model takes the greater of the terminal residual requirement deficit and the largest cumulative deficit from the planned receipt week onward. It clips the result at zero and rounds up positive requirements to the MOQ and order multiple. Run-down SKUs have no new LTB. Pre-receipt shortages are flagged separately, because a later order cannot cover them on time.

```text
Net LTB = MAX(0, residual target - no-buy terminal balance,
                 -MIN(no-buy balance from LTB receipt onward))
Recommended LTB = 0 if net LTB = 0; otherwise
                  CEILING(MAX(net LTB, MOQ), order multiple)
```

### Required stock, inventory gap and excess

Required stock is the minimum closing inventory needed to cover the largest future cumulative demand-minus-receipt deficit while protecting the terminal residual stock target. It can be calculated backwards:

```text
Target(EOL) = residual target
Target(t) = MAX(0, Target(t+1) + demand(t+1) - receipts(t+1))
Inventory gap(t) = PAB(t) - Target(t)
EOL excess units = MAX(0, Physical stock(EOL) - residual target)
EOL excess value = EOL excess units × unit cost
```

The original baseline is a separate comparison, not the minimum inventory requirement. A gap to baseline indicates a change in the plan; it is not automatically excess or shortage. Excess and shortage are calculated at SKU level before aggregation so that unrelated products do not offset each other.

### Scenario analysis

Low and High demand default to 90% and 110% of Base demand, rounded to the configured increment. Final-buy policies independently vary the base recommendation (with MOQ and multiples respected); selecting a demand scenario does not itself re-optimize the base recommendation. This isolates demand uncertainty from the purchasing decision. The scenario comparison is decision support, not proof of an economically optimal quantity.

## Business impact & simulated results

Base demand / Base plan, recalculated from the edited sample workbook:

| Metric | Result |
|---|---:|
| Opening stock | 200,700 units |
| Opening inventory value | $1,951,805 |
| Remaining demand | 277,630 units |
| Recommended final buy | 60,500 units |
| Proposed purchase investment | $598,250 |
| Projected EOL excess | 24,250 units |
| Projected EOL excess value | $210,955 |
| SKUs with projected weekly backlog | 3 of 12 |
| SKUs with projected EOL excess | 11 of 12 |
| Projected EOL backlog | 1,980 units |

| Base demand | Lean -10% | Base plan | Protect +10% | No new buy |
|---|---:|---:|---:|---:|
| Purchase investment | $544,700 | $598,250 | $676,750 | $0 |
| EOL excess value | $199,919 | $210,955 | $289,455 | $199,919 |
| EOL backlog | 6,400 | 1,980 | 1,980 | 61,400 |
| Shortage-risk SKUs | 6 | 3 | 3 | 6 |

### Decision examples

- **EL-102, USB-C 30W charger:** 22,040 demand − 5,300 usable stock − 1,500 confirmed receipts = 15,240 units. The 500-unit order multiple increases the recommendation to 15,500. A projected 1,010-unit backlog still occurs in W04, before the W05 receipt. Investigate earlier delivery rather than simply buying more.
- **EL-103, power bank:** 5,710 excess units after the 500-unit approved reserve, valued at $71,946. No additional buy is required; review existing supply and depletion options.
- **EL-109, wireless mouse:** 1,980 units of terminal backlog under Base demand, with new buying locked. Investigate allocation and feasible availability protection.
- The power bank, webcam and keyboard account for about 77.6% of the projected EOL excess value. Prioritize these products for excess reduction, alongside a separate shortage-risk worklist.

Under Base demand, the modeled Base plan reduces terminal backlog by 59,420 units (96.8%) versus the modeled No new buy scenario. Under High demand, the same Base plan leaves 17,400 units of terminal backlog and $105,480.50 of excess. These comparisons demonstrate the model's ability to reveal trade-offs; no actual savings or service improvements have been measured.

## Model demonstration

The report has four decision views. The screenshots below are taken from the actual Power BI Desktop report; the four main views use the latest signed version.

| View | How to demonstrate |
|---|---|
| Portfolio Overview | Select Base demand and Base plan; identify excess exposure and shortage-risk SKUs. |
| Last-Time Buy | Select EL-102; compare the no-buy and proposed-buy balances and investigate W04 backlog. |
| Inventory Run-Down | Select EL-109 to investigate terminal backlog or EL-111 to investigate excess. |
| SKU Detail | Inspect weekly demand, receipts, net balance, physical inventory, backlog and required stock. |

### Power BI Desktop report screenshots

![Last-Time Buy](screenshots/02_Last_Time_Buy.png)

![Inventory Run-Down](screenshots/03_Inventory_Run_Down.png)

![SKU Detail](screenshots/04_SKU_Detail.png)

### Model architecture and supporting example

![Model architecture](screenshots/05_Model_Architecture.png)

![EL-102 supply timing example](screenshots/06_EL102_Shortage.png)

The editable [Excel input workbook](Inventory_Planning_Input.xlsx) contains the calculation explanations in the **Logic** worksheet.

Refresh test: change EL-101 opening SOH from 9,800 to 10,800 in the input workbook, save and refresh. With other inputs unchanged, the expected recommended LTB falls from 16,000 to 15,000. Restore the original workbook after demonstrating.

## How to run locally

1. Download or clone the complete project, including the `.Report` and `.SemanticModel` directories alongside the `.pbip` file. Power BI Desktop for Windows is required.
2. Keep the Excel workbook available locally. In Power Query, set `InputWorkbookPath` to its actual location (the original sample defaults to `C:\LTB_EOL_V3\Inventory_Planning_Input.xlsx`).
3. Open the `.pbip` in Power BI Desktop and refresh. Confirm Base demand / Base plan results against the table above.
4. Update the Excel inputs, save, close the workbook and refresh again. When extending EOL, supply all additional weekly data. Preserve the Frozen Baseline.

## Assumptions and limitations

- One stocking DC per SKU; weekly receipts are treated as available for that week.
- Unfulfilled demand is backordered; no lost-sales, batch expiry, inventory transfer optimization or automatic purchasing is modeled.
- Dynamic planning requires complete input data and approved lifecycle dates. The model does not forecast demand.
- Inventory exposure is valued at unit cost, not a realized write-off. No company deployment, actual financial savings or realized service improvements are claimed.
- The numeric reference calculations have been independently reproduced from the sample workbook. Confirm the final report refresh and visual behavior in Power BI Desktop before publication.

## Tools

Excel · Power Query (M) · Power BI Desktop · DAX · PBIP · Git / GitHub

## Native Power BI demonstration

The model is showcased through actual Power BI Desktop screenshots. No live Power BI Service embed is available. The HTML companion is not used as the portfolio demonstration.

## Publication status

The latest signed screenshots, editable workbook and PBIP entry file are included. The PBIP entry file points to `EOL Inventory.Report`; the corresponding signed `.Report` and `.SemanticModel` directories have not yet been supplied, so the complete edited native project cannot be opened from this repository alone. All results are simulated, not realised company savings.
