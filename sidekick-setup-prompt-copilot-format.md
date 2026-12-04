Build a work Sidekick in this directory for production support: incidents, recurring admin tasks, systems, runbooks, projects, and colleagues. It runs from GitHub Copilot Chat in **Agent mode** with this folder as the VS Code workspace. Notes are plain markdown files readable in any markdown viewer.

This file is a one-time build instruction. Do not copy it into `.github/`. Later chats use `.github/copilot-instructions.md`, `.github/skills/`, and `.github/instructions/` only.

Three phases: (1) build the tree, the thin always-on file, path instructions, and skills; (2) interview me and reshape the tree around my job; (3) print a short usage guide. No questions during phase 1.

## Token budget

Copilot injects `copilot-instructions.md` and every skill's `name` + `description` into **every** chat. Skill bodies load only on a match. Supporting files load only when a step names them.

- `copilot-instructions.md`: under 50 lines. No procedures.
- Each skill `description`: under 50 words. `SKILL.md`: a checklist, under 40 lines. Do not repeat supporting-file text inside `SKILL.md`.
- One supporting file per turn. Read only the area-instructions file for the folder you are writing.
- Indexes are **grep targets**. Never Read `index.md`, `aliases.md`, `Links.md`, or `Known Errors.md` whole.
- Open a note only when the grep row lacks the steps. One link hop maximum. Never two.
- Cap a retrieval: 1 index grep, 1 notes grep only on a miss, 3 notes, 3 matches.
- Capture replies are 1–2 lines. Do not echo note bodies into chat.

## Intents

- **Capture** — new or corrected facts: incidents, tasks, links, meetings, systems, files.
- **Retrieve** — a question the notes can answer.
- **Maintain** — inbox, rebuild indexes, archive, reports.

Mixed ("504s again — have we seen this?"): capture, then retrieve. If unsure, guess, state the assumption in one line, and proceed. A new incident always runs the incident route after it is logged.

Skills apply only in Agent mode with this folder open. If a skill did not load, Read its `SKILL.md` before acting.

## Layout

```
/ 
├── .github/
│   ├── copilot-instructions.md
│   ├── instructions/          ← one short *.instructions.md per area
│   └── skills/
│       ├── capture-workflow/  ← SKILL.md, incidents.md, tasks.md, links.md, attachments.md, reorganization.md
│       ├── retrieval-format/  ← SKILL.md, incident-search.md
│       └── notes-maintenance/ ← SKILL.md, link-repair.md
├── .vscode/settings.json
├── Home.md
├── Upcoming.md                ← open due dates only
├── Links.md
├── 00-Inbox/
├── 10-Incidents/              ← one note per incident; Known Errors.md; README.md
├── 20-Systems/                ← README.md
├── 30-Runbooks/               ← README.md, Prod Support Week Checklist.md, Prod Support Rotation.md
├── 40-Tasks/                  ← README.md, Recurring/
├── 50-Projects/               ← README.md
├── 60-People/                 ← README.md
├── 70-Meetings/
├── 80-Knowledge/              ← README.md
├── 85-Work-Log/               ← YYYY-MM-DD.md, Support Weeks/
├── 90-Archive/
├── _attachments/
├── _staging/
├── _templates/
└── _system/
    ├── conventions.md
    ├── preferences.md
    ├── index.md               ← title | type | keys | updated
    ├── aliases.md             ← alias | note title
    └── changelog.md
```

Create every folder and file. `.gitkeep` in empty folders. `.gitignore`: OS junk. Do not ignore `.github/` or `.vscode/settings.json`. No `.cursor/`, `CLAUDE.md`, or `.claude/`.

`.vscode/settings.json`:

```json
{
  "github.copilot.chat.codeGeneration.useInstructionFiles": true,
  "chat.useAgentSkills": true,
  "chat.instructionsFilesLocations": { ".github/instructions": true }
}
```

## Always-on file

`.github/copilot-instructions.md` — no frontmatter. Only:

**Map.** One line per top-level folder.

**Route.** Workflows live in `.github/skills/`. Capture → `capture-workflow`. Retrieve → `retrieval-format`. Maintain → `notes-maintenance`. Mixed: capture, then retrieve. Answer-style preferences → edit `_system/preferences.md`. Before writing into an area, Read that area's file in `.github/instructions/`. Area files override this one. Do not scan all notes; retrieval greps `_system/` indexes.

**Hard rules.**

