# aibecoding-whiteboard plugin

## The Human Scenario of aibecoding-whiteboard plugin

You are about to make a nontrivial technical call — a redesign, a tricky bug, an architecture decision — and a single prompt-and-answer exchange won't cut it. You want to think it through the way you would at an actual whiteboard with a sharp colleague: lay out the context, sketch the options, argue about trade-offs, and land on a decision you both understand.

Chat history isn't built for that. It scrolls away, mixes reasoning with noise, and gives you no place to keep the parts that matter — the context, the decisions, the open questions — separate from the back-and-forth that produced them.

The aibecoding-whiteboard plugin gives the conversation a durable, shared artifact instead: a session folder with a context file, a decisions log, and a board where you and Claude take explicit, alternating turns. Claude never edits your own notes, always says clearly when it's done, and can open with a structured first pass so you're not starting from a blank page.

---

## Benefits

Use `aibecoding-whiteboard` whenever a decision is worth thinking through together instead of just asking for an answer.

* **A persistent shared artifact:** the session lives in `_whiteboards/` as real files, not chat scroll — pick the discussion back up days later with full context intact.
* **A structured first pass:** `/a9_whiteboard_initial_info_gathering` hands you a problem diagnosis, impact assessment, weighed options, and a recommendation before you've spent your own time framing the problem.
* **A turn protocol you can trust:** you hand the board off by setting the marker to `> 🎯 **Turn:** Claude` yourself; Claude never touches your `> **ME:**` blockquotes, stays concise, and always marks the turn back to `ME` when it's done — so edits stay scoped and control handoffs are unambiguous.
* **Context and decisions kept separate from the live discussion:** the rationale that needs to survive doesn't get buried in the turn-by-turn back-and-forth.
* **A built-in sanity check:** by default, each of Claude's turns opens with a short, ruthlessly plain-language critique of the board's current state — skip it with `--simple` when you just want the edit.

> **Note on version control:** the plugin does not add `_whiteboards/` to `.gitignore` or take any stance on excluding it — by default, the folder and everything in it are ordinary tracked files, free to commit like any other part of the repo. If you'd rather keep sessions local, add `_whiteboards/` to your own `.gitignore`.

---

## Quick start

```
/a9_whiteboard_new_session
```
Open the `board_*.md` file it created, jot your question under `> **ME:**`, set the turn marker to `> 🎯 **Turn:** Claude`, then:
```
/a9_whiteboard_your_turn
```
That's the whole loop — repeat those last two steps (write your part, hand off, read Claude's reply) until you've got a decision. See [Example session](#example-session) below for a full walkthrough.

---

## What's in this plugin?
- `/a9_whiteboard_new_session` command: Creates a new whiteboard session folder with context, decisions, and board files.
- `/a9_whiteboard_initial_info_gathering` command: Claude's first structured pass over the topic — diagnosis, impact, options, recommendation, open questions.
- `/a9_whiteboard_your_turn` command: Claude takes one turn editing the board, then hands control back to you.

> **Note on `<whiteboard-path>`:** when omitted, it defaults to the board file most recently used by any `aibecoding-whiteboard` command earlier in the current Claude session — for example, the one just created by `/a9_whiteboard_new_session`. This isn't tracked in a file; it's only what Claude remembers from this conversation. If no whiteboard command has run yet this session (e.g. a fresh conversation resuming an old session), pass the path explicitly. The same applies if you want to switch from one whiteboard session to another mid-conversation — pass the relative path to the board file you want to switch to; there's no `/a9_whiteboard_list`-type command to browse or pick from past sessions, so you'll need to know (or look up) the path under `_whiteboards/` yourself.

### Typical workflow

1. `/a9_whiteboard_new_session <topic>` — set up the session folder.
2. Fill in the `# Context` section of the new board file. Optionally, set the turn marker to `> 🎯 **Turn:** Claude` and run `/a9_whiteboard_initial_info_gathering` for Claude's opening analysis.
3. Add your own thoughts under a `> **ME:**` blockquote, set the turn marker to `> 🎯 **Turn:** Claude`, then run `/a9_whiteboard_your_turn` to let Claude respond.
4. Repeat step 3, alternating turns, until you've reached a decision — record it in the session's `decisions_*.md` file.

---

## Usage of `/a9_whiteboard_new_session` command
```
/a9_whiteboard_new_session <whiteboard-topic>
```

| Argument | Required | Description |
|---|---|---|
| `<whiteboard-topic>` | No | A very short description used as the name for the whiteboarding session folder. Defaults to `untitled` if omitted. |

Creates `_whiteboards/<date>_<time>_<slug>/` (creating `_whiteboards/` first if needed) containing:
- `context_YYYY-MM-DD_HHMM.md` — a starting point for the key source files, modules, and concepts relevant to the topic.
- `decisions_YYYY-MM-DD_HHMM.md` — an empty log to record decisions as they're made.
- `board_YYYY-MM-DD_HHMM.md` — the live discussion, pre-seeded with `Context`, `What we want to achieve`, `What we want to avoid`, and `Whiteboard` sections, and opened with the turn marker set to you (`> 🎯 **Turn:** ME`).

Claude then reports back the board file's name and relative path.

