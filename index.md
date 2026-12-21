
${home.greeting "Yoela"}

${widgets.commandButton("Quick note", "Quick Note")} ${widgets.commandButton("Today’s journal", "Journal: Today")}

${home.tiles()}

# Journal
${query[[
  from p = index.pages "journal"
  order by p.name desc
  limit 5
  select templates.pageItem(p)
]]}

# Projects
${query[[
  from p = index.contentPages "project"
  order by p.name
  select templates.pageItem(p)
]]}

# Lists
${query[[
  from p = index.contentPages "list"
  order by p.name
  select templates.pageItem(p)
]]}

# [[Money]]
My [[Monthly Budget|monthly budget]] and [[Emergency Fund|emergency fund]] are linked worksheets: change a number on one page and see the others recalculate.

# People
${query[[
  from p = index.contentPages "person"
  order by p.name select templates.pageItem(p)
]]}

# [[Ideas]]
${query[[
  from p = index.contentPages "idea"
  order by p.name
  select templates.pageItem(p)
]]}

# Up next
${query[[
  from t = index.tasks()
  where not t.done
  order by t.page desc
  limit 3
  select templates.taskItem(t)
]]}


# Recent quick notes
${widgets.commandButton("Create quick note", "Quick Note")}

${query[[
  from p = index.subPages("Inbox")
  order by p.lastModified desc
  limit 10 select templates.fullPageItem(p)
]]}

# Recent journal entries
${widgets.commandButton("Today's entry", "Journal: Today")}

${query[[
  from j = index.contentPages("journal")
  order by j.date desc
  limit 14
  select templates.pageItem(j)
]]}

# Recent incomplete tasks
${query[[
  from t = index.tasks()
  where not t.done
  order by t.pageLastModified
  desc limit 10
  select templates.taskItem(t)
]]}

# Recently modified pages
${query[[
  from p = index.contentPages()
  order by p.lastModified desc
  select templates.fullPageItem(p)
]]}

# Aspiring pages
${query[[
  from t = index.aspiringPages()
  select { target = t.name, linkedFrom = t.page }
]]}

