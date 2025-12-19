Area:: Self
Review:: monthly
Purpose:: Uncover some new rooms in the Oldest House


# 🏢 Self

## 🌿 Active Projects
```dataview
TABLE WITHOUT ID
  file.link AS Project,
  Status,
  Due,
  length(filter(file.tasks, (t) => !t.completed)) AS "Open Tasks"
FROM "10_Projects"
WHERE Area = "Self" AND (Status = "active" OR Status = "someday" OR Status = "on hold")
SORT Due ASC, file.name ASC, Status ASC
 
