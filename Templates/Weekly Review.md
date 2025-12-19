# 🧭 Weekly Review – {{date:YYYY-MM-DD}}

## 📥 1. Clear Inbox
- [ ] Process everything in [[Inbox]]

---

## 🧮 2. Review Active Projects
```dataview
TABLE Status, Created
FROM "10_Projects"
WHERE Status = "active"
SORT file.ctime DESC
```

---

## ⚙️ 3. Check Next Actions by Context
### 💻 @computer
```tasks
not done
path includes 10_Projects
tag includes computer
group by filename
sort by priority desc
hide task count
hide backlink
```

### 🏡 @home
```tasks
not done
path includes 10_Projects
tag includes home
group by filename
sort by priority desc
hide task count
hide backlink
```

---

## ⏳ 4. Waiting For
```tasks
not done
path includes 10_Projects
heading includes waiting
sort by due
group by filename
hide backlink
```

---

## 🌱 5. Someday / Maybe
Review [[40_Someday_Maybe]]

---

## 🧭 6. Projects with No Next Action
```dataview
LIST
FROM "10_Projects"
WHERE Status = "active"
AND length(filter(file.tasks, (t) => !t.completed)) = 0
```


## 📝 7. Notes from previous week

Add here
