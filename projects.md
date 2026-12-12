# Project examples

[Back to portfolio](./README.md#selected-projects)

## Spend Cube

I built a spend analysis tool from Excel exports with inconsistent supplier names and category labels. The handover had to let another team check the source rows, test the transformations, and keep the mappings up to date.

This example uses fictional supplier names and amounts.

| Supplier in export | Category in export | Amount | Standard supplier | Standard category |
| --- | --- | ---: | --- | --- |
| Northwind Components GmbH | Components | €1,200 | Northwind Components | Parts |
| NORTHWIND COMPONENTS | Parts & spares | €800 | Northwind Components | Parts |
| Contoso Freight | Logistics | €450 | Contoso Freight | Freight |

After normalization, the two Northwind rows total **€2,000** under Parts. The source and normalized totals both come to **€2,450**. Those two figures give the next owner a quick check that the mapping combined the right rows and kept every euro.

## WorkOS

WorkOS separates what the agent can inspect from what it can change. This example uses a fictional task and owner.

1. **Plan.** Ask the agent to assign the task “Refresh supplier list” to Sam. The agent reads the task and proposes changing its owner from unassigned to Sam.
2. **Review and approve.** Inspect the proposed change. The task stays unassigned until the user approves the plan.
3. **Apply and review.** WorkOS applies the approved change. The resulting task and audit entry let the user check what changed.
