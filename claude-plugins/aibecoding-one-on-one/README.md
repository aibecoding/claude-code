# aibecoding-one-on-one plugin

## The Human Scenario of aibecoding-one-on-one plugin

You are a product owner who has just completed a substantial piece of work with a talented developer you expect to collaborate with again.

You already have your own perspective on what went well, what could be improved, and what lessons should be carried forward. But that is only half the picture.

Your developer also has valuable insight: a different perspective on the collaboration, deeper technical knowledge, and experience that may reveal opportunities you have not considered.

The aibecoding-one-on-one plugin helps you ask AI for that perspective. It invites the AI to reflect on your decisions, communication, and the collaboration process as a whole.

Two heads are better than one—and in this collaboration, you already have two. The plugin helps you use both to build a more complete understanding and make the next interaction with AI even better.

---

## Benefits

Use `aibecoding-one-on-one` after a substantial work session to get Claude’s perspective on the collaboration and improve how you work together.

* **See the other side:** Learn what worked well and what could be improved from Claude’s perspective.
* **Use Claude more effectively:** Claude understands its own capabilities better than you do. This is especially valuable when you are still learning how to work with it.
* **Identify missed opportunities:** Discover where different instructions, clearer context, or a better workflow could have produced stronger results.
* **Improve future sessions:** Turn the completed interaction into concrete lessons for your next collaboration.
* **For engineering managers:** the generated reports provide a lightweight record of AI collaboration quality across a team, making coaching opportunities and adoption trends visible without evaluating developers' code.

---

## What's in this plugin?
- `/a9_session_one_on_one` command: Reviews the entire conversation.
- `/a9_session_info` command:  Displays the current Claude Code session configuration.

## Usage of `/a9_session_one_on_one` command
```
/a9_session_one_on_one
```

Run this at the end of your session, after the main work is complete. Claude reviews the entire conversation and writes the analysis to a file.

### What it does NOT do

- Does not evaluate code quality or task outcomes — only interaction quality
- Does not run automatically — must be invoked explicitly at session end
- Does not send data anywhere — output is local markdown only
- Does not require MCP servers or external tools

### Output

Written to a versioned file in your project root — never overwrites a prior session:

```
FEEDBACK_FROM_AI_01.md
FEEDBACK_FROM_AI_02.md
FEEDBACK_FROM_AI_03.md   ...and so on
```

Falls back to `~/.claude/` if there is no project context.

### What's in the file

| Section | What it covers |
|---|---|
| **What worked well** | Specific moments of clear scoping, efficient corrections, good trust calibration |
| **What could be improved** | Vagueness, over-explanation, micromanagement, repeated context — each with a concrete alternative |
| **Micromanagement vs. under-specification** | Where you fell on the spectrum, with session examples |
| **Underutilized capabilities** | Parallel agents, `/plan`, batch requests, self-correction via tests — only flagged if actually applicable |
| **Session efficiency summary** | 1–5 ratings: task clarity, context calibration, capability utilization |
| **One thing to try next session** | The sin2gle highest-leverage change you could make |

### Example output excerpt

```markdown
## What could be improved

**Over-fragmented task sequencing (messages 14–18):** You sent five
sequential messages to implement five independent files. Claude could have
handled all five in one request. Instead: "Implement FEAT-12, 13, and 14
in parallel."

## One thing to try next session

When issuing independent tasks, say "do these in parallel" — Claude will
run them concurrently and the wall-clock time drops significantly.
```

---

## Usage `/a9_session_info` command
```
/a9_session_info
```

Displays the current Claude Code session configuration, including installed plugins, custom commands, MCP servers, skills, hooks, and active permission rules. Run this at the start of a session to quickly understand the capabilities and environment available to Claude.



---

## Installation

**Step 1 — Add the marketplace** (once per machine):

```
/plugin marketplace add https://github.com/aibecoding/claude-code.git
```

**Step 2 — Install:**

```
/plugin install aibecoding-one-on-one@aibecoding
```

**Scope options:**

| Flag | Scope |
|---|---|
| `--scope user` | Global — available in all projects (default) |
| `--scope project` | Shared via `.claude/settings.json`, committed to the repo |
| `--scope local` | Local to this project, gitignored |
