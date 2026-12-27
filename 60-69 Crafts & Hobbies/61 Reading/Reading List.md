Every book I’m reading, have read, or want to read, collected from pages tagged `#book`.

## Currently Reading

${query[[
  from b = index.contentPages("book")
  where b.status == "reading"
  order by b.rating desc
  select {
    Book = markdown.link(b.name),
    Author = b.author
  }
]]}

## Paused

${query[[
  from b = index.contentPages("book")
  where b.status == "paused"
  order by b.rating desc
  select {
    Book = markdown.link(b.name),
    Author = b.author
  }
]]}

## Finished

${query[[
  from b = index.contentPages("book")
  where b.status == "finished"
  order by b.rating desc
  select {
    Book = markdown.link(b.name),
    Author = b.author,
    Rating = b.rating and string.rep("★", b.rating)
  }
]]}

## Abandoned

${query[[
  from b = index.contentPages("book")
  where b.status == "abandoned"
  order by b.rating desc
  select {
    Book = markdown.link(b.name),
    Author = b.author,
    Rating = b.rating and string.rep("★", b.rating)
  }
]]}

## Want To Read

${query[[
  from b = index.contentPages("book")
  where b.status == "to read"
  order by b.rating desc
  select {
    Book = markdown.link(b.name),
    Author = b.author
  }
]]}
