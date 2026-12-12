# Project examples

[Back to portfolio](./README.md#selected-projects)

## Spend Cube

**Case study published Dec 2026**

I built a spend analysis tool from Excel exports with inconsistent supplier names and category labels. The handover had to let another team check the source rows, test the transformations, and keep the mappings up to date.

This example uses fictional supplier names and amounts.

| Supplier in export | Category in export | Amount | Standard supplier | Standard category |
| --- | --- | ---: | --- | --- |
| Northwind Components GmbH | Components | €1,200 | Northwind Components | Parts |
| NORTHWIND COMPONENTS | Parts & spares | €800 | Northwind Components | Parts |
| Contoso Freight | Logistics | €450 | Contoso Freight | Freight |

After normalization, the two Northwind rows total **€2,000** under Parts. The source and normalized totals both come to **€2,450**. Those two figures give the next owner a quick check that the mapping combined the right rows and kept every euro.

## WorkOS

**MVP built Feb 2026 · Demo recorded Dec 2026**

WorkOS separates what the agent can inspect from what it can change. This recording uses the app’s built-in test planner and a fictional company.

[Watch the 23-second screen recording](./workos-approval-demo.mp4?raw=true)

1. **Plan.** Ask WorkOS to add Cedar Demo Supply. The assistant prepares a proposed database change.
2. **Review and approve.** The company record is absent while the plan is pending. The user reviews the proposed change and clicks **Apply**.
3. **Verify.** WorkOS creates the company and records the action in SQLite. The video ends with the saved audit entry, including the action, result, and plan ID.
