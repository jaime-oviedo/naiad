# Cost Dashboard

*Rolled up from chapter frontmatter (`cost_to_date`) and the [[cost-ledger]]. Requires **Dataview**.*

## Cost by chapter
```dataview
TABLE WITHOUT ID file.link AS Chapter, cost_to_date AS "Cost to date"
FROM "chapters"
WHERE cost_to_date > 0
SORT chapter ASC
```

## Running total
```dataview
TABLE WITHOUT ID sum(rows.cost_to_date) AS "Total so far"
FROM "chapters"
GROUP BY true
```

> The authoritative line-item record is [[cost-ledger]]; chapter `cost_to_date` is the per-chapter roll-up for quick dashboards.
