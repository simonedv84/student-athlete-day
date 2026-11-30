# Data model

All state lives in **one Google Drive folder** as small, append-only JSON files.
The file *name* carries the key data (date, id, value, timestamp), so most pages can be drawn from a single folder search without downloading file contents.
The newest timestamp wins, which makes the history auditable and sync conflicts harmless.

| File name pattern | Content | Written when |
|---|---|---|
| `scadenze-YYYY-MM-DD.json` | `{generated_at, items:[{course,title,due,status,source,url}], sources}` | by the deadline-collector task |
| `completato__<id>__<ms>.json` / `riaperto__<id>__<ms>.json` | `{id, completato, quando}` | ticking / unticking a deadline, to-do or study block |
| `studio-<id>.json` / `studio-rimosso-<id>.json` | `{id,date,start,end,title}` | confirming / removing a study block |
| `attivita-<id>.json` / `attivita-rimossa-<id>.json` | `{id,date,start,end,title,cat}` | confirming / removing an activity |
| `giornata__YYYYMMDD__<ms>.json` | `{giorno, riposo, sveglia, nota}` | marking a rest day or a different wake-up time |
| `habitcfg__<ms>.json` | `{habits:[{id,name,emoji,type,target,unit,color}]}` | editing habits |
| `habit__<hid>__YYYYMMDD__<ms>__<value>.json` | `{}` | logging a habit (value `2p5` = 2.5) |
| `notte__YYYYMMDD__<ms>__<hours>__<bed HHMM>__<wake HHMM>.json` | `{}` | logging a night |
| `mood__YYYYMMDD__<ms>__<mood 1-5>__<energy 1-5>.json` | `{}` | mood check-in |
| `todo__<id>__<ms>.json` / `todorm__<id>__<ms>.json` | `{testo}` | adding / removing a to-do |
| `gym__YYYYMMDD__<ms>__<exercise>__<kg>x<reps>x<sets>.json` | `{}` | logging a lift |
| `peso__YYYYMMDD__<ms>__<kg>.json` | `{}` | logging body weight |

## Schedule sheet

`sheet-template.csv` shows the columns. Dates are `DD/MM/YYYY`, times `h:mm AM/PM`.
`Category` must be `Pallanuoto` (sport: practice, lift, games, travel) or `Accademico` (classes). Titles starting with `vs ` or containing `TRAVEL` / `RETURN` are shown as games and trips; titles containing `optional`, `open gym` or `no practice` are treated as optional when computing free time.

## What is never stored

Email bodies, grades from Canvas (only the projection file you create yourself), other people's data. The repository contains no personal data: the template ships with placeholders and a synthetic demo week.