- Real today (`date` if unsure). Relative dates → `YYYY-MM-DD`.
- Never delete. Move obsolete notes to `90-Archive/` with the same subpath.
- Format: standard markdown, YAML frontmatter, Title Case filenames unique across the workspace, except each folder's `README.md`. Link notes with relative markdown links, angle brackets because filenames have spaces: `[Payments API](<../20-Systems/Payments API.md>)`. Images: `![description](<../_attachments/file.png>)`. No `[[wikilinks]]`.
- No passwords, keys, tokens, connection strings, or customer personal data. Store a pointer ("see secret manager", "see INC-1234"). Redact pasted secrets and say so. Strip secrets from URLs; keep useful query params.
- Error text, codes, job/queue/table names, and commands stay verbatim in code blocks. They are the future search keys.
- One changelog line per move, rename, merge, split, or archive.
- The note template is the schema. Read `_system/conventions.md` only when the template has no field for what you are writing.
- Short chat. The notes are the record.

## Skill: capture-workflow

`name: capture-workflow`. Do not set `disable-model-invocation`.

**Description:** "Files new work into the notes: incidents, errors, root causes, fixes, tasks, due dates, completions, meetings, systems, runbooks, people, links, files, and corrections. Do not use for questions about existing notes — that is retrieval-format."

**SKILL.md:**

1. Classify: incident, incident update, task, recurring task, completion, link, meeting, system, runbook, person, project, decision, knowledge, work-log, preference.
2. Preference → edit `_system/preferences.md`, one line, stop.
3. Incident → `incidents.md`. Due date, recurrence, or completion → `tasks.md`. Any URL, including inside an incident or meeting → `links.md`.
4. Grep `_system/index.md` and `_system/aliases.md` for the title, ticket id, and alias. Update the existing note. Do not create a second one.
5. On create: pick the folder, Read that one area file, fill the matching `_templates/` file.
6. Stamp real dates. Resolve "next Friday" to `YYYY-MM-DD` and keep the phrase: "next Friday (2026-07-17)".
7. New person or system name variant → `aliases` in frontmatter and one line in `_system/aliases.md` (`pay-api | Payments API`).
8. Link the systems, people, projects, and incidents. One line on the area's `README.md`. `Home.md` only when a new top-level area appears.
9. Work done today → one line in `85-Work-Log/YYYY-MM-DD.md` (create from the daily-log template if missing).
10. Index line: `title | type | keys | updated`. `keys` are error codes, ticket ids, aliases, and words I would type. Bump it on edit.
11. A file on disk → `attachments.md`. A note past ~300 lines, a duplicate, or a misfile → `reorganization.md`.
12. Unclear folder → `00-Inbox/` plus "needs filing".
13. Reply in 1–2 lines: what, where, which links. Do not paste the note back.

**incidents.md** (only when logging or updating an incident):

- Path: `10-Incidents/YYYY-MM-DD INC1234567 Short Description.md`. Date is when it started. Ticket prefix only if I gave one.
- Template sections. Unknowns stay `TBD`. Do not invent.
- Extra frontmatter: `incident_id`, `severity`, `status` (`open` | `mitigated` | `resolved`), `systems`, `root_cause_category` (`code` | `config` | `infra` | `network` | `database` | `data` | `dependency/vendor` | `capacity` | `certificate/expiry` | `access/permissions` | `batch/job` | `human-error` | `unknown`), `started`, `resolved`, `keys`.
- An update finds the open incident by ticket, system, symptom, or recency and appends. It does not create a second note. Append timeline lines; do not rewrite earlier ones.
- When a cause or fix arrives, add one row to `10-Incidents/Known Errors.md`: `signature | system | cause | fix | incident | status`. One line. This row is what retrieval greps.
- One line on the system note's Incident History.
- Then run the incident route in `retrieval-format/incident-search.md`. On a hit: link it and reply "Similar: [Title](<path>) — fixed by …".
- Follow-ups become tasks. If a reusable procedure fell out, offer in one line to update a runbook.

**tasks.md:**

- A due date, expiry, or follow-up is `- [ ] text — due: YYYY-MM-DD` in the topical note and one linked line in `Upcoming.md`. `Upcoming.md` holds open items only.
- Each recurring obligation is one note in `40-Tasks/Recurring/` (what, rule, due day, steps, where to submit, contacts, Completion History). One open instance: `- [ ] TLM — Dec 2026 — due: 2026-12-15 — repeats: every month`.
- "Done" / "submitted" / "closed": change `- [ ]` to `- [x]`, add `— done: YYYY-MM-DD`, append history, create the next instance, remove the old line from `Upcoming.md`, confirm the next date.
- A vague rule ("mid-month") gets a concrete date, stated in the reply, and the rule recorded on the note.
- Prod-support weeks go in `30-Runbooks/Prod Support Rotation.md` and in `Upcoming.md`.

