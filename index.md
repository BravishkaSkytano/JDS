
${home.greeting "Yoela"}

${widgets.commandButton("Quick note", "Quick Note")} ${widgets.commandButton("Today’s journal", "Journal: Today")} ${widgets.commandButton("Theme: Select")} ${widgets.commandButton("Theme: Toggle Light/Dark")}

${home.quote()}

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

# [[Ideas]]
${query[[
  from p = index.contentPages "idea"
  order by p.name
  select templates.pageItem(p)
]]}

# Goals

# Tasks
${query[[
  from t = index.tasks()
  where not t.done
  order by t.page desc
  limit 3
  select template.new[==[
    * [ ] [[${page}]]: ${name}
  ]==](t)
]]}

# JDex
* [[10-19 Life Admin]]
* [[20-29 Education & Academics]]
* [[30-39 Research & Notes]]
* [[40-49 Writing Projects & Craft]]

# Aspiring pages
${query[[
  from t = index.aspiringPages()
  limit 10
  select {
    target = t.name,
    linkedFrom = markdown.link(t.page)
  }
]]}

# Recently modified pages
${query[[
  from p = index.contentPages()
  order by p.lastModified desc
  limit 5
  select {
    name = markdown.link(p.name),
    lastModified = p.lastModified
  }
]]}


- 11 Me & other living things
- 12 Where I live & how I get around
- 13 Money earned, spent, saved, & owed
- 14 My online life
- 15 Travel, events, & entertainment

- 21 Degree programs
- 22 Self-paced programs

- 31 Religion & theology
- 32 Philosophy & ethics
- 33 Tech, coding, & emerging tech
- 34 History & historical figures
- 35 Science & natural sciences
- 36 Geography & civilizations
- 37 Psychology & behavioral sciences
- 38 Social sciences & politics
- 39 Reference & interdisciplinary research

- 41 Manuscripts & longform
- 42 Poetry & short stories
- 43 Essays & blog posts
- 44 Craft & writing techniques

## 50-59 Worldbuilding & Lore

- 51 Overviews, timelines, & cosmology
- 52 Geography, maps, & locations
- 53 Species, races, & factions
- 54 Cultures, religions, & societies
- 55 Magic, technology, & mechanics

## 60-69 Crafts & Hobbies

- 61 Reading
- 62 Fiber arts
