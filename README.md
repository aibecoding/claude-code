# Claude Code plugins for `AIBE coding` framework 

Three plugins that make AI-assisted development more intentional and more effective.

---

## Why this exists

Every plugin and command in the `AIBE coding` framework starts from a scenario you already recognize from working with people — then asks what it would mean to hold that same relationship with an AI collaborator ([Its psychological profile see here](https://kastyshyn.com/posts/agents-from-anatomy-to-psychology/)) , instead of treating it like a subordinate that just carries out orders.

That's the spirit of the framework: you're interacting with an intelligent entity, and you get the most out of that interaction by treating it as one — sharing context, inviting judgment, expecting a real exchange — not by issuing instructions to be executed without question.

Framing it this way means you always know when to reach for a given plugin, because it draws on experience you already have:


- **`aibecoding-story`** is how you'd work with a developer across the whole life of a story, from idea to shipped code — not letting them treat any step as a formality to rubber-stamp and hand back, but asking them to examine it from every angle and tell you what they noticed, at each stage.
- **`aibecoding-one-on-one`** is the coffee-machine conversation you'd have with a talented developer after finishing a piece of work together — what went well, what should change next time.
- **`aibecoding-whiteboard`** is the whiteboard session you'd have with a sharp colleague before committing to an approach — laying out context, taking explicit turns, and landing on a decision together instead of scrolling back through chat to reconstruct how you got there.

Each plugin below is built the same way: find the human relationship, then structure the AI interaction around it.

---

## Plugins

### [aibecoding-story](./claude-plugins/aibecoding-story)
Define, refine, estimate, and implement a SCRUM story using the AIBE Coding workflow — from a rough idea to a fully-specified feature to working code, with each step examined rather than rubber-stamped.

### [aibecoding-one-on-one](./claude-plugins/aibecoding-one-on-one)
Hold a one-on-one with Claude to review your collaboration, identify what worked, what didn't, and agree on practical ways to become a stronger human-AI team.

### [aibecoding-whiteboard](./claude-plugins/aibecoding-whiteboard)
Think through a technical decision with Claude on a shared whiteboard — capture context, weigh options across alternating turns, and record the decision you reach.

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
/plugin install aibecoding-whiteboard@aibecoding
```

**Scope options:**

| Flag | Scope |
|---|---|
| `--scope user` | Global — available in all projects (default) |
| `--scope project` | Shared via `.claude/settings.json`, committed to the repo |
| `--scope local` | Local to this project, gitignored |

After installation, Start typing `/a9_` to see all available commands from installed plugins.