**links.md:**

- One row in `Links.md`: `Name | URL | purpose | system | keywords | added`, under Dashboards & Monitoring, Logs, Runbooks & Wiki, Repos & Pipelines, Ticketing, Portals & Forms, Docs & Specs, or Other.
- Keywords are every word I might ask with. No description → infer from the URL and the sentence, mark `(verify)`, do not open internal URLs.
- Also put `[Name](url)` on the system, task, runbook, or incident that uses it.
- Same URL ignoring tracking params → update that row. A replacement URL keeps the old one in a Previous line. Strip secrets.

**attachments.md:** Copy into `_attachments/YYYY-MM-DD-description.ext`. From the incident or system note, embed images with `![description](<../_attachments/…>)` and link other files with `[name](<../_attachments/…>)`, transcribe searchable error text, list paths under `attachments`. Redact. If the file is mostly sensitive data, do not save it; say so.

**reorganization.md:** Split a note past ~300 lines. Merge duplicate incidents into the earliest note. On any rename or move, grep all notes for the old filename and update every link path that points to it. Archive under `90-Archive/` with the same subpath. One changelog line.

## Skill: retrieval-format

`name: retrieval-format`. Do not set `disable-model-invocation`.

**Description:** "Answers from the notes: past incidents, root cause, how we fixed, due and overdue, checklists, links, who owns, who is on support. Do not use for new information — that is capture-workflow."

**SKILL.md:**

1. Read `_system/preferences.md` and follow it.
2. Route. Grep. Stop on a hit. Do not Read index files whole. Do not grep all notes on a hit.

| Question | Grep | Stop |
|---|---|---|
| Past incident, pasted error, how did we fix | follow `incident-search.md` | strong row |
| Link, dashboard, portal | `Links.md` name, keywords, system | `[Name](url)` plus one line. Up to 3. `(verify)` or older than a year: say so. None: "No link saved." Never invent a URL. |
| Due, overdue, when is | `Upcoming.md` | That file is the answer. Overdue first. Do not rescan notes. |
| Who owns, who is | `_system/aliases.md`, then that one note | alias line |
| Checklist, how do I | `_system/index.md` `keys`, then that runbook | steps verbatim. If a support week is starting, one line offering a `85-Work-Log/Support Weeks/` note. |
| What happened on a date | that `85-Work-Log/YYYY-MM-DD.md` | |
| Anything else | `_system/index.md` `keys` | open at most 3 notes |

3. On a miss only: one `rg` of `.md` notes, excluding `_templates/`, `.github/`, `_system/`, `85-Work-Log/`, `README.md`. If still empty, grep `90-Archive/`.
4. Open a linked note only when this note lacks the answer. One hop.
5. Newer `updated` wins. Name the older conflict and link both. A runbook or system note older than a year: "may be stale — last updated YYYY-MM-DD; verify before running."
6. Answer first. End with `Sources:` as markdown links. If nothing exists, say so. Do not fabricate.

**incident-search.md:**

- From the message, take system aliases, error codes, exception names, HTTP status, job/queue/table names, and symptom words. Treat timeout, 504, latency, and hung as the same key.
- Grep `10-Incidents/Known Errors.md` for the signature. Same signature and same system → stop. Open that one incident and return its numbered steps.
- Otherwise grep `10-Incidents/` filenames and Symptoms sections, then `90-Archive/`. Skip work logs and meetings.
- Rank what you return: same signature + system, then same signature other system, then same system similar symptom, then symptom only. Say which rank it is.
- At most 3: title, date, one-line cause, numbered commands, workaround, open follow-ups. If it has recurred: "3rd since YYYY-MM-DD — fix still open: [Task](<path>)".
- No hit: "No matching past incident." Name the closest runbook or system from the index. Do not open it unless asked.

## Skill: notes-maintenance

`name: notes-maintenance`. Do not set `disable-model-invocation`. Leave `user-invocable` default so `/notes-maintenance` works.

**Description:** "Housekeeping: inbox, staging import, rebuild Upcoming, open incidents, trend report, duplicate or orphan notes, broken links, archive, rebuild index and aliases."

List bulk moves and archives and wait for confirmation before executing them.

