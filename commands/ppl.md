---
description: "Add or update a person you interacts with in the wiki (wiki/entities/people/). Usage: /ppl <Name> <role/relationship/notes>. Also: /ppl list, /ppl lookup <name>, /ppl edit <name>."
---

Invoke the `ppl` skill from the `digital-brain` plugin. Follow its SKILL.md exactly: parse `$ARGUMENTS` to extract the person's name and the free-text role/context tail, create or update `wiki/entities/people/<Full Name>.md` with proper Obsidian frontmatter (`entity_type: person`, role, relationship, tags), register the person in `wiki/entities/people/_index.md`, add an entry under `## Entities` in `wiki/index.md`, append to `wiki/log.md`, and confirm. After running, future wiki writes MUST wikilink every mention of this person as `[[<Full Name>]]`.
