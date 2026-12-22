---
tags: meta/template
suggestedName: "${config.get(\"journal.prefix\")}${os.date(\"%Y/%m-%B/%Y-%m-%d\")}"
confirmName: true
openIfExists: true
frontmatter: |
  tags: ${config.get("journal.tag")}
  date: "${date.today()}"
---
* |^|