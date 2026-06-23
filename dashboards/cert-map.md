# Cert Coverage Map

*Which chapters exercise which cert domain. Requires **Dataview**. Goal E1: every targeted domain touched by ≥1 chapter.*

```dataview
TABLE WITHOUT ID rows.file.link AS Chapters, length(rows) AS "# chapters"
FROM "chapters"
FLATTEN cert_domains AS domain
GROUP BY domain
SORT length(rows) DESC
```

## Chapters still missing a cert mapping
```dataview
LIST FROM "chapters"
WHERE length(cert_domains) = 0
SORT chapter ASC
```

> Cert domain labels are placeholders — **verify the current NVIDIA / AWS / PMI catalogs** before committing to specific exams. See [[cert-roadmap]].
