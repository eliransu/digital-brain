# Template Notice

This directory is an empty, share-ready starter copy of **digital-brain** — a Claude + Obsidian knowledge companion based on Andrej Karpathy's [LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). MIT licensed.

It contains:

- The full skill / hook / command engine (skills, hooks, agents, commands, scripts).
- A clean Obsidian vault config (`.obsidian/`) with graph colors, CSS snippets, and excluded plugin folders pre-set.
- An **empty** `wiki/` skeleton with placeholder index, hot cache, log, user profile, and voice page.
- A neutral `wiki/daily/_config.json` with `TODO`-style placeholders for your email, Slack handle, and Linear team key.

It does **not** contain any private wiki content — no people, no daily notes, no internal sources or synthesis. All example names in the skill docs have been replaced with generic personas (Alice, Bob, Carol …) and the default Linear team key has been replaced with `TEAM`.

## Quick start

1. **Move or clone this folder where you want your vault to live.** Common choices: `~/brain/`, `~/notes/`, `~/second-brain/`. The folder name doesn't matter — only the contents.

2. **Run the setup script once before opening Obsidian.** It writes graph/appearance configs and pulls down the Excalidraw plugin binary.

   ```bash
   bash bin/setup-vault.sh
   ```

3. **Open the folder in Obsidian** (`Manage Vaults → Open folder as vault`).

4. **Open Claude Code in the same folder.** Then in any session:

   ```
   /wiki
   ```

   That bootstraps your vault — it walks you through filling in `wiki/meta/User.md`, edits `VOICE.md` to your style, and sets the Linear team key in `wiki/daily/_config.json`.

5. **Read the main `README.md`** for the full feature tour and all skills.

## What you must edit before using

| File                                                | What to change                                                             |
| --------------------------------------------------- | -------------------------------------------------------------------------- |
| `wiki/meta/User.md`                                 | Your name, role, company, and operating frame (replace every `TODO`)       |
| `VOICE.md` and `wiki/meta/Voice.md`                 | Your real do/don't drafting rules — `/write` enforces them literally       |
| `wiki/daily/_config.json`                           | Your work email, Slack handle, Linear team key + UUID, your Linear user ID |
| `.claude-plugin/plugin.json` and `marketplace.json` | (only if you intend to republish) update name + author                     |

## What was stripped

For full transparency, the following categories of content were removed from the source vault before this template was published:

- All real `wiki/entities/people/*` person pages.
- All `wiki/daily/<date>/` folders (real meeting / Slack / Linear / Gmail traffic).
- All `wiki/synthesis/`, `wiki/sources/`, and `wiki/concepts/` pages that referenced internal projects.
- `wiki/hot.md`, `wiki/index.md`, and `wiki/log.md` were replaced with empty skeletons.
- `wiki/meta/User.md` was replaced with a `TODO`-only template.
- `VOICE.md` and `wiki/meta/Voice.md` were rewritten as generic drafting templates.
- `.obsidian/workspace.json` was deleted (Obsidian regenerates it on first open).
- Real names, emails, Slack channel IDs, Linear team keys, and ticket IDs in skill documentation were replaced with placeholders (`you@example.com`, `Your Organization`, `Alice Smith`, `Bob Lee`, `TEAM-942`, etc.).

## License

MIT. See `LICENSE`. The MIT copyright notice in that file must be retained in any redistribution.
