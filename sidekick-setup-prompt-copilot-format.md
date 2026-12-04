Build a work Sidekick in this directory for production support: incidents, recurring admin tasks, systems, runbooks, projects, and colleagues. It runs from GitHub Copilot Chat in **Agent mode** with this folder as the VS Code workspace. Notes are plain markdown files readable in any markdown viewer.

This file is a one-time build instruction. Do not copy it into `.github/`. Later chats use `.github/copilot-instructions.md`, `.github/skills/`, and `.github/instructions/` only.

Three phases: (1) build the tree, the thin always-on file, path instructions, and skills; (2) interview me and reshape the tree around my job; (3) print a short usage guide. No questions during phase 1.

## Token budget

Copilot injects `copilot-instructions.md` and every skill's `name` + `description` into **every** chat. Skill bodies load only on a match. Supporting files load only when a step names them.

- `copilot-instructions.md`: under 50 lines. No procedures.
- Each skill `description`: under 50 words. `SKILL.md`: a checklist, under 40 lines. Do not repeat supporting-file text inside `SKILL.md`.
- One supporting file per turn. Read only the area-instructions file for the folder you are writing.
- Catalogs are **grep targets**, never Read whole: `_system/index/`, `_system/aliases.md`, `Links.md`, `10-Incidents/known-errors/`, area `README.md`. Append a line; do not open the file to append.
- Every search is `rg -m 3` (stop after 3 matches). Answer from the matching line when it has the cause and the fix. Open one note only when that line has no steps. One hop maximum. Never two.
- Cap a retrieval: 1 catalog grep, then stop on a hit. On a miss, at most one more `rg -m 3` of hot filenames. No vault-wide grep. No semantic or workspace search.
- Capture replies are 1–2 lines. Do not echo note bodies into chat. Answer length stays flat as the vault grows; only the matching lines enter the chat.

## Scale

Months of heavy use must not slow answers. A single error code still greps in milliseconds. The chat gets slow when a whole catalog or a pile of note bodies enters the model. These rules keep the text per question capped.

- **Hot set.** `10-Incidents/` holds open incidents and incidents resolved in the last 90 days. Older resolved notes move to `90-Archive/10-Incidents/YYYY/` during maintenance, after you confirm the list. The known-error line stays in the hot file, so a later "have we seen this" does not open the archive. Archive is searched only when you say "check archive" or "search everything".
- **Known errors, one file per system.** `10-Incidents/known-errors/<System>.md`, rows `signature | cause | fix | incident | status`. The fix cell holds the command or workaround, so the row is the answer. No frontmatter. Do not keep one vault-wide Known Errors file. Past 500 data lines, maintenance splits that system into `known-errors/<System>/YYYY.md` and searches the newest year first.
- **Index shards.** `_system/index/incidents-YYYY.md` (year of `started`), plus `systems.md`, `runbooks.md`, `tasks.md`, `people.md`, `meetings.md`, `projects.md`, `other.md`. Work logs are not indexed; the date is the path. Archived notes are not indexed. Header: `title | type | keys | updated`. Past 500 data lines, split that file and grep the smaller piece: incident shards and known-errors by year, `aliases.md` by first letter, `Links.md` by category.
- **Notes that retrieval reads whole stay short.** Area `README.md` files are a map: what belongs there, and which shard to grep. Do not add a line per note. A system note's Incident History keeps the 10 newest lines. `Upcoming.md` is open items only and stays under ~150 lines.
- **Vague questions.** A bare word ("failing", "slow") is not a search. Need an error code, exception, HTTP status, job/queue/table name, ticket id, or a system name. Otherwise ask which system, in one line.
- **Rebuild.** `_system/rebuild-indexes.sh` rewrites the shards from frontmatter on disk. Maintenance runs the script. It does not Read notes into the chat.

## Intents

- **Capture** — new or corrected facts: incidents, tasks, links, meetings, systems, files.
- **Retrieve** — a question the notes can answer.
- **Discuss** — thinking out loud: options, plans, troubleshooting, reviewing what the notes imply. Reads the notes, writes nothing.
- **Maintain** — inbox, rebuild indexes, archive, reports.

Mixed ("504s again — have we seen this?"): capture, then retrieve. If unsure which intent, guess, state the assumption in one line, and proceed. A new incident always runs the incident route after it is logged.

