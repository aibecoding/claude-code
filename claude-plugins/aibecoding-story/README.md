# aibecoding-story plugin

## The Human Scenario of aibecoding-story plugin

You are a business owner or engineering manager with a wish sketched in a few sentences. You know a skilled developer could turn that sketch into a story and then into working software — but only if you engage them the way you would any respected colleague: explain what you want, say plainly that you expect proactive judgment, and name the specific places where their professional opinion matters most.

A superficial exchange skips that step. The developer, unsure what's truly wanted, fills the gaps silently and ships something that "technically" matches the ask — assumptions buried in the diff, risks nobody flagged, corners cut where they wouldn't show. You find out weeks later, once more work has been built on top.

A strong collaborator works differently. Before writing the story, they tell you what they assumed and what worries them. Before writing code, they check their riskiest assumption with you. After the work is done, they tell you what they noticed along the way — not just what you asked about.

This plugin structures human-AI collaboration on that same model: engage Claude as the second kind of colleague, not the first.

---

## Benefits

Use `aibecoding-story` whenever an idea needs to survive the trip from a one-line wish to working code — without assumptions hiding in the diff or risk surfacing only after the fact.

* **Catch risks before they're code:** Every story ends with a Notices section — assumptions, gaps, and risks named explicitly, while fixing them still costs a sentence, not a rewrite.
* **Avoid unreviewable diffs:** Confirming the story before implementation starts means you're never handed a large, suspicious change you have to reverse-engineer to trust.
* **Learn what the code doesn't say:** Post Implementation Notes report what surfaced during the work — shortcomings, risky calls, anything worth knowing — so you decide before committing, not weeks later.
* **Get a partner, not a contractor:** Claude checks its riskiest assumption with you before proceeding, sharing responsibility for the result instead of just handing off code.

---

## What's in this plugin?
- `/a9_task_create_from_draft` command: Turns a draft feature description into a full story in `TASKS.md`.
- `/a9_task_implement` command: Implements a story from `TASKS.md`.

## Usage of `/a9_task_create_from_draft` command
```
/a9_task_create_from_draft <feature name or draft excerpt>
```

Run this against a draft entry in `TASKS_DRAFT.md`. Claude reads the draft, examines the codebase for relevant context, and writes a complete feature entry to `TASKS.md`.

### What it does NOT do

- Does not implement the feature — only specifies it
- Does not silently fill gaps — every assumption, gap, and risk is called out explicitly
- Does not run automatically — must be invoked explicitly per feature
- Does not require MCP servers or external tools

### Output

Appended to `TASKS.md` as a new feature entry:

```
### FEAT-04: Text utility function to remove spaces and empty lines
**Description**:
**Function Signature**:
**Use Cases**:
**Example Usage**:
**Implementation Notes**:
**Acceptance criteria**:
**Notices**
```

### What's in the entry

| Section | What it covers |
|---|---|
| **Description, Function Signature, Use Cases, Example Usage** | The concrete spec — what the feature is and how it's called |
| **Implementation Notes** | Relevant details pulled from the existing code, where applicable |
| **Acceptance criteria** | What "done" looks like |
| **Notices** | Assumptions, gaps, risks, suggestions, and anything discarded from the draft — flagged only when appropriate |

### Example output excerpt

```markdown
**Notices**
- [overall quality of the task] Spec is implementation-ready; one open question below.
- [assumption] I used a regex-based split because Y — say so if you need Z instead.
- [gap] No handling for CRLF line endings — intentional?
- [risk] This will break on files larger than memory — worth addressing?
```

---

## Usage of `/a9_task_implement` command
```
/a9_task_implement <feature name or number, e.g. FEAT-04>
```

Run this once a feature entry exists in `TASKS.md`. Before non-trivial work, Claude states its most load-bearing assumption and biggest gap or risk, and waits for your confirmation or correction. If the feature looks too large to implement safely in one pass, it proposes a `TASK_PLAN.md` and works through it step by step instead.

### What it does NOT do

- Does not start non-trivial implementation without first confirming its key assumption with you
- Does not silently break a large feature into steps — proposes a plan and waits for confirmation
- Does not limit its notes to the feature at hand — flags anything worth knowing about the wider codebase

### Output

- The implemented feature's code.
- Optionally, `TASK_PLAN.md` for features implemented step by step.
- A **Post Implementation notes** section appended to the feature entry in `TASKS.md`.

### What's in the notes

| Section | What it covers |
|---|---|
| **Post Implementation notes** | Shortcomings found during implementation, risky assumptions made, functionality issues — for this feature or anything else noticed along the way |

---

## Installation

**Step 1 — Add the marketplace** (once per machine):

```
/plugin marketplace add https://github.com/aibecoding/claude-code.git
```

**Step 2 — Install:**

```
/plugin install aibecoding-story@aibecoding
```

**Scope options:**

| Flag | Scope |
|---|---|
| `--scope user` | Global — available in all projects (default) |
| `--scope project` | Shared via `.claude/settings.json`, committed to the repo |
| `--scope local` | Local to this project, gitignored |
