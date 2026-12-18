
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

/* The header: a title note and tonight’s dinner */
.home-header {
  display: flex;
  align-items: stretch;
  gap: 10px;
}
.fam-title {
  flex: 1;
  padding: 16px 18px;
}
.fam-title h1 {
  margin: 0;
  font-size: 1.8em;
  font-weight: 700;
  letter-spacing: -0.02em;
  color: var(--ui-accent-text-color);
}
.fam-title p {
  margin: 2px 0 12px;
  font-size: 0.9em;
  color: var(--subtle-color);
}
.fam-tonight {
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 2px;
  min-width: 180px;
  padding: 14px 18px;
  border-color: transparent;
  background: var(--ui-accent-color);
  color: var(--ui-accent-contrast-color);
}
.fam-tonight > span {
  font-size: 13px;
  font-weight: 500;
  opacity: 0.85;
}
.fam-tonight > strong {
  font-size: 1.3em;
  font-weight: 700;
  letter-spacing: -0.01em;
}
.fam-tonight a {
  color: inherit !important;
}
.fam-faces {
  display: flex;
  padding-left: 6px;
}
.fam-faces .fam-avatar {
  width: 32px;
  height: 32px;
  margin-left: -6px;
  box-shadow: 0 0 0 2px var(--fam-card);
}

/* Avatars: one color per person */
.fam-avatar {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: none;
  width: 26px;
  height: 26px;
  border-radius: 50%;
  color: #fff;
  font-size: 0.8em;
  font-weight: 700;
}
.fam-mia {
  background: #be123c;
}
.fam-leo {
  background: #0369a1;
}
.fam-noor {
  background: #7e22ce;
}
.fam-finn {
  background: #15803d;
}

/* One card per dinner; today’s is filled with the accent */
.fam-meals {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 8px;
}
.fam-meal {
  display: flex;
  flex-direction: column;
  gap: 2px;
  padding: 8px 10px 10px;
  border-radius: 10px;
  font-size: 0.8em;
  line-height: 1.3;
}
.fam-day {
  font-size: 12px;
  font-weight: 650;
  color: var(--ui-accent-text-color);
}
.fam-dish {
  font-weight: 600;
}
.fam-cook {
  color: var(--subtle-color);
}
.fam-meal.fam-today {
  border-color: transparent;
  background: var(--ui-accent-color);
}
.fam-today .fam-day,
.fam-today .fam-dish,
.fam-today .fam-cook,
.fam-today .fam-cook a {
  color: var(--ui-accent-contrast-color) !important;
  text-decoration-color: color-mix(in srgb, var(--ui-accent-contrast-color) 50%, transparent);
}

/* Chores and plans, each on one card */
.fam-chores,
.fam-events {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px 16px;
  padding: 14px 16px;
  font-size: 0.9em;
}
.fam-chore a {
  color: inherit !important;
  text-decoration: none !important;
  cursor: pointer;
}
.fam-chore a:hover {
  color: var(--ui-accent-text-color) !important;
  text-decoration: underline !important;
}
.fam-chore,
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