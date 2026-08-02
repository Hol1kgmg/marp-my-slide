# Project Overview
A repository for creating slides with [Marp](https://marp.app/) (Markdown Presentation Ecosystem).
It manages a custom theme (`src/theme.css`) and a slide template (`slides/template/`).

# Setup and Basic Usage
Setup instructions and basic usage are documented in [README.md](./README.md).

# Directory Structure
- `slides/template/` — Slide template. Copy this to create a new slide deck
  - `slides.md` — The slide deck itself
  - `hearing.md` — Hearing sheet: usage context (speaking time, venue/occasion, audience) and purpose (message to convey)
  - `outline.md` — Text-based outline of the slide contents, derived from `hearing.md`
- `slides/*` — Untracked by Git except `template/` (per `.gitignore`); this is where individual slide decks live
- `src/theme.css` — Definition of the custom theme `marp-template`
- `src/slide_background_00AAEB.png` — Slide background image

# Slide Creation Workflow
**`slides/template/` must never be edited directly.** It only serves as the copy source; always
work inside a copy under `slides/`. Follow this order:
1. **Copy** — Before asking anything, copy the entire `slides/template` directory into `slides/`. If a final deck name isn't known yet, use a provisional name (e.g. a date-based one) and rename the directory once the topic is confirmed in step 2
2. **Hearing** — Ask the user about the context the slides will be used in (e.g. speaking time, venue/occasion, audience) and the purpose of the deck (what message it should convey). Record the answers in the copy's `hearing.md`
3. **Outline** — Based on `hearing.md`, draft a text-based outline of the slide contents (structure, section breakdown, key points per slide) in the copy's `outline.md` and present it to the user
4. **Agreement** — Wait for the user to agree on the outline in `outline.md`. Revise it if requested
5. **Creation** — Once agreed, fill in the TODO placeholders in the copy's `slides.md` based on the agreed `outline.md`

# Work Rules
1. Propose implementation plan
2. Wait for approval
3. Start implementation

# Tool Usage Policy
**Always use dedicated tools for file operations:**
- File reading → `Read` tool
- File search → `Glob` tool
- Content search → `Grep` tool
- File editing → `Edit` tool
- File writing → `Write` tool

**Denied Bash commands:**
The following commands are blocked via Bash by `permissions.deny` in `.claude/settings.json`. Use the dedicated tools above instead.
- `ls`, `find` → `Glob` tool
- `cat`, `head`, `tail` → `Read` tool
- `grep` → `Grep` tool
- `sed`, `awk` → `Edit` tool
- `curl` → `WebFetch` tool

# Language Settings
- Responses: `.claude/settings.json` - `language`
- Thinking: English (for token reduction)
