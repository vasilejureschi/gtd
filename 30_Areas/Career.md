Area:: Career
Review:: monthly
Purpose:: Deliver value through engineering, design, and continuous professional growth.


# 🏢 Career

## 🌿 Active Projects
```dataview
TABLE WITHOUT ID
  file.link AS Project,
  Status,
  Due,
  length(filter(file.tasks, (t) => !t.completed)) AS "Open Tasks"
FROM "10_Projects"
WHERE Area = "Career" AND (Status = "active" OR Status = "someday" OR Status = "on hold")
SORT Due ASC, file.name ASC, Status ASC


