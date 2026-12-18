
```space-lua
home = {}

-- Widget links open pages through editor.navigate, so they work wherever the space is served
local function go(ref)
  return function()
    editor.navigate(ref)
  end
end

function home.events()
  local events = query[[
    from e = index.items "event"
    order by e.date
    select e
  ]]
  local rows = {}
  for _, e in ipairs(events) do
    local y, m, d = e.date:match "(%d+)-(%d+)-(%d+)"
    local time = os.time {
      year = tonumber(y),
      month = tonumber(m),
      day = tonumber(d),
      hour = 12,
    }
    table.insert(rows, dom.div {
      class = "home-event",
      dom.div {
        class = "home-date",
        dom.span { os.date("%b", time) },
        dom.strong { tostring(tonumber(d)) },
      },
      dom.span { e.name },
    })
  end
  return widget.htmlBlock(dom.div {
    class = "home home-events",
    table.unpack(rows),
  })
end
```

```space-style
/* Let the home widgets sit on the page without the usual widget frame */
.sb-lua-directive-block:has(.home) {
  border: none !important;
  background: none !important;
}

/* Notes on the fridge: cards on a faint wash of the accent */
.home {
  --home-card: var(--ui-accent-surface-color);
}
.home-note,
.home-events {
  border: 1px solid var(--ui-surface-border-color);
  border-radius: 12px;
  background: var(--home-card);
}

/* Chores and plans, each on one card */
.fam-events {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px 16px;
  padding: 14px 16px;
  font-size: 0.9em;
}
.fam-event {
  display: flex;
  align-items: center;
  gap: 10px;
}
.fam-date {
  display: flex;
  flex-direction: column;
  align-items: center;
  flex: none;
  width: 44px;
  padding: 4px 0;
  border-radius: 8px;
  background: var(--tone-accent-soft);
  line-height: 1.1;
}
.fam-date > span {
  font-size: 11px;
  font-weight: 600;
  color: var(--ui-accent-text-color);
}
.fam-date > strong {
  font-size: 1.15em;
  font-weight: 700;
}
```