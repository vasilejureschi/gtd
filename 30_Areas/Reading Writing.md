Area:: Reading/Writing
Review:: monthly
Purpose:: Abstract exploration 


# 🏢 Reading/Writing

## 🌿 Active Projects
```dataview
TABLE WITHOUT ID
  file.link AS Project,
  Status,
  Due,
  length(filter(file.tasks, (t) => !t.completed)) AS "Open Tasks"
FROM "10_Projects"
WHERE Area = "Reading/Writing"  AND (Status = "active" OR Status = "someday" OR Status = "on hold")
SORT Due ASC, file.name ASC, Status ASC

```


## Book and articles list





## 📚 Reading List
### Fiction
- A Woman in Berlin
- Radu Aldulescu works
- Caietul Roxanei și alte jurnale
- Alter. ego.
- Manualul Îmblânzitorului de Cafele
- Ultimul avanpost
- Deania neagră
- Pervertirea (2013)
- Rosencrantz and Guildenstern Are Dead
- Daemon – Daniel Suarez
- The Martian – Andy Weir
- Gate: Jieitai Kanochi nite, Kaku Tatakaeri
- The Lobster (2015)
- Westworld (1973)
- Naked Lunch
- Les Jumeaux – Miracle Road

### Nonfiction
- https://jhap.du.ac.ir/article_488.html
- https://nassimtaleb.org/ 
- Jung Black Book  
- Jung Red Book
- Spring Boot Read theory
- Nassim Taleb everything
- Pimp by Iceberg
- How to Win Friends and Influence People
- Supernormal Stimuli – Deirdre Barrett
- The Lean Startup – Eric Ries
- Continuous Delivery – Jez Humble
- Succeeding with Agile – Mike Cohn
- Moral Mazes – Robert Jackall
- The Book of Life – Krishnamurti
- The Guide of the Perplexed – Maimonides
- The Power of Introverts – Susan Cain
- Refactoring Databases – Ambler & Sadalage
- The Annotated Turing – Charles Petzold
- Downshifting
- Ops Metametrics
- Bertrand Meyer – first edition
- De Tocqueville on America
- Schopenhauer