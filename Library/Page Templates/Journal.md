---
tags: meta/template/page
suggestedName: "${date.today()}/${date.today()}/${date.today()}"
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