The widgets and buttons for my homepage, inspired by [a showcase on SilverBullet’s website](https://silverbullet.md/personal).

# Implementation
```space-lua

home = {}

-- Widget links open pages through editor.navigate
local function go(ref)
  return function()
    editor.navigate(ref)
  end
end

-- Greeting widget
function home.greeting(name)
  local hour = tonumber(os.date "%H")
  local part = hour < 12 and "morning" or hour < 18 and "afternoon" or "evening"
  local date = os.date "%A" .. " " .. tonumber(os.date "%d") .. " " .. os.date "%B"

  return widget.htmlBlock(dom.div {
    class = "home home-greeting",
    dom.h1 { "Good " .. part .. ", " .. name },
    dom.p { date },
  })
end


-- Random quote widget
function home.quote()
  local quotes = query[[
    from q = index.objects("quote")
    select q
  ]]

  if #quotes == 0 then
    return widget.htmlBlock(dom.div {
      class = "home home-quote",
      dom.p { "No quotes found." },
    })
  end

  local chosen = quotes[math.random(#quotes)]

  return widget.htmlBlock(dom.div {
    class = "home home-quote",
    dom.a {
      class = "home-quote-link",
      onclick = go(chosen.page),
      dom.blockquote {
        chosen.text,
      },
      dom.span {
        class = "home-quote-source",
        "From: " .. chosen.page:match("[^/]+$"),
      },
    },
  })
end

-- Dashboard tile
local function tile(value, label, page)
  return dom.a {
    class = "home-tile",
    onclick = go(page),
    dom.strong { tostring(value) },
    dom.span { label },
  }
end

-- Dashboard tiles widget
function home.tiles()
  local books = query[[
    from p = index.contentPages "book"
    select p
  ]]

  local reading, wantToRead, finished, paused, abandoned = "–", 0, 0, 0, 0

  for _, b in ipairs(books) do
    if b.status == "to read" then
      wantToRead = wantToRead + 1
    end
    if b.status == "reading" then
      reading = b.name
    end
    if b.status == "finished" then
      finished = finished + 1
    end
    if b.status == "paused" then
      paused = paused + 1
    end
    if b.status == "abandoned" then
      abandoned = abandoned + 1
    end
  end

  local openTasks = query[[
    from t = index.tasks()
    where not t.done
  ]]

  local quotes = query[[
    from p = index.objects "quote"
    order by p.text desc
  ]]

  local quickNotes = query[[
    from p = index.pages ""
    where p.name:startsWith("Inbox/")
    order by p.name desc
  ]]

  return widget.htmlBlock(dom.div {
    class = "home home-tiles",
    tile(#quotes, "quotes", "index"),
    tile(#openTasks, "open tasks", "index"),
    tile(#quickNotes, "quick notes", quickNotes[1].name),
    tile(finished, "books finished", "Reading List"),
    tile(paused, "books paused", "Reading List"),
    tile(abandoned, "books abandoned", "Reading List"),
    tile(wantToRead, "books left to read", "Reading List"),
    dom.a {
      class = "home-tile home-tile-wide",
      onclick = go(reading),
      dom.span { "Reading now" },
      dom.em { reading },
    },
  })
end
```

# Style
```space-style
/* Let the home widgets sit on the page without the usual widget frame */
.sb-lua-directive-block:has(.home) {
  border: none !important;
  background: none !important;
}

/* Greeting and date */
.home-greeting h1 {
  font-size: 2em;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0.2em 0 0;
}
.home-greeting p {
  margin: 0.1em 0 0;
  color: var(--subtle-color);
}
.home-quote-link {
  display: block;
  color: inherit;
  text-decoration: none;
  cursor: pointer;
}

.home-quote-link blockquote {
  font-style: italic;
  font-size: 1.15em;
  border-left: 3px solid var(--ui-accent);
  padding-left: 1em;
  margin: 0;
}

.home-quote-source {
  display: block;
  text-align: right;
  font-size: 0.85em;
  opacity: 0.7;
  margin-top: 0.75em;
}

.home-quote-link:hover blockquote {
  color: var(--ui-accent);
}
/* Stat tiles, with a wide “Reading now” tile below them */
.home-tiles {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}
.home-tile {
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 14px 16px;
  border: 1px solid var(--ui-surface-border-color);
  border-radius: 12px;
  background: var(--ui-accent-surface-color);
  color: var(--root-color) !important;
  text-decoration: none !important;
  cursor: pointer;
}
.home-tile:hover {
  border-color: var(--tone-accent-soft);
  background: var(--tone-accent-soft);
}
.home-tile strong {
  font-size: 1.9em;
  font-weight: 700;
  letter-spacing: -0.02em;
  line-height: 1;
  color: var(--ui-accent-text-color);
  font-variant-numeric: tabular-nums;
}
.home-tile > span {
  font-size: 13px;
  font-weight: 500;
  color: var(--subtle-color);
}
.home-tile-wide {
  grid-column: 1 / -1;
  flex-direction: row;
  align-items: baseline;
  gap: 10px;
  border-color: transparent;
  background: var(--ui-accent-color);
}
.home-tile-wide:hover {
  border-color: transparent;
  background: var(--ui-accent-strong-color);
}
.home-tile-wide > span,
.home-tile-wide > em {
  color: var(--ui-accent-contrast-color) !important;
}
.home-tile-wide > span {
  opacity: 0.8;
}
.home-tile-wide em {
  font-size: 1.05em;
  font-style: normal;
  font-weight: 600;
}
```