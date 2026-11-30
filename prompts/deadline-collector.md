# Scheduled task: deadline collector (optional)

Create this as a weekly Cowork scheduled task (for example Sunday 19:00). It needs access to Canvas / Gradescope / course sites (browser or connectors) and the Google Drive connector.

```text
Collect my upcoming deadlines and exams for the next 6 weeks from:
- Canvas (assignments, quizzes, exams) for my current courses,
- Gradescope (open assignments),
- the course websites listed in my dashboard (schedule / syllabus pages).

Rules:
- Read only. Do not submit, edit or download course materials beyond what is needed for dates.
- For each item record: course code (e.g. "CS 109"), title, due date-time in ISO 8601 with
  my time zone, status ("aperto" = open, "esame" = exam, "verifica" = date uncertain,
  "consegnato" = already submitted), source ("Canvas", "Gradescope", "Course site") and URL.
- If two sources disagree, keep the earlier date and set status "verifica".

Then create ONE new file in my dashboard Drive folder (never edit existing files):
  title: scadenze-YYYY-MM-DD.json   (today's date)
  content: {"generated_at": "<ISO now>",
            "items": [...],
            "sources": {"canvas":"ok|errore","gradescope":"ok|errore", "<site>":"ok|errore"}}

Finish with a 3-line summary: number of items, anything due in the next 48 hours,
and any source that failed.
```
