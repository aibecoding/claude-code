# Claude Code plugins for `AIBE coding` framework 

Two plugins that make AI-assisted development more intentional and more effective.

---

## Why this exists

Every plugin and command in the `AIBE coding` framework starts from a scenario you already recognize from working with people — then asks what it would mean to hold that same relationship with an AI collaborator, instead of treating it like a subordinate that just carries out orders.

That's the spirit of the framework: you're interacting with an intelligent entity, and you get the most out of that interaction by treating it as one — sharing context, inviting judgment, expecting a real exchange — not by issuing instructions to be executed without question.

Framing it this way means you always know when to reach for a given plugin, because it draws on experience you already have:

- **`aibecoding-one-on-one`** is the coffee-machine conversation you'd have with a talented developer after finishing a piece of work together — what went well, what should change next time.
- **`aibecoding-story`** is how you'd work with a developer across the whole life of a story, from idea to shipped code — not letting them treat any step as a formality to rubber-stamp and hand back, but asking them to examine it from every angle and tell you what they noticed, at each stage.

Each plugin below is built the same way: find the human relationship, then structure the AI interaction around it.

---

## Plugins

### [aibecoding-story](./claude-plugins/aibecoding-story)
Define, refine, estimate, and implement a SCRUM story using the AIBE Coding workflow.
- `/a9_task_create_from_draft` — turn a draft idea into a fully-specified story in `TASKS.md`, with assumptions, gaps, and risks stated explicitly.
- `/a9_task_implement` — implement a story from `TASKS.md`, confirming its riskiest assumption with you first and reporting what it found along the way.

### [aibecoding-one-on-one](./claude-plugins/aibecoding-one-on-one)
Hold a one-on-one with Claude to review your collaboration, identify what worked, what didn't, and agree on practical ways to become a stronger human-AI team.
- `/a9_session_one_on_one` — reviews the entire conversation and writes the analysis to a file.
- `/a9_session_info` — displays the current Claude Code session configuration.

---

## Installation

**Step 1 — Add the marketplace** (once per machine):
```
/plugin marketplace add https://github.com/aibecoding/claude-code.git
```

**Step 2 — Install the plugins you want:**
```
/plugin install aibecoding-story@aibecoding
/plugin install aibecoding-one-on-one@aibecoding
```

**Scope options:**

| Flag | Scope |
|---|---|
| `--scope user` | Global — available in all projects (default) |
| `--scope project` | Shared via `.claude/settings.json`, committed to the repo |
| `--scope local` | Local to this project, gitignored |

After installation, Start typing `/a9_` to see all available commands from installed plugins.
