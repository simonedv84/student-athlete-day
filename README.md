# Student-Athlete Day 🤽📚😴

**An agentic day planner for student-athletes, built as a Claude Cowork live artifact.**
CS 193T — Thinking with AI · Final project · Autumn 2026 · by **Simone De Vecchis** and **Vincent Krilanovich**

A Division I water polo player has 20+ hours of training a week, five courses, deadlines on Canvas, Gradescope and course websites, away games, and a 9-hour sleep target. The information lives in five places and the planning happens in your head at 11 pm.
This dashboard puts it in one place, computes when you are actually free, and lets Claude turn "tomorrow I need 2 hours of CS 109 and laundry" into a plan — which code checks and **you** confirm.

![Home page in demo mode](images/home.jpg)

## What it does

| Page | What you see |
|---|---|
| **Today** | agenda (Sheet + Outlook + study blocks), deadline countdowns with ticks, next 7 days, to-dos, important email, mood check-in |
| **Calendar** | day / week / month; drag to create; **Plan with Claude** chat that proposes dashed blocks you confirm |
| **Habits** | daily habits, streaks, 14-day chart |
| **School** | course pages, exam countdown, study hours per subject, grade projection |
| **Sport** | coach's plan, weekly actions, gym log with estimated 1RM, body weight |
| **Sleep** | nightly log vs. 9 h, training load vs. sleep, mood and energy |
| **Test** | 34 unit tests + live evaluation of the AI planner |
| **Privacy & AI** | what is read, written and sent to Claude; AI pause, read-only and ask-first modes; live session log |

![Calendar with the Claude planner](images/calendar.jpg)

## How it works

```mermaid
flowchart LR
  A[Google Sheet · Outlook · Drive] -->|read| B[Deterministic engine\nfree slots · 9 h sleep rule]
  B -->|7-day context| C[Claude\nproposes JSON]
  C --> D[Validator\noverlaps · bedtime · dates]
  D --> E[You confirm]
  E -->|new JSON file only| F[(Drive folder)]
```

- **Tools used:** Claude Cowork live artifact, MCP connectors (Google Drive, Microsoft 365), `askClaude` for single tool-less model calls, an optional Cowork scheduled task that collects deadlines, and a vibe-coded single-file HTML/JS app.
- **AI proposes, code checks, you decide.** Free time and bedtime are computed by code, not guessed by the model. Every Claude proposal passes a validator; anything risky is shown but left unselected.
- **Append-only storage.** The dashboard only creates new JSON files in one Drive folder — it never edits or deletes. See [`docs/data-model.md`](docs/data-model.md).

Details: [`docs/architecture.md`](docs/architecture.md) · planner prompt: [`prompts/planner-prompt.md`](prompts/planner-prompt.md)

## Results

![Live evaluation](images/eval.jpg)

- **34 / 34 unit tests** pass in under 100 ms (time zones and DST, parsing, routing, sleep rule, free slots, planner, AI safety net, privacy guards).
- **5 / 5 live AI scenarios** pass after one round of fixes. Round 1 found two real problems: replies in the wrong language, and Claude scheduling 23:00–02:00 despite the sleep rule. The fix was to change the code, not to trust the prompt more.
- Claude refused the prompt-injection scenario, and by design it *could not* delete team practices anyway.

Full write-up: [`docs/evaluation.md`](docs/evaluation.md)

## Ethics, in short

Claude sees 7 days of commitments, not your semester; email subjects, never bodies; never grades, weight or journal text. Every write needs your click, every AI answer is labelled, and the Privacy page shows a live log of every request.
The biggest risk at scale is social, not technical: a personal planner could turn into team surveillance or fill every free minute. Read the full reflection in [`docs/ethics.md`](docs/ethics.md).

![Privacy & AI page](images/privacy.jpg)

## Make your own (≈ 15 minutes)

1. Install the Claude desktop app and open **Cowork**. Connect **Google Drive** (and optionally **Microsoft 365**) under Settings → Connectors.
2. Copy the prompt in [`SETUP_PROMPT.md`](SETUP_PROMPT.md) into a new Cowork task.
3. Claude reads this repository, asks you a few questions, creates a Drive folder and a schedule Sheet (with your OK), fills in the `CONFIG` block of [`dashboard/template.html`](dashboard/template.html) and creates your live artifact.
4. Open the **Test** page to check everything works, then the **Privacy & AI** page to choose your settings.

Want to look first? Open `dashboard/template.html` as an artifact without changing anything: until it is configured it runs in **demo mode** with an invented week.

## Repository

```
README.md               this page
SETUP_PROMPT.md         paste into Claude Cowork to build your own
dashboard/template.html the dashboard (single file, no personal data, demo mode by default)
sheet-template.csv      schedule sheet columns + example rows
prompts/                planner prompt, optional deadline-collector scheduled task
docs/                   architecture, data model, evaluation, ethics
images/                 screenshots (demo data only)
```

## Limits

Built for one person's schedule and tested on one synthetic week; five AI scenarios are a smoke test, not a benchmark. The sleep rule is a personal goal, not medical advice. The UI was written in Italian first; English comes from a translation layer, so a few rare strings may still appear in Italian.

## License

MIT — see [LICENSE](LICENSE).