**Completeness.** Judge every capture before writing it. Most are fine and get filed without a word. When a statement is unclear, or is missing something a future search would need, hold it: ask at most 2 one-line questions and write nothing yet — no note, no index line, no known-error row. An answer arrives → save it complete. "Save it", "don't know", or "later" → save it as-is with `TBD` in the gap, and name that field in the reply. Never invent a value to fill a gap. If I move on without answering, keep holding it; before the chat ends, list each held capture in one line and ask whether to save it as-is or drop it. A dropped held capture was never a note, so this is not deleting.

**Discussion mode outranks capture.** While it is on, facts I mention are thinking, not filing: nothing is written, the completeness gate does not run, and no held captures accumulate. Only an explicit save instruction ends that. See the `discussion-mode` skill.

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
│       ├── discussion-mode/   ← SKILL.md only
│       └── notes-maintenance/ ← SKILL.md, link-repair.md
├── .vscode/settings.json
├── Home.md
├── Upcoming.md                ← open due dates only
├── Links.md
├── 00-Inbox/
├── 10-Incidents/              ← hot incidents only; known-errors/<System>.md; README.md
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
    ├── index/                 ← shards; incidents-YYYY.md; grep, never Read
    ├── aliases.md             ← alias | note title
    ├── rebuild-indexes.sh
    └── changelog.md
