
Area:: Finance
Review:: monthly
Purpose:: Maximize income and optimize spending in order to reach FIRE 


# 🏢 Finance

## 🌿 Active Projects
```dataview
TABLE WITHOUT ID
  file.link AS Project,
  Status,
  Due,
  length(filter(file.tasks, (t) => !t.completed)) AS "Open Tasks"
FROM "10_Projects"
WHERE Area = "Finance" AND (Status = "active" OR Status = "someday" OR Status = "on hold")
SORT Due ASC, file.name ASC, Status ASC

