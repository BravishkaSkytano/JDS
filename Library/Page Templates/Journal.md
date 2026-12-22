---
tags: meta/template/page
command: "Journal: Today"
suggestedName: "${os.date(\"%Y/%m-%B/%Y-%m-%d\")}"
confirmName: false
openIfExists: true
frontmatter: |
  tags: ${config.get("journal.tag")}
  date: "${date.today()}"
---
* |^|