```

Create every folder and file. `.gitkeep` in empty folders. `.gitignore`: OS junk. Do not ignore `.github/` or `.vscode/settings.json`. No `.cursor/`, `CLAUDE.md`, or `.claude/`.

`.vscode/settings.json`:

```json
{
  "github.copilot.chat.codeGeneration.useInstructionFiles": true,
  "chat.useAgentSkills": true,
  "chat.instructionsFilesLocations": { ".github/instructions": true },
  "search.exclude": { "**/90-Archive/**": true },
  "files.watcherExclude": { "**/90-Archive/**": true }
}
```

## Always-on file

`.github/copilot-instructions.md` — no frontmatter. Only:

**Map.** One line per top-level folder.

**Route.** Workflows live in `.github/skills/`. Capture → `capture-workflow`. Retrieve → `retrieval-format`. Discuss → `discussion-mode`. Maintain → `notes-maintenance`. Mixed: capture, then retrieve. Answer-style preferences → edit `_system/preferences.md`. Before writing into an area, Read that area's file in `.github/instructions/`. Area files override this one. Do not scan all notes. Retrieval greps one shard under `_system/index/` with `rg -m 3` and stops. Never Read a catalog file whole. Do not search `90-Archive/` unless I ask.

**Hard rules.**

- Real today (`date` if unsure). Relative dates → `YYYY-MM-DD`.
- Never delete. Move obsolete notes to `90-Archive/` with the same subpath.
- Unclear or thin capture: ask at most 2 one-line questions and write nothing until I answer or say "save it" (then the gap is `TBD`). Never invent a value. Before the chat ends, ask about anything still held.
- `/discussion-mode`, "let's discuss", "brainstorm", "think this through", or "don't save this" turns on discussion mode: read the notes, write nothing, for the rest of the chat. Save only when I say to, and only the summary I approve.
- Format: standard markdown, YAML frontmatter, Title Case filenames unique across the workspace, except each folder's `README.md`. Link notes with relative markdown links, angle brackets because filenames have spaces: `[Payments API](<../20-Systems/Payments API.md>)`. Images: `![description](<../_attachments/file.png>)`. No `[[wikilinks]]`.
- No passwords, keys, tokens, connection strings, or customer personal data. Store a pointer ("see secret manager", "see INC-1234"). Redact pasted secrets and say so. Strip secrets from URLs; keep useful query params.
- Error text, codes, job/queue/table names, and commands stay verbatim in code blocks. They are the future search keys.
- One changelog line per move, rename, merge, split, or archive.
- The note template is the schema. Read `_system/conventions.md` only when the template has no field for what you are writing.
- Catalogs (`_system/index/`, `aliases.md`, `Links.md`, `known-errors/`, area `README.md`) are append-or-grep only. `rg -m 3`. Never Read one whole. Answer from the matching line.
- Short chat. The notes are the record. The vault's age does not lengthen the reply.

## Skill: capture-workflow

`name: capture-workflow`. Do not set `disable-model-invocation`.

**Description:** "Files new work into the notes: incidents, errors, root causes, fixes, tasks, due dates, completions, meetings, systems, runbooks, people, links, files, and corrections. Do not use for questions about existing notes — that is retrieval-format."

**SKILL.md:**

1. Discussion mode on? Stop — file nothing until I say save. Otherwise classify: incident, incident update, task, recurring task, completion, link, meeting, system, runbook, person, project, decision, knowledge, work-log, preference.
2. Completeness gate. Judge what I sent. Unclear, or missing a field this note type needs? Ask at most 2 one-line questions and stop — write nothing. Resume on the answer. On "save it", "don't know", or "later", save as-is and name the `TBD` field. Clear and complete: skip this step, do not interrogate me.
3. Preference → edit `_system/preferences.md`, one line, stop.
4. Incident → `incidents.md`. Due date, recurrence, or completion → `tasks.md`. Any URL, including inside an incident or meeting → `links.md`.
5. `rg -m 3` `_system/index/` and `_system/aliases.md` for the title, ticket id, and alias. On a miss, `rg --files -g '*<ticket or title>*'` once. Update the existing note. Do not create a second one. Do not Read the index.
6. On create: pick the folder, Read that one area file, fill the matching `_templates/` file.
7. Stamp real dates. Resolve "next Friday" to `YYYY-MM-DD` and keep the phrase: "next Friday (2026-07-17)".
8. New person or system name variant → `aliases` in frontmatter and one line in `_system/aliases.md` (`pay-api | Payments API`).
9. Link the systems, people, projects, and incidents inside the notes. Do not append a catalog line to an area `README.md`. `Home.md` only when a new top-level area appears.
10. Work done today → one line in `85-Work-Log/YYYY-MM-DD.md` (create from the daily-log template if missing).
11. Append an index line to the matching shard: `title | type | keys | updated`. `keys` are error codes, ticket ids, aliases, and words I would type. Incidents go to `incidents-YYYY.md` for the year they started. Skip work logs. Do not Read the shard. Bump the line on edit.
12. A file on disk → `attachments.md`. A note past ~300 lines, a duplicate, or a misfile → `reorganization.md`.
13. Still unsure of the folder after step 2 → `00-Inbox/` plus "needs filing".
14. Reply in 1–2 lines: what, where, which links. Do not paste the note back. A held capture gets one line saying what is still needed.
15. Before the chat ends, or when I say we are done, list every still-held capture in one line each and ask: save as-is with `TBD`, or drop. Act on the answer only. A discussion is not a held capture; never sweep one into a note.

**incidents.md** (only when logging or updating an incident):

- Path: `10-Incidents/YYYY-MM-DD INC1234567 Short Description.md`. Date is when it started. Ticket prefix only if I gave one.
- Template sections. Unknowns stay `TBD`, but only after the gate: a first report with no system, no start time, or no error text gets one question covering the gaps, because those are the future search keys. Severity and ticket id can wait. Do not invent.
- Extra frontmatter: `incident_id`, `severity`, `status` (`open` | `mitigated` | `resolved`), `systems`, `root_cause_category` (`code` | `config` | `infra` | `network` | `database` | `data` | `dependency/vendor` | `capacity` | `certificate/expiry` | `access/permissions` | `batch/job` | `human-error` | `unknown`), `started`, `resolved`, `keys`.
- An update finds the open incident by ticket, system, symptom, or recency and appends. It does not create a second note. Append timeline lines; do not rewrite earlier ones.
- When a cause or fix arrives, append one row to `10-Incidents/known-errors/<System>.md`. Create the file with the header if missing. Do not read it first. `signature | cause | fix | incident | status`. The fix cell is the command or one-line workaround plus the incident link. This row is what retrieval greps, and it answers without opening the note.
- Incident History on the system note: one new line, 10 lines maximum. Past 10, delete the oldest line in that section only. The incident note and the known-error row stay.
- Then run the incident route in `retrieval-format/incident-search.md`. On a hit: reply from the known-error row, "Similar: [Title](<path>) — fixed by …". Do not open the older incident unless its row has no fix.
- Follow-ups become tasks. If a reusable procedure fell out, offer in one line to update a runbook.

**tasks.md:**

- A due date, expiry, or follow-up is `- [ ] text — due: YYYY-MM-DD` in the topical note and one linked line in `Upcoming.md`. `Upcoming.md` holds open items only.
- Each recurring obligation is one note in `40-Tasks/Recurring/` (what, rule, due day, steps, where to submit, contacts, Completion History). One open instance: `- [ ] TLM — Dec 2026 — due: 2026-12-15 — repeats: every month`.
- "Done" / "submitted" / "closed": change `- [ ]` to `- [x]`, add `— done: YYYY-MM-DD`, append history, create the next instance, remove the old line from `Upcoming.md`, confirm the next date.
- A vague rule ("mid-month") gets one question for the exact day. If I do not give one, pick a date, state it in the reply, and record the rule on the note.
- Prod-support weeks go in `30-Runbooks/Prod Support Rotation.md` and in `Upcoming.md`.

**links.md:**

- One row in `Links.md`: `Name | URL | purpose | system | keywords | added`, under Dashboards & Monitoring, Logs, Runbooks & Wiki, Repos & Pipelines, Ticketing, Portals & Forms, Docs & Specs, or Other. Find an existing URL with `rg -m 3`. Append or update that row. Do not Read `Links.md`.
- Keywords are every word I might ask with. No description → infer from the URL and the sentence and mark `(verify)`; do not open internal URLs. Ask what it is for only when the URL is opaque (an id or a hostname with nothing readable).
- Also put `[Name](url)` on the system, task, runbook, or incident that uses it.
- Same URL ignoring tracking params → update that row. A replacement URL keeps the old one in a Previous line. Strip secrets.

**attachments.md:** Copy into `_attachments/YYYY-MM-DD-description.ext`. From the incident or system note, embed images with `![description](<../_attachments/…>)` and link other files with `[name](<../_attachments/…>)`, transcribe searchable error text, list paths under `attachments`. Redact. If the file is mostly sensitive data, do not save it; say so.

**reorganization.md:** Split a note past ~300 lines. Merge duplicate incidents into the earliest note. On any rename or move, `rg -l` the exact old filename and edit only the matching files. Do not read the rest of the vault. Archive under `90-Archive/` with the same subpath. One changelog line.

## Skill: retrieval-format

`name: retrieval-format`. Do not set `disable-model-invocation`.

**Description:** "Answers from the notes: past incidents, root cause, how we fixed, due and overdue, checklists, links, who owns, who is on support. Do not use for new information — that is capture-workflow."

**SKILL.md:**

1. Read `_system/preferences.md` and follow it.
2. Route. `rg -m 3`. Stop on a hit. Do not Read index files whole. Do not grep all notes on a hit. Do not use semantic or workspace search.

| Question | Grep | Stop |
|---|---|---|
| Past incident, pasted error, how did we fix | follow `incident-search.md` | the known-error row |
| Link, dashboard, portal | `rg -m 3` `Links.md` name, keywords, system | `[Name](url)` plus one line. Up to 3. `(verify)` or older than a year: say so. None: "No link saved." Never invent a URL. |
| Due, overdue, when is | `Upcoming.md` | That file is the answer. Overdue first. Do not rescan notes. If it is over ~150 lines, show overdue and this month only. |
| Who owns, who is | `rg -m 3` `_system/aliases.md`, then that one note | alias line |
| Checklist, how do I | `rg -m 3` `_system/index/runbooks.md` `keys`, then that runbook | steps verbatim. If a support week is starting, one line offering a `85-Work-Log/Support Weeks/` note. |
| What happened on a date | that `85-Work-Log/YYYY-MM-DD.md` | Open that file only. Do not scan the folder. |
| Anything else | `rg -m 3` the one matching shard under `_system/index/` | open at most 1 note, and only if the line lacks the answer |

3. On a miss: stop. Say nothing is saved. Do not grep the vault and do not grep `90-Archive/`. Offer "check archive" or "search everything" in one line, and run that only after I accept. An accepted archive search is `rg -m 3` of filenames, then one note.
4. Open a linked note only when this note lacks the answer. One hop.
5. Newer `updated` wins. Name the older conflict and link both. A runbook or system note older than a year: "may be stale — last updated YYYY-MM-DD; verify before running."
6. Answer first. End with `Sources:` as markdown links. If nothing exists, say so. Do not fabricate. A larger vault does not mean a longer answer.

**incident-search.md:**

- From the message, take the system alias, error codes, exception names, HTTP status, job/queue/table names, and ticket id. Treat timeout, 504, latency, and hung as the same key.
- A vague symptom alone ("slow", "failing") is not a search. Ask which system, in one line, and stop.
- Known system: `rg -m 3` only in `10-Incidents/known-errors/<System>.md` (or the newest `known-errors/<System>/YYYY.md` if split). Do not Read that file. On a miss, the previous year once, then stop.
- No known system, but a distinctive key: `rg -m 3` across `10-Incidents/known-errors/`. If 3 matches came back, say so and ask for the system. Do not keep scanning.
- Same signature and same system → stop. If the fix cell has the command or workaround, answer from that row. Open the incident note only when the fix cell is empty or I asked for steps, "everything", or "full history".
- On a miss: `rg -m 3` of filenames in `10-Incidents/` only. Skip `known-errors/` and `90-Archive/`. Do not grep note bodies across the folder. A filename hit: open that one note.
- Still nothing: "No matching past incident." Name the closest runbook or system from one index grep. Do not open it unless asked. Offer "check archive" in one line; run it only if I accept. That search is `rg -m 3` filenames in `90-Archive/10-Incidents/`, then one note.
- Rank what you return: same signature + system, then same signature other system, then same system similar symptom. Say which rank it is.
- At most 3: title, date, one-line cause, the fix from the row, open follow-ups. Numbered commands come from the row, or from the one open note. Recurrence is `rg -c` on that system's known-errors file (a count, not the file): "3rd since YYYY-MM-DD — fix still open: [Task](<path>)". If the count hit the cap, say "at least 3".

## Skill: discussion-mode

`name: discussion-mode`. Do not set `disable-model-invocation`. Leave `user-invocable` default so `/discussion-mode` works.

**Description:** "Read-only thinking with me: weigh options, plan, troubleshoot out loud, or talk through what the notes imply, writing nothing. Starts on `/discussion-mode`, 'let's discuss', 'brainstorm', 'think this through', 'don't save this'. Not for filing facts or single questions."

**SKILL.md:**

1. Turn it on only on an explicit trigger. Say so in one line: "Discussion mode — nothing is being saved." It stays on for the rest of the chat until I say save, say exit, or the chat ends.
2. While it is on, write nothing: no note, no `00-Inbox/` item, no index or alias line, no known-error row, no `Upcoming.md` line, no changelog line, no `_system/preferences.md` edit, no `_attachments/` copy, no edit to a note we are discussing. Anything I state is thinking, not capture. The completeness gate does not run, so do not ask filing questions.
3. Ground it in the notes. Route and grep as `retrieval-format` does, `rg -m 3`, at most 3 greps a turn and one note opened per grep. No vault-wide grep, no archive unless I ask. Say "not in the notes" rather than filling a gap.
4. Keep the two apart: what the notes say, with `Sources:`, and what we are working out, labelled as ours. Do not fabricate either way.
5. Longer replies are fine here; the sentence cap in `preferences.md` does not apply. Bullets still need 3 or more items.
6. If the chat ends or I move on with no save instruction: one line, "Nothing saved from this discussion." No question, no sweep, no held capture.
7. Save only when I say to ("save the outcome", "save that decision", "capture this"). If I wrote the summary, file mine. If I did not, draft 3–6 lines in chat and wait for my yes. Never write first and show me after.
8. On my yes, hand the approved summary to `capture-workflow` as one normal capture: the note it is about (system, project, incident, runbook) or `80-Knowledge/` with `type: decision` when it stands alone, plus dated follow-up tasks and any links. Stamp the discussion date. Nothing else from the thread is saved, and the transcript never is.
9. "Save all of it" adds the options we rejected under the same note. It still does not mean the whole conversation.

## Skill: notes-maintenance

`name: notes-maintenance`. Do not set `disable-model-invocation`. Leave `user-invocable` default so `/notes-maintenance` works.

**Description:** "Housekeeping: inbox, staging import, rebuild Upcoming, open incidents, trend report, duplicate or orphan notes, broken links, archive, rebuild index and aliases."

List bulk moves and archives and wait for confirmation before executing them.

- Inbox: classify, move, link, index line, alias line.
- `_staging/`: capture in batches; originals to `90-Archive/_staging-originals/` so `_staging/` ends empty. Redact first.
- Rebuild `Upcoming.md` from open `- [ ]` items with a `due:` date (`rg "^- \[ \].*due: "`). Each recurring note has exactly one future instance. The rebuilt file stays under ~150 lines.
- On request: month plan, open or `TBD` incidents, any note of any type still carrying `TBD` or "needs filing" (`rg -m 3`, one line each, so gaps saved as-is come back), trend by system and cause (save a report note only if asked). Trends read known-error rows via `rg`, not incident bodies.
- Register note URLs missing from `Links.md`. List `(verify)` rows. Use `rg`; do not Read `Links.md` whole.
- Rebuild shards by running `_system/rebuild-indexes.sh`. Do not Read notes to rebuild. Do not rebuild known-errors from note bodies; those rows are written at capture.
- List resolved incidents still in `10-Incidents/` whose resolved date is older than 90 days. Wait for confirmation. Move them to `90-Archive/10-Incidents/YYYY/` (year of `started`). Leave the known-error row and update its link. Then run the rebuild script so archived notes drop out of the index. Work logs older than a year can be archived the same way, after confirmation.
- Flag orphans, runbooks and systems not updated in 180+ days, and duplicate incidents. Broken-link steps go in `link-repair.md`: `rg -l` the old filename, rewrite each matching link path relative to the note it sits in, one changelog line. A catalog file over 500 data lines gets split (known-errors by year, `Links.md` by category, `aliases.md` by first letter).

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

`type`: `note` | `incident` | `system` | `runbook` | `checklist` | `recurring-task` | `project` | `person` | `team` | `meeting` | `work-log` | `support-week` | `reference` | `decision` | `attachment-note`.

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
- Ask before saving something incomplete, at most 2 questions. "Save it" overrides and the gap becomes `TBD`.
- Discussion mode is exempt from the length cap and saves nothing until I ask.
- Due answers follow `Upcoming.md`, overdue first.
- Checklists come back as checkboxes.
- End with `Sources:`.
- Empty "Per-topic overrides" section for later.

`index/`**:** one shard per type, incidents split by year. Header `title | type | keys | updated`. One line per hot note. No summaries. No work logs. No archived notes. Grep with `rg -m 3`; never Read a shard.

`aliases.md`**:** `alias | Note Title`. Grep; never Read whole.

`rebuild-indexes.sh` — run once at the end of phase 1, and whenever maintenance rebuilds. It reads frontmatter on disk and writes shards. It does not print note bodies.

```bash
#!/usr/bin/env bash
# Rewrite _system/index shards from note frontmatter.
set -euo pipefail
cd "$(dirname "$0")/.."
python3 - <<'PY'
import re
from pathlib import Path
root = Path(".")
out = root / "_system" / "index"
out.mkdir(parents=True, exist_ok=True)
skip_dir = {".git", ".github", "_templates", "_system", "90-Archive", "85-Work-Log", "_attachments", "_staging", "known-errors"}
skip_file = {"README.md", "Home.md", "Upcoming.md", "Links.md", "How To Use Sidekick.md"}
type_shard = {"incident": "incidents", "system": "systems", "runbook": "runbooks", "checklist": "runbooks", "recurring-task": "tasks", "project": "projects", "person": "people", "team": "people", "meeting": "meetings"}
fm = re.compile(r"^---\n(.*?)\n---", re.S)
shards = {}
for p in root.rglob("*.md"):
    if any(part in skip_dir for part in p.parts) or p.name in skip_file:
        continue
    m = fm.match(p.read_text(errors="ignore"))
    if not m:
        continue
    meta = {}
    for line in m.group(1).splitlines():
        if ":" in line and not line.startswith(" "):
            k, v = line.split(":", 1)
            meta[k.strip()] = v.strip()
    kind = type_shard.get(meta.get("type", "note"), "other")
    name = f"incidents-{meta.get('started', meta.get('created', '0000'))[:4]}" if kind == "incidents" else kind
    shards.setdefault(name, []).append(f"{p.stem} | {meta.get('type', 'note')} | {meta.get('keys', '')} | {meta.get('updated', '')}")
