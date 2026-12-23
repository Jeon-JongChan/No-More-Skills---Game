# No More Skills — Game (`nmsg`)

**English** | [한국어](README.ko.md)

Stop stuffing 50+ game-development skills into every AI conversation.

**`nmsg`** is a **3-skill, engine-agnostic meta-skill suite** for AI coding agents (Antigravity, Claude Code, Cursor, Codex, and any agent supporting standard `SKILL.md`). It routes each task to the external game-development skills that fit the current stage. Fitting skills are always loaded and followed. Built-in checklists handle stage management and completion checks, and act as the procedure only where no external skill fits. The default is one agent. Parallel execution is reserved for explicit requests or substantial independent work.

Works with **Godot, Unity, Unreal, Web (Phaser/Three/Pixi), Roblox, Bevy, GameMaker, Love2D**, and custom engines.

---

## Why 3 Skills?

```mermaid
flowchart LR
    U["You"] -->|"Optional Step 0"| SK["nmsg-skills"]
    U -->|"State check & Stages 1-8"| SP["nmsg-step"]
    U -->|"Slice iteration"| LP["nmsg-loop"]

    SK -->|"Isolate & index"| K[".tools/skills/<stage>/INDEX.md"]
    SP & LP --> S[".tools/nmsg-state.md"]
    SP & LP --> D[".tools/design/ + slices/"]
    SP & LP -->|"Load every fitting skill"| K
```

| Skill | Purpose | Example Invocation |
|---|---|---|
| `nmsg-skills` | **Step 0 (optional).** Searches or locally indexes engine skills into `.tools/skills/` with local pattern checks. Web collection and full reclassification require approval. | `nmsg-skills` / `nmsg-skills local` |
| `nmsg-step` | **State check + Help + Stages 1–8.** Call with no args (`state`) to inspect/bootstrap project state (shows the 1–8 overview on first run), `help` to list all stages anytime, or `1`–`8` / stage name (`setup`..`ship`) to run a stage. | `nmsg-step` / `nmsg-step help` / `nmsg-step qa` |
| `nmsg-loop` | **Vertical-slice loop.** Picks the next unblocked slice (`4 build` -> optional `5 asset` -> mini-QA), supports `nmsg-loop parallel` for independent slices, and stops at clean checkpoints. | `nmsg-loop` |

---

## The 8 Game-Dev Stages (`nmsg-step`)

| # | Alias | What It Covers | Parallelism |
|---|---|---|---|
| `1` | `setup` | Engine project init, version pin, linter, editor/MCP/CLI tool detection | Sequential |
| `2` | `plan` | Concept brainstorming, core loop, modular design docs in `.tools/design/` | Sequential |
| `3` | `slice` | Break design into 5–10 playable vertical slice files in `.tools/design/slices/` | Sequential |
| `4` | `build` | One-time core architecture (`04_architecture.md`) + slice implementation | Core: Seq / Slices: Parallel-safe |
| `5` | `asset` | 2D/3D art, UI/HUD, audio, and game feel ("juice") within platform budgets | Parallel-safe |
| `6` | `polish` | Gameplay feel, map/level flow, balance, UX, and (if applicable) economy/security | Parallel-safe |
| `7` | `qa` | Automated tests, playtest QA, root-cause bug fixing, measured optimization | Parallel-safe |
| `8` | `ship` | Compliance/licenses, platform release builds, storefront, smoke test, rollback | Parallel-safe |

> **Profile-conditional**: `.tools/nmsg-state.md` records `engine`, `dimension`, `network`, `platform`, and `monetization`. Single-player free/paid 2D games automatically skip multiplayer netcode, IAP billing, and 3D rigging checks.

---

## Quick Install (1 Minute)

Copy all three folders under [`skills/`](skills/), including their contents, side by side into your agent's global (or workspace) skills directory:

- **Antigravity**: `~/.gemini/config/skills/` (or workspace `.agents/skills/`)
- **Claude Code**: `~/.claude/skills/` (or project `.claude/skills/`)
- **Cursor**: `~/.cursor/skills/` (or project `.cursor/skills/`)
- **Codex / Generic Agents**: `~/.agents/skills/` or install via compatible `skills` CLI (e.g., `npx skills add <repo-url>`)

Installing globally once lets every game project keep its own isolated `.tools/skills/` and `.tools/design/` without cross-engine clutter.

---

## Project Layout Created Inside Your Game Repo

```text
your-game-repo/
└── .tools/
    ├── nmsg-state.md              # Engine profile, detected MCP/CLI tools, stage progress
    ├── design/                    # Independent modular design workspace (ICM-style)
    │   ├── CONTEXT.md             # File catalog (pointers only)
    │   ├── 01_overview.md         # Core loop & MVP scope
    │   ├── 02_mechanics.md        # Created only when needed
    │   ├── 03_world_assets.md     # Created only when needed
    │   ├── 04_architecture.md     # Created once in Stage 4
    │   └── slices/
    │       ├── _index.md          # Slice queue & status summary
    │       └── 01_core_loop.md    # 1 slice = 1 file (status, depends_on, needs_assets, Check)
    └── skills/                    # Optional isolated engine skills (zero base prompt bloat)
        ├── INDEX.md               # Overview + source URLs/licenses + security status
        ├── 01-setup/ .. 08-ship/  # Per-stage INDEX.md + sub-skills
        └── shared/                # Cross-stage skills
```

- **Don't want Step 0?** Skip `nmsg-skills` completely. Drop skills manually into `.tools/skills/`, or rely on your agent's existing installed skills. If no external skill fits, `nmsg-step` falls back to its built-in engine-agnostic checklists.
- **Skill routing**. Each domain of a task gets its best-fitting skill, and unrelated skills stay unloaded. A failed load is reported and that domain waits for your decision instead of silently using built-ins. Every reply ends with a `Skills used: ...` line naming the active `nmsg` skill and any applied external skills, and stage/loop reports also list built-in work with reasons and any load failures.
- **Loading**. Link to a section such as `../02_mechanics.md#movement` under `## References`. For equally relevant skills, prefer the smaller `Chars` value. Older indexes still work. A normal loop applies fitting external skills to build, assets and checks, and batches status edits at exit. Without a requested ID it picks the slice in `Checkpoint` `Next`, then `in_progress`, then `pending`. Requesting a slice out of order records `Next` at the start so an interrupted run resumes there. It reads only the linked sections of `04_architecture.md`, or the page once if none are linked. It can run standalone when the sibling step folder is unavailable.
- **Incremental scans**. Run `node "<absolute nmsg-skills directory>/scripts/scan_skills.mjs" "<absolute project .tools/skills directory>" --unclassified` or use `python` with `scan_skills.py`. Local mode skips skills listed in each stage's `INDEX.md` and scans unlisted ones dropped into stage folders. Listed skills without files show as `MISSING`. Use a full scan to catch content changes in listed skills without an approval record. All modes exclude `_quarantine/`.
- **Local checks**. Use either bundled scanner under `skills/nmsg-skills/scripts/`. `Chars` counts the original skill text. Descriptions are capped at 280 characters. `OK` means no matches in supported files. `WARN` lists matches and takes priority over `INCOMPLETE`, which indicates skipped files such as executables, archives, links or files over 512 KiB. The table lists up to three of each and `--json` lists all. `WARN` is quarantined by default. Either status is activated only after the user reviews the files and reasons and explicitly approves. The path, folder hash and reason go in `.tools/skills/INDEX.md`. If the folder changes later, the next scan shows `approval=stale` and it needs review again. Without Python or Node, metadata alone leaves the review incomplete.

---

## License

[MIT](LICENSE)
