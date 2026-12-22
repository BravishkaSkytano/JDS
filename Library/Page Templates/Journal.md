---
tags: meta/template/page
suggestedName: "10-19 Life Admin/11 Me & other living things/ 11.01 Journal/${os.date(\"%Y/%m-%B/%Y-%m-%d\")}"
confirmName: false
openIfExists: true
frontmatter: |
  tags: ${config.get("journal.tag")}
  date: "${date.today()}"
---
* |^|