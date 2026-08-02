Create a new whiteboard session folder and related files

---

Arguments

| Argument | Required | Description |
|---|---|---|
| `<whiteboard-topic>` | No | A very short description to be used as the name for the whiteboarding session folder. Defaults to `untitled` if omitted. |

## Step 1 — Ensure the _whiteboards folder exists


Check if a `_whiteboards/` folder exists at the project root. If it does not exist, create it before proceeding.


---

## Step 2 — Create the folder and files

1. Get the current date/time (use the `date` shell command if needed) and format it as `YYYY-MM-DD_HHMM`.
2. Derive a short kebab-case topic slug from parameter `<whiteboard-topic>` (3–5 words max, e.g. `glob-vars-module-pollution`). If `<whiteboard-topic>` is omitted, use `untitled` as both the slug and the topic text used in the files below.
3. Create the folder: `_whiteboards/<date>_<time>_<slug>/`
4. Create three files inside it:


**`context_YYYY-MM-DD_HHMM.md`** — use this text as file content:
```
# Context file for "`<whiteboard-topic>`" topic
list the key source files, modules, and concepts that are directly relevant to the topic.
```

**`decisions_YYYY-MM-DD_HHMM.md`** — start empty with just a `# Decisions` heading.


**`board_YYYY-MM-DD_HHMM.md`** — use this exact structure:
```
> 🎯 **Turn:** ME


# Whiteboard: `<whiteboard-topic>`
**Date:** <YYYY-MM-DD HH:MM>


---

# Context
TODO: For human: outline here the general points you intend to discuss in the file.

---

# What we want to achieve
TODO:  the concrete positive outcome or improvement we are targeting


---

# What we want to avoid
TODO: what bad outcome, anti-pattern, or risk we are trying to prevent


---

# Whiteboard

```

---

## Step 3 — Report back

Tell the user that the board file has been created, naming it and giving its relative path, e.g.: "Created `board_YYYY-MM-DD_HHMM.md` in `_whiteboards/<date>_<time>_<slug>/`."
