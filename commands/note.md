---
description: "Capture a short, time-bound note (task or reminder) under wiki/notes/. Auto-expires after 7 days. Usage: /note <text>, /note task <text>, /note reminder <text>, /note list, /note done <id>, /note clear."
---

Invoke the `note` skill from the `digital-brain` plugin. Follow its SKILL.md exactly: parse `$ARGUMENTS` to extract optional kind (`task`|`reminder`), due time (`by …` / `tomorrow` / `in Nh|Nd` — default today 18:00 or tomorrow 09:00), and `@Person` assignee. Create `wiki/notes/<YYYY-MM-DD>-<HHMM>-<slug>.md` with frontmatter (`note_kind`, `due`, `expires` = created + 7d, `status: open`, `assignee`). Update `wiki/notes/_index.md`, touch `wiki/hot.md` only if `due` ≤ 24h, wikilink any `@Person` mentions (file via `ppl` flywheel if new), and append to `wiki/log.md`. Always run the 7-day expiration sweep first.
