
```dataview
TABLE Status, Created, file.link
FROM "10_Projects"
WHERE Status = "active"
SORT file.ctime DESC
```

```dataview
TABLE length(filter(file.tasks, (t)=>!t.completed)) AS "Open Tasks"
FROM "10_Projects"
WHERE Status = "active"
SORT file.mtime DESC
```

```dataview
table file.link as "Project"
from "10_Projects"
where length(filter(file.tasks, (t) => !t.completed)) = 0
And file.name != "_Active projects"
```