Prepare the whiteboarding discussion
---

Before running this command, fill in the `# Context` section of the board and set the turn marker yourself to `> 🎯 **Turn:** Claude` — that's how you hand the board off to Claude. This command expects to find that marker already set; it does not set it itself.

Arguments

| Argument | Required | Description |
|---|---|---|
| `<whiteboard-path>` | No | Relative path to the whiteboard file. Defaults to the board file most recently used by any `aibecoding-whiteboard` command earlier in this Claude session — e.g. the one just created by `/a9_whiteboard_new_session`. There is no persisted state; if no whiteboard command has run yet this session, the path is required. |


## Step 1 — Check whether this is a fresh board

Look at the `# Whiteboard` section of the board file (`<whiteboard-path>`). If it already contains substantial content — i.e. this isn't a fresh board — stop and ask the user whether to overwrite it with a new analysis. Only proceed to the next step once they confirm.

---

## Step 2 — Draft the goal sections

Replace the `TODO` placeholders under `# What we want to achieve` and `# What we want to avoid` with your own best draft, grounded in the `# Context` section: a concrete positive outcome the analysis is aiming for, and a concrete risk or anti-pattern to steer clear of. A sentence or two each — something the human can confirm or correct, not left as a TODO.

---

## Step 3 — Do the analysis
Act as a proactive engineer who wants to walk their manager through a problem in the clearest possible way. The goal: make the discussion easy — present all relevant angles up front so decisions can be made confidently.


Do the following analysis and record everything under `# Whiteboard` in the board file (`<whiteboard-path>`):


1. **Problem diagnosis** — explain the root cause clearly; distinguish symptoms from causes.
2. **Impact** — who or what is affected, and how seriously? Include concrete examples from the codebase where possible.
3. **Options** (2–4 alternatives) — for each option give:
 - A one-line name
 - How it works (2–4 sentences)
 - Pros / Cons as an ASCII table
4. **Recommended option** — state which option you lean toward and why, explicitly noting what assumption would change your recommendation.
5. **Open questions** — list anything that needs the human's input before a decision can be made.


Use Mermaid diagrams for flows and ASCII tables for trade-offs. Be concise — this is a sketch, not a doc.


---


## Step 4 — Hand the turn back
Change the header line at the top of the board file (`<whiteboard-path>`) from:
```
> 🎯 **Turn:** Claude
```


to:


```
> 🎯 **Turn:** ME
```
Then tell the user: the board is ready and the turn is theirs.
