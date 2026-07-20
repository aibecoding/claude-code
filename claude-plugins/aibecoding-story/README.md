# aibecoding-story plugin

## The Human Scenario of aibecoding-story plugin

You are a product owner with a rough idea for a new agile story. The idea appears feasible and does not constitute a research task. The idea is formulated as one or two sentences—sufficient to understand what you want, but insufficient to start coding.

A brilliant engineer — [described here](https://kastyshyn.com/posts/agents-from-anatomy-to-psychology/) —will work on the story.

You are interested in ensuring the solution is implemented properly for the long term, without causing future problems or side effects,and that no corners are cut.

Based on the AI's psychological profile, the aibecoding-story plugin structures your interaction with the AI to achieve the best possible results in the most optimal way.

In terms of steps, it’s standard: first you get the description of the story, and then you implement it. As for the details of the steps, the plugin’s functionality—which takes into account the performer's psychological profile and management best practices—helps achieve results.

---

## Benefits

Use `aibecoding-story` to turn a rough idea into a well-specified story, then into working code, without losing the reasoning in between.

* **Surfaces hidden assumptions early:** Every generated story states its most load-bearing assumption and biggest risk before you commit to it — not after implementation reveals it was wrong.
* **Achieves high-quality results at every stage of design and implementation:** You won't have to deal with future problems and inconsistencies by examining the generated code. Everything will be explained to you clearly, in plain language, and on time.

---

## What's in this plugin?
- `/a9_task_create_from_draft` command: Turns a draft feature description in the `TASKS_DRAFT.md` into a full story in `TASKS.md`.
- `/a9_task_implement` command: Implements a story from `TASKS.md`.

## Usage of `/a9_task_create_from_draft` command
create `TASKS_DRAFT.md` in the root folder of the project with content
```
## FEAT_DRAFT-01 <your feature name>
### Description
<your feature brief description>

### acceptance criteria
<your feature acceptance criteria>
```

Create empty `TASKS.md` in the root folder of the project.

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
