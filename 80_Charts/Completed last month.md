```dataview
TABLE completed AS Completed
FROM "10_Projects"
WHERE completed
    AND completed >= date(today) - dur(4 weeks)
SORT completed DESC
```
