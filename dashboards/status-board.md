# Status Board

*Live progress, generated from chapter frontmatter. Requires the **Dataview** plugin.*

## All chapters
```dataview
TABLE WITHOUT ID
  ("Ch " + chapter) AS "#",
  file.link AS Chapter,
  status AS Status,
  season AS Season,
  pm_artifact AS "PM artifact"
FROM "chapters"
SORT chapter ASC
```

## In flight
```dataview
TABLE WITHOUT ID file.link AS Chapter, status, video_status, blog_status
FROM "chapters"
WHERE status != "planned"
SORT chapter ASC
```

## By season
```dataview
TABLE WITHOUT ID rows.file.link AS Chapters
FROM "chapters"
GROUP BY season
SORT rows.chapter ASC
```
