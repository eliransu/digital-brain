# Attribution

This repository is a derivative of upstream open-source work. Credit
where credit is due.

## Upstream: claude-obsidian by Agrici Daniel

- Repository: https://github.com/AgriciDaniel/claude-obsidian
- Author: [Agrici Daniel](https://github.com/AgriciDaniel) (AI Marketing Hub)
- Blog post: https://agricidaniel.com/blog/claude-obsidian-ai-second-brain
- License: MIT

The entire skill engine — `skills/`, `hooks/`, `agents/`, `commands/`,
`bin/`, `scripts/`, `.claude-plugin/`, `WIKI.md`, the Obsidian vault
scaffold, the DragonScale Memory extension, and the multi-agent
bootstrap files (`.cursor/`, `.windsurf/`, `.github/copilot-instructions.md`) —
originates from Agrici Daniel's `claude-obsidian` project. The MIT
copyright notice in `LICENSE` is retained per the upstream license.

If you came here looking for the original, go star
[AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian)
first.

## Pattern: Karpathy's LLM Wiki

- Gist: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- Author: [Andrej Karpathy](https://github.com/karpathy)

The underlying architectural idea — a persistent, agent-maintained
wiki vault where knowledge compounds — is Karpathy's. This repo (and
its upstream) implements that pattern in Obsidian with Claude Code as
the agent.

## Related work

- [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) — the canonical Obsidian-specific Agent Skills set referenced by the multi-agent bootstrap files.
