Claude reads the specified whiteboard file (or, if omitted, the board file most recently used by any `aibecoding-whiteboard` command earlier in this Claude session), takes its turn editing the board, then returns control to you. Edits follow a strict protocol: Claude never touches your > **ME:** blockquotes, stays concise, uses Mermaid/ASCII for visuals, and ends unresolved sections with open questions. After editing, Claude sets 🎯 Turn: ME at the top and stops.

---

Arguments

| Argument | Required | Description |
|---|---|---|
| `<whiteboard-path>` | No | Relative path to the whiteboard file. Defaults to the board file most recently used by any `aibecoding-whiteboard` command earlier in this Claude session. There is no persisted state; if no whiteboard command has run yet this session, the path is required. |
| `--simple` | No | Skip Step 3 (Smart postprocessing). |

## Step 1 — Ensure the turn indicator exists

This command expects the board to already have the turn marker set to `> 🎯 **Turn:** Claude` — that's how the user hands the board off to Claude. It does not set that value itself.

If the file does not already contain a line indicating whose turn it is, add it as the first line of the file, using the following format:
```
> 🎯 **Turn:** ME
```
If a line indicating whose turn it is is already present, move it to the first line of the file, correctly specifying whose turn it is.

---

## Step 2 — Take your turn

Edit the board following the protocol described above: never touch `> **ME:**` blockquotes, stay concise, use Mermaid/ASCII for visuals, and end unresolved sections with open questions.

---

## Step 3 — Smart postprocessing

Skip this step entirely if the `--simple` argument is present.

Ensure a section titled `Richard Feynman's view` exists as the first *section* of the document, immediately after the turn marker — not as the first *line*. The turn marker set in Step 1 always stays on line 1; the Feynman section is the first content below it, above everything else.

Write it as if Feynman himself sat down, read the whole board start to finish, and jotted down his unfiltered reaction. Channel his actual style:
- Start from "what is this really trying to do?" — restate the core problem in plain, almost childlike language, stripped of jargon
- Poke at least one weak spot per major section — "wait, why does this need to exist at all?"
- Demand a concrete example or number wherever something is vague or hand-wavy
- Draw at least one genuine parallel to physics, biology, or everyday mechanics — not a decorative metaphor, but one that actually illuminates the tradeoff
- Call out anything that sounds impressive but doesn't actually explain anything ("this is just words pretending to be an answer")
- Close with the one thing that matters most if everything else gets forgotten

Keep it short — a handful of sharp paragraphs, not an essay. The goal isn't reverence for Feynman, it's borrowing his ruthlessness about clarity.

If this section already exists, overwrite it with a fresh pass reflecting the document's current state — don't just append.

---

## Step 4 — Report back

Tell the user the board has been updated and it's their turn.