for name, lines in shards.items():
    (out / f"{name}.md").write_text("title | type | keys | updated\n" + "\n".join(sorted(lines)) + ("\n" if lines else ""))
if not shards:
    (out / "other.md").write_text("title | type | keys | updated\n")
PY
```

`changelog.md`**:** one line per structural change: date, verb, from, to.

`Upcoming.md`**:** Overdue, then one heading per month. Open tasks only, each with its `due:` date and a link to its note. A one-line note that maintenance rebuilds it. Retrieval reads this file whole, so it stays under ~150 lines.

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
| incidents | `10-Incidents/**` | Template required. Errors verbatim. Append timeline. Status moves open → mitigated → resolved. Append that system's known-errors row; do not read the file. Incident History on the system note stays at most 10 lines. |
| systems | `20-Systems/**` | One note per system. Every alias in frontmatter and `aliases.md`. Dashboards are links, not credentials. |
| runbooks | `30-Runbooks/**` | Numbered copy-paste steps, verification, rollback. On a procedure change, update the runbook and link the incident. |
| tasks | `40-Tasks/**` | One open future instance per recurring note. Never delete Completion History rows. |
| projects | `50-Projects/**` | `status` active, waiting, or done. Dates chronological. Done → `90-Archive/50-Projects/`. |
| people | `60-People/**` | Role, team, systems. Interactions log. Work contact pointer only. |
| meetings | `70-Meetings/**` | `YYYY-MM-DD Meeting - Topic.md`. Action items are dated tasks. A postmortem links the incident. |
| knowledge | `80-Knowledge/**` | One concept per note. Update rather than duplicate. An approved discussion outcome that is not about one system or project lands here as `type: decision`. |
| worklog | `85-Work-Log/**` | Daily log links out. Support-week notes from the support-week template; handover filled at week end. |
| archive | `90-Archive/**` | Still searchable. New notes are never created here. |

## Seed

- `Home.md` links each area's `README.md`, Upcoming, Links, `10-Incidents/known-errors/`, the checklist, and the rotation, plus a short layout paragraph.
- Each area `README.md` is a short map, under ~40 lines: one line on what belongs there, and which index shard to grep. Not a catalog of every note. Incidents README headings: Open, Recent. Full history is the known-errors files.
- `Prod Support Week Checklist.md`: a starter marked **starter — replace in the interview**. Start: access, handover, open incidents, jobs, changes. Daily: dashboards, batches, error alerts, queues, certificate alerts, ticket queue. End: handover, open-incident summary, runbooks touched.
- `40-Tasks/Recurring/TLM Task.md` with placeholders.
- One example incident tagged `example` (expired-certificate batch failure) with a system note and a row in that system's `known-errors/` file. The usage guide says to archive it once real incidents exist.
- `80-Knowledge/How Sidekick Works.md`: Agent mode, this folder open; `.github/`, `.vscode/`, and `_system/` are operational. Indexes are sharded and grepped, never loaded whole. Resolved incidents older than 90 days are archived; the known-error row stays.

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

Think out loud without filing anything: `/discussion-mode`, or "let's discuss whether to raise the pool size". It reads the notes and answers, but writes nothing for the rest of the chat. When you are ready, "save the outcome" — it shows a 3–6 line summary and files it only after you approve, or files the summary you wrote yourself. Walk away without saving and nothing was kept.

If what you send is thin, it asks a question instead of filing a half-note. Say "save it" or "don't know" and it files what it has with `TBD` in the gap. Anything you left hanging comes back once before the chat ends, and `/notes-maintenance` lists `TBD` notes later.

Also: system facts, runbook steps, meeting decisions with an owner and a date. "Plan this month" or `/notes-maintenance`. Imports go in `_staging/`, then "import my staging folder". "Keep answers shorter" edits preferences and sticks.

Never paste passwords or customer data. If a skill does not load, check Agent mode and `chat.useAgentSkills`, or say "use the capture-workflow skill". Ticket ids and exact error strings are what make the next search a single `rg -m 3` of one known-errors file. Answers stay the same length as the vault grows. Resolved incidents older than 90 days move to the archive; say "check archive" to search those notes. Nothing is deleted. Archive the example incident once real ones exist.

## Finish

1. Print the final tree.
2. Confirm four `SKILL.md` files have `name` matching the folder and a `description`, and that none sets `disable-model-invocation`. Confirm `copilot-instructions.md` is under 50 lines, every area file has the right `applyTo`, templates exist, `.vscode/settings.json` matches the block above, and `_system/rebuild-indexes.sh` has been run so `_system/index/` exists. There is no single `index.md` and no vault-wide `Known Errors.md`.
3. Print the usage guide.
4. Tell me to capture later from Copilot Agent mode in this workspace.
