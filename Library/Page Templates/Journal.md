---
tags: meta/template
suggestedName: "${date.today()}"
confirmName: true
openIfExists: true
frontmatter: |
  tags: ${config.get("journal.tag")}
  date: "${date.today()}"
---
<—[[${date.yesterday()}]]

|^|

## Status Updates
* 

[[${date.tomorrow()}]] —>