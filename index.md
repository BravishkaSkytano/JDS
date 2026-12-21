
${home.greeting "Yoela"}

${widgets.commandButton("Quick note", "Quick Note")} ${widgets.commandButton("Today’s journal", "Journal: Today")}

${home.tiles()}

${query[[
  from p = index.contentPages()
  where type(p.name) == "string" and p.name:startsWith("Inbox/")
  select {
    name = markdown.link(p.name),
    size = p.size,
    contentType = p.contentType,
    created = p.created,
    lastModified = p.lastModified,
    perm = p.perm,
    tags = p.tags,
    aliases = p.aliases,
    pageDecoration = p.pageDecoration,
    ["pageDecoration.icon"] = (p.pageDecoration and p.pageDecoration.icon),
    date = p.date
  }
]]}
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

# Tasks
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

