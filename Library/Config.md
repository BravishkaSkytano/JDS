This page holds configuration for your SilverBullet space. See [[^Library/Std/Config]] for all options and defaults.

Run ${widgets.commandButton "System: Reload"} to reload.

## User configuration
Anything you add to the block below is yours, edit freely.

```space-lua
-- boot: true
-- Add custom configuration here, e.g.:
-- config.set("shortWikiLinks", false)

-- Each page tagged #book, #idea or #person gets its icon wherever it’s listed or linked.
-- The schema turns a book’s frontmatter into a form with a status picker and a rating.
tag.define {
  name = "book",
  icon = "book",
  schema = {
    type = "object",
    properties = {
      author = schema.string(),
      series = schema.string(),
      status = schema.enum { "to read", "reading", "finished", "paused", "abandoned" },
      rating = schema.nullable "number",
    },
  },
}

tag.define {
  name = "series",
  icon = "library",
}

tag.define {
  name = "idea",
  tagPage = "Ideas",
  icon = "lightbulb",
}

tag.define {
  name = "person",
  icon = "user",
}

-- priority: 1
config.set("journalExplorer", {
  journalPathPattern = "10-19 Life Admin/11 Me & other living things/ 11.01 Journal/#year#/#month#-#monthname#/#year#-#month#-#day#",
  snippetStartMarker = "## What's been on your mind?",
  monthNames  = {"January","February","March","April","May","June","July","August","September","October","November","December"},
  dayNames    = {"Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"},
})
```

## Managed by the Workbench
The block below is maintained by the ${widgets.commandButton("Configuration", "Configuration: Open")} tab of the Workbench. Prefer editing it there, although simple hand edits should survive.

```space-lua
-- managed-by: configuration-manager
-- boot: true
config.set("workbench.pinnedTags", {"page", "task", "journal"})
config.set("linkWriteFormat", "shortest-suffix")
config.set("journal.prefix", "10-19 Life Admin/11 Me & other living things/ 11.01 Journal/")
config.set("github.name", "BravishkaSkytano")
config.set("github.email", "65601594+BravishkaSkytano@users.noreply.github.com")
config.set("view.defaults", {
  ["std.spaceTree"] = {
    dock = "lhs",
    open = true,
    width = 360,
  },
})
config.set("sync.documents", true)
config.set("journal.template", "Library/Page Templates/Journal")
config.set("theme", "Library/Themes/Catppuccin/Mocha")
config.set("fonts.editor", "crimson-pro")
```

```space-lua
-- managed-by: workbench-schemas
-- boot: true
-- priority: -10
tag.define {
  name = "journal",
  schema = {
    type = "object",
    properties = {date = schema.date()},
  },
}
config.set({"tags", "journal", "pageDecoration", "icon"}, "pen-tool")
config.set({"tags", "journal", "icon"}, "pen-tool")
```