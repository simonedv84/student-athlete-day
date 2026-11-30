# Setup prompt

Copy everything inside the box below and paste it into a new **Claude Cowork** task (Claude desktop app).
Before you start, connect **Google Drive** in Claude (Settings → Connectors). **Microsoft 365** (Outlook) is optional but recommended.

```text
I want to set up the "Student-Athlete Day" dashboard as a live Cowork artifact.
Source repository: https://github.com/simonedv84/student-athlete-day

Follow these steps and ask me before anything that writes to my accounts:

1. Read README.md, docs/architecture.md and docs/data-model.md from the repository so you
   understand how the dashboard works. Fetch dashboard/template.html from:
   https://raw.githubusercontent.com/simonedv84/student-athlete-day/main/dashboard/template.html

2. Interview me briefly (one question at a time) for: my first name, one line about me
   (sport, school), team name, time zone, the language I want (English or Italian),
   my courses (code, name, meeting times, course links), and how I want to keep my
   schedule (Google Sheet is the default).

3. Check my connectors. Find the exact tool names in this workspace for:
   Google Drive download_file_content, search_files and create_file; Outlook
   calendar search and email search (if Microsoft 365 is connected). Call each one once
   so you see its real output shape. If I use Google Calendar instead of Outlook,
   adapt loadOutlook() to that connector's output and tell me what you changed.

4. With my OK, create in Google Drive:
   - a folder "Day dashboard data" (the dashboard only ever creates new JSON files here);
   - a Google Sheet "Schedule" with the header and example rows of sheet-template.csv,
     then help me replace the examples with my real classes and practices.

5. Fill in the CONFIG block at the top of template.html (name, about, team, timezone,
   lang, sheetId, folderId, mailFolder, tools). Replace the example courses in CMETA
   and COURSES with mine. Do not change anything else unless I ask.

6. Create the artifact with create_artifact (id "student-athlete-day"), listing only the
   five connector tools in mcp_tools. Then open it, go to the Test page and confirm the
   unit tests pass. Show me the Privacy & AI page and explain each control.

7. Optional: offer to create a weekly scheduled task from prompts/deadline-collector.md
   that collects my deadlines from Canvas / Gradescope / course sites into the folder.

Rules: never send emails, never delete or edit existing files, never put my data in the
repository. If a step fails, stop and tell me what happened.
```

## What you get

- A dashboard that opens in the Cowork sidebar and refreshes from your accounts every time.
- Until `CONFIG.sheetId` is filled in, it runs in **demo mode** with an invented week, so you can try it safely first.
- Everything it saves is a new, small JSON file in one Drive folder (see `docs/data-model.md`). Delete the folder and the dashboard forgets you.