> **Note on `context_*.md` and `decisions_*.md`:** these two files are yours to maintain. Claude reads them for context while working on the board, but no command in this plugin ever writes to them — keeping the source-file list current and logging decisions as they're made is manual, by design. Only `board_*.md` is edited by Claude.

> **Note on filenames:** each file's name repeats the folder's `YYYY-MM-DD_HHMM` timestamp even though the parent folder is already uniquely named. This is intentional — it keeps files distinguishable when several are open at once across sessions/folders in your IDE, so you're not staring at multiple identically-named `board.md` tabs.

---

## Usage of `/a9_whiteboard_initial_info_gathering` command
```
/a9_whiteboard_initial_info_gathering <whiteboard-path>
```

| Argument | Required | Description |
|---|---|---|
| `<whiteboard-path>` | No | Relative path to the whiteboard file. Defaults to the board file most recently used by any `aibecoding-whiteboard` command earlier in this Claude session (see note below). |

Before running this, fill in the `# Context` section of the board and set the turn marker yourself to `> 🎯 **Turn:** Claude` — this command expects to find that marker already set and does not set it itself.

Run this for Claude's opening pass on a board. Claude:

1. **Checks it's actually fresh** — if `# Whiteboard` already has substantial content, Claude stops and asks whether to overwrite it before continuing.
2. **Drafts the goal sections** — replaces the `TODO` placeholders under `# What we want to achieve` and `# What we want to avoid` with a concrete draft grounded in `# Context`, for you to confirm or correct.
3. **Does the analysis**, recorded under `# Whiteboard`:
   - **Problem diagnosis** — the root cause, with symptoms distinguished from causes.
   - **Impact** — who or what is affected, with concrete examples from the codebase.
   - **Options** — 2–4 alternatives, each with a name, how it works, and a pros/cons table.
   - **Recommended option** — Claude's pick and why, plus the assumption that would change it.
   - **Open questions** — anything that needs your input before a decision can be made.
4. **Hands the turn back** to you by setting `> 🎯 **Turn:** ME` at the top of the board.

---

## Usage of `/a9_whiteboard_your_turn` command
```
/a9_whiteboard_your_turn <whiteboard-path> [--simple]
```

| Argument | Required | Description |
|---|---|---|
| `<whiteboard-path>` | No | Relative path to the whiteboard file. Defaults to the board file most recently used by any `aibecoding-whiteboard` command earlier in this Claude session (see note below). |
| `--simple` | No | Skip Step 3 (Smart postprocessing). |

Run this once you've added your own notes to the board (as a `> **ME:**` blockquote) and set the turn marker to `> 🎯 **Turn:** Claude` to hand it over — this command expects to find that marker already set and does not set it itself. Claude:

1. Reads the board (or the most recently used one) and confirms the turn indicator is in place.
2. Takes its turn: edits the board without touching your blockquotes, stays concise, uses Mermaid/ASCII for visuals, and ends unresolved sections with open questions — then sets the turn marker back to `> 🎯 **Turn:** ME`.
3. **Smart postprocessing** (skipped with `--simple`): writes or refreshes a `Richard Feynman's view` section at the top of the document — a short, plain-language reaction that pokes at weak spots, demands concrete examples where things are vague, and closes with the one thing that matters most.
4. Tells you the board has been updated and it's your turn.

---

## Example session

**1. Start the session:**
```
/a9_whiteboard_new_session cache invalidation bug
```
This creates `_whiteboards/2026-08-02_1410_cache-invalidation-bug/` with `context_2026-08-02_1410.md`, `decisions_2026-08-02_1410.md`, and `board_2026-08-02_1410.md`.

**2. Fill in the context file** (`context_2026-08-02_1410.md`) yourself:
```
# Context file for "cache invalidation bug" topic
- src/cache/redis_client.py — where TTLs are set
- src/api/orders.py — the endpoint serving stale data
- Redis is shared across two services; invalidation has to be coordinated
```

**3. Write your question on the board**, under `# Context`, then hand off to Claude:
```
> **ME:** Orders show stale totals for ~30s after a refund. Suspect the cache
> key doesn't include the refund state.
```
Set the turn marker to `> 🎯 **Turn:** Claude` and run:
```
/a9_whiteboard_your_turn
```

**4. Claude takes its turn:** it adds a diagnosis, a couple of options with trade-offs, maybe a Mermaid sketch, and ends with an open question — then sets `> 🎯 **Turn:** ME` and hands control back.

**5. You reply, land on an approach, and record the outcome yourself** in `decisions_2026-08-02_1410.md`:
```
# Decisions
- 2026-08-02: Add refund state to the cache key instead of shortening the
  TTL — avoids a broader cache-invalidation sweep.
```

Repeat steps 3–4 for as many turns as the discussion needs.

---

## Installation

**Step 1 — Add the marketplace** (once per machine):

```
/plugin marketplace add https://github.com/aibecoding/claude-code.git
```

**Step 2 — Install:**

```
/plugin install aibecoding-whiteboard@aibecoding
```

**Scope options:**

| Flag | Scope |
|---|---|
| `--scope user` | Global — available in all projects (default) |
| `--scope project` | Shared via `.claude/settings.json`, committed to the repo |
| `--scope local` | Local to this project, gitignored |
