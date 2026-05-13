---
type: meta
title: "Operation Log"
updated: 2024-01-01
---

# Operation Log

Append-only log of wiki operations. Each entry is a single line:

```
2024-01-01 12:00 | ingest | wiki/sources/Example.md | summary
```

Entries get folded by `/wiki-fold` once they reach 2^k records.
