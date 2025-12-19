<%*
const name = await tp.system.prompt("Project name?");
if (!name) { throw new Error("Cancelled"); }

await tp.file.rename(name);
await tp.file.move(`10_Projects/${name}`);

const AREAS = ["Family","Health","Home","Self","Career","Finance","Reading"];
const area = await tp.system.suggester(AREAS, AREAS, true, "Area?");

const outcome = await tp.system.prompt("Desired outcome?") ?? "";
const nextAction = await tp.system.prompt("First next action?") ?? "";

const CONTEXTS = ["home","computer","calls","errands"];
const context = await tp.system.suggester(CONTEXTS, CONTEXTS, true, "Context?");
%>
# <%* tR += name %>
Status:: active
Created:: <% tp.date.now("YYYY-MM-DD") %>
Review:: weekly
Area:: <%* tR += area %>

## 🎯 Outcome
<%* tR += outcome %>

## 🪜 Next Actions
- [ ] <%* tR += nextAction %> #<%* tR += context %>

## ⏳ Waiting For

## 📂 Reference
- [[Inbox]]

## 📝 Notes