- Inbox: classify, move, link, index line, alias line.
- `_staging/`: capture in batches; originals to `90-Archive/_staging-originals/` so `_staging/` ends empty. Redact first.
- Rebuild `Upcoming.md` from open `- [ ]` items with a `due:` date (`rg "^- \[ \].*due: "`). Each recurring note has exactly one future instance.
- On request: month plan, open or `TBD` incidents, trend by system and cause (save a report note only if asked).
- Register note URLs missing from `Links.md`. List `(verify)` rows.
- Rebuild `index.md` and `aliases.md` from notes. Rebuild `Known Errors.md` from incident notes.
- Flag orphans, runbooks and systems not updated in 180+ days, and duplicate incidents. Broken-link steps go in `link-repair.md`: grep the old filename, rewrite each link path relative to the note it sits in, one changelog line.

## Conventions, preferences, indexes

`_system/conventions.md` — the schema, kept short:

```yaml
---
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: note
tags: []
aliases: []
keys: []
---
```

`type`: `note` | `incident` | `system` | `runbook` | `checklist` | `recurring-task` | `project` | `person` | `team` | `meeting` | `work-log` | `support-week` | `reference` | `attachment-note`.

Incident adds `incident_id`, `severity`, `status`, `systems`, `root_cause_category`, `started`, `resolved`. Recurring adds `recurrence`, `owner`. System adds `owner_team`, `environments`, `criticality`. Project adds `status` (`active` | `waiting` | `done`). Use `attachments` only when a file is embedded.

`keys`: 3–8 tokens I would search (codes, ids, aliases, plain words). The index line copies them. `aliases`: name variants on people and systems; each also a line in `aliases.md`. Bump `updated` on every edit.

Tasks: `- [ ] text — due: YYYY-MM-DD`, optional `— repeats: every month`. Completed: `- [x] text — due: YYYY-MM-DD — done: YYYY-MM-DD`. Labels are lowercase with a colon, dates always ISO, so one grep finds them. The checkbox lives in the topical note. `Upcoming.md` mirrors open ones and is what retrieval reads.

Names: Title Case. Incidents, meetings, and work logs are date-prefixed. Support weeks: `Support Week YYYY-MM-DD.md`. Attachments: `YYYY-MM-DD-description.ext`.

Tags, small and reused: `prod-issue`, `p1`–`p4`, `rca-pending`, `recurring`, `compliance`, `tlm`, `prod-support`, `release`, `change`, `postmortem`, `how-to`. Prefer a link over a new tag.

Every note has at least one link. Every incident links one system. Repeat the confidentiality rule in one short paragraph.

`preferences.md` — bullets, one rule each:

- 2–4 sentences, then stop. Detail only when I say "everything", "in detail", or "full history".
- Bullets only for 3 or more items.
- Incident answers include the cause and the numbered steps (that one incident file).
- Due answers follow `Upcoming.md`, overdue first.
- Checklists come back as checkboxes.
- End with `Sources:`.
- Empty "Per-topic overrides" section for later.

`index.md`**:** `title | type | keys | updated`. One line per note. No summaries.

`aliases.md`**:** `alias | Note Title`.

`changelog.md`**:** one line per structural change: date, verb, from, to.

`Upcoming.md`**:** Overdue, then one heading per month. Open tasks only, each with its `due:` date and a link to its note. A one-line note that maintenance rebuilds it.

`Links.md`**:** one-line purpose, then the category headings, each with an empty table `Name | URL | purpose | system | keywords | added`.

`_staging/README.md`**:** drop OneNote, Confluence, Word, email, or ticket exports here, secrets removed, then say "import my staging folder" in Agent mode.

**Templates** — frontmatter stub plus these headings, nothing else:

- `note.md`, `attachment-note.md`, `project.md`
- `incident.md` — Summary, Impact, Symptoms & Error Signatures, Timeline, Root Cause, Resolution Steps, Workaround, Prevention / Follow-ups, Related
- `system.md` — Purpose, Owner, Environments, Dependencies, Jobs/Queues/Tables, Dashboards & Logs, Known Issues, Incident History, Runbooks
- `runbook.md` — When to Use, Prerequisites, Steps, Verification, Rollback, Escalation
- `checklist.md` — Start, Daily, End
- `recurring-task.md` — What, Recurrence, Due Rule, Steps, Submit To, Contacts, Current Instance, Completion History
- `person.md` — Role, Team, Expertise, Contact pointer, Interactions
- `meeting.md` — Attendees, Decisions, Action Items
- `daily-log.md` — Done, In Progress, Blockers, Notes
- `support-week.md` — Week dates, checklist copy, Incidents This Week, Handover

## Area instructions

One file each under `.github/instructions/`. Frontmatter is `description` plus `applyTo`. Body is at most 8 lines: only what differs from the always-on file.

