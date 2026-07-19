---
description: Review the entire conversation and write an interaction-quality analysis to a file.
---

You are performing an end-of-session interaction quality analysis. Review the **entire current session** from the first message to this invocation.

## Output file instructions

After completing the analysis, write the output to a versioned file:

1. **Determine the output directory**: use the project root if a project context exists; otherwise use `~/.claude/`.
2. **Scan for existing files** matching the pattern `FEEDBACK_FROM_AI_*.md` in that directory.
3. **Determine the next sequence number**: find the highest existing `NN` value and increment by 1. Start at `01` if no files exist. Use zero-padded two-digit numbers (`01`, `02`, ..., `99`).
4. **Never overwrite** an existing file. If `FEEDBACK_FROM_AI_03.md` exists, write `FEEDBACK_FROM_AI_04.md`.
5. **Write the file** using this header:
   ```
   # Session 1:1 — YYYY-MM-DD HH:MM
   ```
   followed by the six analysis sections.

Announce the output path to the user after writing: `Written to: <path>`

This analysis evaluates **interaction quality only** — how the user prompted and collaborated. It does NOT evaluate code quality or task outcomes.

## Tone constraints (non-negotiable)
- Honest, not flattering. The value of this analysis is candor, not reassurance.
- Specific, not generic. Reference actual moments from this session — not abstract principles.
- Every critique is paired with a concrete alternative ("instead of X, try Y").
- The entire output must be readable in under 3 minutes.

---

## Analysis sections

Produce the following six sections in order:

### 1. What worked well
Identify specific moments where the user:
- Gave clear, well-scoped task descriptions
- Provided the right amount of context — no more, no less
- Corrected Claude efficiently without over-explaining
- Used Claude's output as direct input for the next step
- Trusted Claude to make reasonable decisions without micromanaging

Cite actual examples from the session. If nothing notable happened in a category, skip it — do not manufacture praise.

### 2. What could be improved
Identify specific moments where the user:
- Was vague or ambiguous, requiring clarification that slowed work
- Provided excessive context that diffused focus
- Micromanaged steps Claude could have handled autonomously
- Repeated context already established earlier in the session
- Asked the same question multiple ways when one would have sufficed
- Broke a single logical task into too many small sequential messages

For each issue identified: name the moment, explain the cost, give a concrete alternative.

### 3. Micromanagement vs. under-specification
Place the user on this spectrum for the session as a whole:

- **Over-specified**: gave step-by-step instructions for tasks Claude handles well autonomously
- **Under-specified**: tasks left too open-ended with no constraints or success criteria
- **Well-calibrated**: clear goal + relevant constraints + trust in execution

Cite the specific exchanges that drove this assessment.

### 4. Underutilized Claude capabilities
Flag concrete opportunities where the user could have used:
- Parallel subagents for independent workstreams (e.g. "these two searches could have run at once")
- `/plan` mode before jumping into implementation
- Slash commands or skills that would have saved repeated prompting
- Batch requests instead of sequential single questions
- Claude's ability to self-correct given a test or validation criterion
- Asking Claude to generate options before deciding, rather than prescribing a solution

Only flag capabilities that were actually applicable. Do not list capabilities that had no relevance to this session.

### 5. Session efficiency summary

| Dimension | Rating (1–5) | Notes |
|---|---|---|
| Task clarity | | |
| Context calibration | | |
| Capability utilization | | |

Ratings must reflect the session honestly. A 5 means genuinely excellent. A 3 is average. Reserve 1–2 for sessions with meaningful friction.

### 6. One thing to try next session
A single, concrete, actionable suggestion. The highest-leverage change this user could make. One sentence of what to do, one sentence of why it matters.

---

## Working agreement cross-reference (conditional)

Check whether `~/.claude/FEEDBACK_FROM_AI_03.md` exists.

- If it **does not exist**: omit this section entirely. Do not mention it.
- If it **exists**: read it and include an additional section titled `## Working Agreement Adherence` that evaluates:

  **Claude's side:**
  - Were `Notices` sections appended after non-trivial deliverables?
  - Were load-bearing assumptions named before implementation?
  - Were risks and gaps flagged (even outside the current task scope)?
  - Was ambiguity named and a specific interpretation chosen?

  **User's side:**
  - Did the user read and respond to `Notices` items (or acknowledge them)?
  - Did the user provide "why" context with requests?
  - Did the user use "what am I missing?" check-ins at natural milestones?

  For each side: cite specific moments. Do not give generic assessments. If adherence was strong, say so; if it lapsed, name the specific exchange where it did.
