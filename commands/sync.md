---
description: "Sync mentions, DMs, hot Slack topics, calendar, Linear into wiki daily folder (last 48h, 24h for DMs). Sources: Gmail, Slack, Linear, Google Calendar."
---

Invoke the `sync` skill from the `digital-brain` plugin. Follow its SKILL.md exactly: pull from Gmail, Slack, Linear, and Google Calendar for the last 48h (24h for Slack DMs), file results into `wiki/daily/<today>/{mentions.md, topics.md, linear.md, calendar.md}`, dedupe by stable ID if the date folder already exists, append new items under `## Update HH:MM`, and print all collected items as bullets grouped by source at the end.
