---
description: "Create a Linear issue via MCP and mirror as a vault note under wiki/notes/. Defaults: team INV, current sprint, assignee you. Usage: /task <title> [@<Person>] [sprint:current|next|none] [team:<KEY>] [priority:<urgent|high|med|low>] [due:<YYYY-MM-DD>]."
---

Invoke the `task` skill from the `digital-brain` plugin. Follow its SKILL.md exactly: parse `$ARGUMENTS` for title, `@<Person>` assignee (default you), `sprint:` cycle (default current), `team:` key (default from `wiki/daily/_config.json` → `INV`), `priority:`, `due:`. Resolve team UUID via `list_teams`, assignee via `list_users`, current cycle via `list_cycles`. Call `mcp__claude_ai_Linear__save_issue`. Then mirror as a vault note (`note_kind: task`, `linear: <ID>`) under `wiki/notes/`, register in `wiki/notes/_index.md`, touch `wiki/hot.md` only if due ≤ 24h, append to `wiki/log.md`. Confirm with the Linear URL and the mirror note path.
