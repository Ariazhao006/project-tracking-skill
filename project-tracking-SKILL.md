---
name: project-tracking
description: >-
  Before starting work on a project or a new session, establish or read the
  project overview and module overview docs, confirm which module is in focus,
  and after every logic-level code change automatically update that module's
  change-tracking doc. Use for multi-module, long-running projects where work
  is often split across separate chat windows or sessions.
---

# Project Context and Change Tracking

## What this skill solves

Projects often run long and have many modules. Humans usually open a separate chat window per major module and avoid mixing topics. If the AI drops in cold and guesses context from code alone, it tends to:

- Misread project goals and stage boundaries, then propose off-track plans
- Lose track of which module is in focus and pull in unrelated suggestions
- Make many small logic changes that nobody can reconstruct later

This skill makes the AI align on context before working, and proactively maintain change-tracking docs during work — without waiting for a human reminder.

## Three core actions

1. Confirm or create the **project overview doc** (one per project).
2. Confirm the **current focus module**, and confirm or create a **module overview doc** as needed.
3. After every logic-level change, proactively update the **module change-tracking doc**.

---

## Step 1: Project overview doc

### When to trigger

At the start of a new session taking over this project, when the project overview doc has not been read yet.

### Check whether it exists

Look in the project root (or `docs/`) for files like `PROJECT_CONTEXT.md`, or a project-background section in `README.md`.

- **Found** → Read it fully. Use it as the base context for discussion and coding. Do not skip it or skim only headings.
- **Not found** → Follow the "no overview doc" flow below.

### No overview doc: ask the human first — do not invent

**Do not** write an overview doc by guessing from code alone when the human has given no description. That document will be wrong, and every later discussion will be pulled off course by it.

Correct order:

1. If the user already described in this chat what the project is and what it should do, use that description to read the code, verify it, and fill in details.
2. If the user gave no background at all, ask first. At minimum get:
   - What the project does and who it serves
   - Current stage and the most important goal right now
   - Anything explicitly out of scope or deferred
3. After getting the human description, combine it with reading the code (tech stack, directory layout, main module entry points) and write the overview doc.

### What to write, and how long

**The project overview is a short summary, not a long document.** Cover:

- Background: what problem it solves and who it serves
- What is being built now, and stage boundaries (what is in focus vs deferred)
- Main tech stack and code layout (languages/frameworks, key directories / entry files)
- If the system is large and split into modules, list the modules here with links to each module overview; leave details to those docs

### Module overview docs

If the project is large enough to clearly split into modules (e.g. find / judge / dissect, or frontend / backend / crawler), each module will likely need its own overview when you dig into it: what it does, main flow, key files, key tables / APIs. The project overview should link to these.

Module overviews do not need to be written all at once. Create them in Step 2 after the focus module is confirmed, if one is missing.

### Where to put them

- Project overview: project root, e.g. `PROJECT_CONTEXT.md`
- Module overview: under `docs/`, named by module, e.g. `docs/<module>_MODULE_OVERVIEW.md`

---

## Step 2: Confirm the focus module

After reading the project overview (or skip this if the project is tiny and has only one module), ask the user: **which module are we working on this time?**

- Do not guess. Humans usually keep one module per window; knowing the focus avoids mixing unrelated suggestions and edits.
- After the focus module is confirmed, check whether that module already has an overview doc:
  - Yes → read it
  - No → optionally offer to write one (not required for tiny changes)

---

## Step 3: Maintain the module change-tracking doc

### Where to put it

`docs/<module>_CHANGELOG.md` (one per module, alongside the module overview).

### What to record vs skip

- **Record**: any logic change — business flow changed, conditions changed, a processing step added/removed, data source changed, etc.
- **Skip**: pure syntax, formatting, renames, type annotations, and other non-logic edits
- Small logic changes usually **do not need their own commit**, but they must be recorded so you can later reconstruct why things are the way they are

### Entry format

One short heading per entry, then this template:

```markdown
### <Short heading: one-line summary of what changed>

Reason: <Plain-language background and problem — why this change>

**Changed** <old behavior> **to** <new behavior>
```

**Example**:

```markdown
### Remove local filtering in "find hotspot"

Reason: We used to filter locally for whether an ad is still running, creative
count, etc. Those filters are already sent as params when fetching data, so
the local pass was redundant and was removed.

**Changed** local secondary filtering for "still running / creative count"
**to** trusting the fetch-param results and not filtering again locally
```

### Language

- Plain and clear, as if explaining to a teammate out loud
- Do not pile on jargon, internal codes, or unexplained abbreviations
- The reader is a human coming back months later who may have forgotten the details — not a machine

### Critical rule: update proactively — do not wait to be reminded

If a change is logic-level, after editing the code the AI **must append to the change-tracking doc in the same turn**. Do not wait for the user to say "remember to update the doc."

Self-check: after coding, ask — "Without looking at the code, could someone understand what happened and why from this change-tracking entry?" If yes, the task is done.

---

## Quick checklist

- [ ] Is this a new session / new window on the project? If yes, has the project overview been read?
- [ ] No project overview, and the user gave no background? → Ask first. Do not invent.
- [ ] Has the user confirmed which module is in focus this time?
- [ ] Does that module have an overview doc? Need to read or create one?
- [ ] Did this code change affect logic (not just syntax/format)?
- [ ] If yes → has a standard-format entry been appended to that module's change-tracking doc?
