# Ethics reflection

A personal "chief of staff" for a student-athlete sounds harmless: it is one person organising their own week.
In practice it touches other people's data, health, academic integrity and the culture of a team.
This page lists the questions we asked, the design decisions they led to, and the gaps that remain.

## Is this an appropriate use of AI?

The hard part of a student-athlete's week is arithmetic: 20+ hours of training, classes, travel, deadlines on three platforms, and a 9-hour sleep target. That arithmetic is done by **plain code** (free slots, bedtime, overlaps), because it must be exact and explainable.
Claude is used only where language helps: turning "tomorrow I need 2 hours of CS 109 and laundry" into concrete blocks, and answering questions about the day.
So the AI proposes, the code checks, the person decides.

## Stakeholders

| Who | Possible benefit | Possible harm | Design response |
|---|---|---|---|
| The athlete (user) | Less mental load, protected sleep, fewer missed deadlines | Over-optimised days, dependence, wrong advice, privacy loss | Proposals are never auto-saved; AI pause switch; sleep rule is a hard check, not a suggestion |
| Coaches and teammates | A rested, organised teammate | Their names, messages and schedules flow through an AI without consent | Only sender + subject of a hand-picked email folder are read, never bodies; event titles stay in the user's accounts |
| Instructors / TAs | Fewer late submissions | Course material reused without permission; honor-code risk | The dashboard schedules work, it never does coursework; course links only, no course files in the repo |
| Anthropic, Google, Microsoft | — | Data passes through their services | Single tool-less calls; context size is logged per request on the Privacy page |
| Future users (repo) | A safe template | Copying someone's data or setup blindly | Template has no personal data and runs in demo mode until configured |

## Design decisions driven by ethics

1. **Human in the loop for every write.** Claude's proposals are dashed until confirmed. Overlaps and past-bedtime items are flagged *and unselected* (decision made after the evaluation, see `evaluation.md`).
2. **Append-only storage.** The dashboard only creates new files in one folder; "remove" writes an undo file. Nothing can silently destroy data, and the history is auditable.
3. **Data minimisation.** Claude sees 7 days, not the whole semester; email subjects, not bodies; habit names, not values; never grades, weight or journal text.
4. **Visible controls.** A Privacy & AI page lists what is read, written and sent, shows a live log of every connector call and AI request, and offers AI pause, read-only and ask-first modes.
5. **Labelled AI output.** Every Claude answer carries an "AI" tag and a reminder to double-check.
6. **Demo mode with invented data** for presentations and screenshots, so no real person appears on a poster.
7. **Removed what we could not justify.** Unreachable features (a private journal, a goal coach and a major planner that sent personal notes to Claude) were deleted from the code instead of being left dormant.

## Responsibility when something goes wrong

- **The user** stays responsible for their schedule: nothing enters the calendar without a click, and the 9-hour rule is a personal goal, not medical advice.
- **The builders (us)** are responsible for the checks the code promises (overlap, bedtime, read-only) — those are covered by 34 unit tests.
- **The model provider** is responsible for the model's behaviour within its terms; our evaluation shows the model can break rules (it scheduled 23:00–02:00 when asked), which is exactly why the validator, not the model, has the final word.
- What remains unassigned: harms from data that was never on the calendar (an injury, a family emergency). The dashboard cannot know, and says so.

## If everyone on the team used it

- **Positive:** sleep and recovery become visible and protected; fewer all-nighters before games.
- **Risk — the quantified athlete.** If coaches asked to see dashboards, a personal tool would become surveillance. The design keeps all data in the athlete's own accounts and has no sharing feature on purpose.
- **Risk — homogenised days.** An optimiser that always fills "free" time could erase unstructured time with teammates. The planner prompt explicitly asks for "a balanced plan … without filling every minute", and the user can always say no.
- **Risk — shifting norms.** If "Claude planned it" becomes an excuse, responsibility blurs. Labels and confirmations keep the decision visibly human.
- **Work affected:** academic advisors and team operations staff already do some of this planning. The tool complements them (it only sees one person's calendar) but could reduce how often athletes ask for help; the README encourages using it alongside, not instead of, those people.

## Known gaps

- The validator does not yet enforce the 45–90 minute block length (Claude sometimes proposes 105 minutes).
- Prompts are in Italian with an English override; the model occasionally answers in the wrong language (fixed with a reminder at the end of the prompt, monitored by the evaluation).
- The audit log lives only for the session; a persistent log would need its own privacy review.
