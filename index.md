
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
  select template.new[==[
    * [ ] [[${page}]]: ${name}
  ]==](t)
]]}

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

# JDex

## 10-19 Life Admin

- 11 Me & other living things
- 12 Where I live & how I get around
- 13 Money earned, spent, saved, & owed
- 14 My online life
- 15 Travel, events, & entertainment

## 20-29 Education & Academics

- 21 Degree programs
- 22 Self-paced programs
- 23 Course archive & transcripts

## 30-39 Research & Notes

- 31 Religion & theology
- 31 Religion & Theology
│
├── 31.1 Biblical Studies
│   ├── Old Testament
│   ├── New Testament
│   ├── Biblical Languages
│   └── Biblical Canon
│
├── 31.2 Biblical Hermeneutics
│   ├── Exegesis
│   ├── Eisegesis
│   ├── Historical-Grammatical Method
│   ├── Literary Interpretation
│   ├── Biblical Typology
│   └── Textual Criticism
│
├── 31.3 Theology & Doctrine
│   ├── Theology Proper
│   ├── Christology
│   ├── Pneumatology
│   ├── Soteriology
│   ├── Ecclesiology
│   └── Eschatology
│
├── 31.4 Church History
│   ├── Early Church
│   ├── Medieval Church
│   ├── Reformation
│   └── Modern Christianity
│
├── 31.5 Christian Traditions & Denominations
│
├── 31.6 Comparative Religion
│
├── 31.7 Spirituality & Religious Practice
│
├── 31.8 Apologetics & Religious Philosophy
│
└── 31.9 Theologians & Religious Figures
- 32 Philosophy & ethics
- 33 Tech, coding, & emerging tech
- 34 History & historical figures
- 35 Science & natural sciences
- 36 Geography & civilizations
- 37 Psychology & behavioral sciences
- 38 Social sciences & politics
- 39 Reference & interdisciplinary research

## 40-49 Writing Projects & Craft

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

- 61 Fiber arts
- 62 Reading
