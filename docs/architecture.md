# Architecture

The dashboard is a single self-contained HTML file that runs as a **Claude Cowork live artifact**.
Inside Cowork it gets two bridges:

- `window.cowork.callMcpTool(name, args)` calls a connector tool (Google Drive, Microsoft 365) with the user's own permissions;
- `window.cowork.askClaude(prompt, data)` makes a single, tool-less model call.

There is no server and no database: the user's accounts *are* the storage.

```mermaid
flowchart LR
  subgraph Sources[Read-only sources]
    S[Google Sheet\nclass + team schedule]
    O[Outlook calendar\n-14 to +70 days]
    M[Outlook folder\n"Important"]
    D[(Drive folder\nJSON files)]
  end
  subgraph Dashboard[Live artifact in Cowork]
    G[call guard\naudit log · read-only · ask-first]
    E[Deterministic engine\nfree slots · 9 h sleep rule · planner]
    A[aiAsk\npause switch · context size logged]
    V[Validator\noverlaps · bedtime · dates]
    U[UI\nToday · Calendar · Habits · School · Sport · Sleep · Test · Privacy]
  end
  C[Claude\nsingle call, no tools]
  S & O & M & D --> G --> E --> U
  E -- "7-day context with free slots" --> A --> C
  C -- "JSON proposal" --> V --> U
  U -- "user confirms" --> G -- "new JSON file only" --> D
```

## The planning loop (multi-step, human in the loop)

1. **Context (code).** For the next 7 days the dashboard merges the Sheet, Outlook and its own study blocks, then computes free intervals between 09:00 and the latest bedtime that still gives 9 hours of sleep before the next day's first commitment (minus 45 minutes to get ready).
2. **Proposal (Claude).** The request plus that context goes to Claude with strict rules (use only free slots, 45–90 min study blocks, never past bedtime, ask one question if information is missing) and must come back as JSON.
3. **Validation (code).** `cpValidate()` drops malformed or out-of-range items, flags overlaps with real commitments or with other proposals, and flags anything past bedtime (including blocks that cross midnight). Flagged items are shown but **unselected**.
4. **Decision (human).** Proposals are drawn dashed on the calendar. Nothing is saved until the user ticks and confirms.
5. **Persistence (code).** Each confirmed item becomes one new JSON file in the Drive folder. Removing something writes an "undo" file; existing files are never edited or deleted.

If Claude is paused or unavailable, the same request falls back to the deterministic planner (`proposePlan` / `proposeFree`).

## Other agents and automations

- **Chat Q&A.** Questions about the day go to Claude with a compact summary (calendar, deadlines, to-dos, sleep, habits, sender + subject of important emails). Answers are labelled "AI".
- **Deadline collector (optional scheduled task).** A weekly Cowork task reads Canvas, Gradescope and course sites and writes `scadenze-YYYY-MM-DD.json` into the folder. The dashboard always reads the newest file. See `prompts/deadline-collector.md`.

## Modes

| Mode | How | What changes |
|---|---|---|
| Demo | Privacy & AI → Open demo, or leave `CONFIG.sheetId` unset | Invented week in an in-memory Drive; nothing real is read or written; English UI |
| Read-only | Privacy & AI → Writes → Read-only | Every write is blocked before any request is made |
| Ask first | Privacy & AI → Writes → Ask first | Each file name is shown for confirmation before saving |
| AI paused | Privacy & AI → Claude → Paused | No data is sent to Claude; planner uses local rules |