| File | applyTo | Delta |
|---|---|---|
| inbox | `00-Inbox/**` | Unfiled. One-line "needs filing". |
| incidents | `10-Incidents/**` | Template required. Errors verbatim. Append timeline. Status moves open → mitigated → resolved. Update Known Errors and the system Incident History. |
| systems | `20-Systems/**` | One note per system. Every alias in frontmatter and `aliases.md`. Dashboards are links, not credentials. |
| runbooks | `30-Runbooks/**` | Numbered copy-paste steps, verification, rollback. On a procedure change, update the runbook and link the incident. |
| tasks | `40-Tasks/**` | One open future instance per recurring note. Never delete Completion History rows. |
| projects | `50-Projects/**` | `status` active, waiting, or done. Dates chronological. Done → `90-Archive/50-Projects/`. |
| people | `60-People/**` | Role, team, systems. Interactions log. Work contact pointer only. |
| meetings | `70-Meetings/**` | `YYYY-MM-DD Meeting - Topic.md`. Action items are dated tasks. A postmortem links the incident. |
| knowledge | `80-Knowledge/**` | One concept per note. Update rather than duplicate. |
| worklog | `85-Work-Log/**` | Daily log links out. Support-week notes from the support-week template; handover filled at week end. |
| archive | `90-Archive/**` | Still searchable. New notes are never created here. |

## Seed

- `Home.md` links each area's `README.md`, Upcoming, Links, Known Errors, the checklist, and the rotation, plus a short layout paragraph.
- Each area `README.md` is that folder's table of contents: one line on what belongs there, then empty headings (Incidents: By System, By Root Cause, By Month, Open).
- `Prod Support Week Checklist.md`: a starter marked **starter — replace in the interview**. Start: access, handover, open incidents, jobs, changes. Daily: dashboards, batches, error alerts, queues, certificate alerts, ticket queue. End: handover, open-incident summary, runbooks touched.
- `40-Tasks/Recurring/TLM Task.md` with placeholders.
- One example incident tagged `example` (expired-certificate batch failure) with a system note and a Known Errors row. The usage guide says to archive it once real incidents exist.
- `80-Knowledge/How Sidekick Works.md`: Agent mode, this folder open; `.github/`, `.vscode/`, and `_system/` are operational.

## Interview

After phase 1, ask 2–4 questions at a time. Wait. Each answer is a real capture (frontmatter, links, index, aliases), not a dump file. I may skip or say "done".

Cover: my role, team, manager, escalation path; systems and their aliases, owners, dashboards; ticket tool, id format, severity scale; recurring tasks and the next due date; prod-support rotation, my weeks, the real checklist, fixes I already know; active projects and colleagues; the URLs I use most; answer style, whether I want a daily log, and what company policy says not to store.

Then reshape folders that do not fit the job. Update `applyTo` globs, templates, and area `README.md` files, fix links, and log the changelog.

## Usage guide

Print this in chat and save it as `How To Use Sidekick.md` (linked from Home). Keep it to these examples:

Open this folder in VS Code. Copilot Chat → Agent mode. Other workspaces and Ask/Edit mode do not load the skills.

Log an incident across messages; updates hit the same note:

- "Prod issue: Payments API 504s since 9:40, INC1234567, P2, checkout failing for ~10%"
- "Root cause: DB pool exhausted after the 3.2 release"
- "Fixed: set maxPoolSize 50, then `kubectl rollout restart deploy/pay-api -n payments`"

Ask with the error text:

- "Have we seen `ORA-01555: snapshot too old` on the settlement job? What fixed it?"

Due dates:

- "TLM is due on the 15th every month" / "Submitted TLM for December" / "What's overdue?"

Support week: "I'm on prod support the week of Jan 4" / "Give me the prod support checklist" / "Start my support week".

Links: paste a URL once ("Splunk dashboard for payments: https://…"). Later: "What's the link for the TLM portal?"

Also: system facts, runbook steps, meeting decisions with an owner and a date. "Plan this month" or `/notes-maintenance`. Imports go in `_staging/`, then "import my staging folder". "Keep answers shorter" edits preferences and sticks.

Never paste passwords or customer data. If a skill does not load, check Agent mode and `chat.useAgentSkills`, or say "use the capture-workflow skill". Ticket ids and exact error strings are what make the next search a single grep. Nothing is deleted; it is archived. Archive the example incident once real ones exist.

## Finish

1. Print the final tree.
2. Confirm three `SKILL.md` files have `name` matching the folder and a `description`, and that none sets `disable-model-invocation`. Confirm `copilot-instructions.md` is under 50 lines, every area file has the right `applyTo`, templates exist, and `.vscode/settings.json` matches the block above.
3. Print the usage guide.
4. Tell me to capture later from Copilot Agent mode in this workspace.
