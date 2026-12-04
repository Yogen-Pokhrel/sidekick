# Sidekick

A personal work assistant for production support, built from plain markdown notes and GitHub Copilot.

You tell it what happened at work in normal sentences ("Payments API is throwing 504s again"). It files the information into an organized set of notes. Later you ask questions ("Have we seen this error before? How did we fix it?") and it finds the answer in your own notes.

## What problem does it solve?

People on production support deal with a lot of scattered information: incidents, error messages, fixes, dashboards, recurring admin tasks, on-call weeks, and who owns which system. Most of it ends up in chat threads, emails, or memory, and gets lost.

Sidekick gives all of that one home:

- **Incidents.** Log an issue across several messages. Updates go into the same note, and each fix is recorded so it can be found next time.
- **"Have we seen this before?"** Paste an error and it searches past incidents and known fixes.
- **Recurring tasks and due dates.** For example: "TLM is due on the 15th every month." It tracks the next due date and what is overdue.
- **Prod support weeks.** It keeps your rotation, a checklist, and a handover note.
- **Links.** Paste a dashboard or portal URL once and ask for it later by name.
- **Systems, runbooks, people, meetings, projects.** Each gets its own note, and related notes link to each other.

The notes are plain markdown files that link to each other with standard markdown links, so you can browse, search, and edit them yourself in VS Code or any markdown viewer.

## How it works

There is no app or server. Sidekick has two parts:

1. **A folder of notes**, organized by area (incidents, systems, runbooks, tasks, and so on).
2. **Instructions for GitHub Copilot** (in `.github/`). These tell Copilot how to file new information, how to search the notes cheaply, and how to keep everything tidy.

You talk to Copilot Chat in VS Code, and Copilot reads and writes the notes for you.

## Staying fast as the notes grow

A question does not get slower just because the folder is older. Copilot searches one small index and stops. It does not load the vault into the chat.

- Past fixes live in `10-Incidents/known-errors/`, one file per system, one line per incident (the error, the cause, and the fix). A question greps that file and returns at most three lines. The full incident note is opened only when that line has no steps.
- The search index is split by type, and incidents are split by year. Daily logs are not in the index. A date question opens that one day's file.
- `10-Incidents/` keeps open incidents and ones resolved in the last 90 days. Older resolved notes move to `90-Archive/` during housekeeping, after you confirm. The known-error line stays, so "have we seen this error?" still answers. Say "check archive" when you want those older notes opened.
- Area home pages stay short maps. A system note keeps the last 10 incidents, not the full history.

Housekeeping rebuilds the indexes with `_system/rebuild-indexes.sh` on disk, so that job does not read every note into the chat.

## What's in this repo right now

This repo has one file: [`sidekick-setup-prompt-copilot-format.md`](sidekick-setup-prompt-copilot-format.md). It is a one-time **setup prompt**. When you give it to Copilot, Copilot builds the whole Sidekick (folders, templates, instructions, and skills) in an empty folder, and then interviews you to fit it to your job.

## Requirements

- [VS Code](https://code.visualstudio.com/) with [GitHub Copilot](https://github.com/features/copilot) and Copilot Chat
- Copilot Chat **Agent mode** with agent skills turned on (the setup turns this on in `.vscode/settings.json`)

## Getting started

1. **Create an empty folder** for your Sidekick, for example `my-sidekick`, and copy `sidekick-setup-prompt-copilot-format.md` into it.
2. **Open that folder in VS Code.** Open it as the workspace itself, not as a subfolder of another project.
3. **Open Copilot Chat and switch to Agent mode.**
4. **Run the setup.** Type something like:
   > Follow the instructions in `sidekick-setup-prompt-copilot-format.md`.
5. **Answer the interview.** Copilot asks a few questions at a time about your role, team, systems, ticket tool, recurring tasks, support rotation, and favorite links. Skip any question, or say "done" to stop.

When setup finishes, Copilot prints a short usage guide and saves it as `How To Use Sidekick.md`. After that, the setup prompt file is no longer used, so you can delete it or keep it for reference.

## Everyday use

Always use **VS Code with the Sidekick folder open** and **Copilot Chat in Agent mode**. Ask and Edit modes, and other workspaces, do not load Sidekick's instructions.

### Log an incident

Send updates as they happen. They all go into the same incident note.

- "Prod issue: Payments API 504s since 9:40, INC1234567, P2, checkout failing for ~10%"
- "Root cause: DB pool exhausted after the 3.2 release"
- "Fixed: set maxPoolSize 50, then `kubectl rollout restart deploy/pay-api -n payments`"

### Ask about past problems

- "Have we seen `ORA-01555: snapshot too old` on the settlement job? What fixed it?"

### Track recurring tasks and due dates

- "TLM is due on the 15th every month"
- "Submitted TLM for December"
- "What's overdue?"

### Prod support weeks

- "I'm on prod support the week of Jan 4"
- "Give me the prod support checklist"
- "Start my support week"

### Save and find links

- "Splunk dashboard for payments: https://..."
- Later: "What's the link for the TLM portal?"

### Talk something through without saving it

Say `/discussion-mode`, or start with "let's discuss" or "don't save this". Sidekick reads your notes and talks the problem through, but writes nothing for the rest of the chat, even if you state new facts along the way.

- "Let's discuss whether we should raise the connection pool or fix the query"
- Later, when you want it kept: "save the outcome". It drafts a short summary and files it only after you approve it, or files the summary you write yourself.
- End the chat without saving and nothing was recorded.

### Housekeeping

- "Plan this month"
- `/notes-maintenance`: tidies the inbox, rebuilds the due-date list and search indexes, and flags duplicate or stale notes
- "Keep answers shorter": changes the answer style, and the change sticks

### Import old notes

Put exports from OneNote, Confluence, Word, email, or tickets into `_staging/` (remove secrets first), then say "import my staging folder".

## Guidelines

- **Never paste passwords, API keys, tokens, connection strings, or customer personal data.** Write where to find them instead, for example "see secret manager". Sidekick redacts secrets it notices, but don't rely on that.
- **Follow your company's data policy.** Check whether you are allowed to keep work notes locally or in a git repo, and don't push your notes to a public remote.
- **Include ticket IDs and exact error text.** They make future searches fast and accurate. Sidekick keeps them word for word.
- **Write the way you talk.** Words like "next Friday" or "mid-month" are turned into real dates.
- **Expect a question when something is unclear.** If what you send is missing a detail that matters later, Sidekick asks instead of saving a half-note. Say "save it" or "don't know" to file it anyway, with `TBD` where the gap is. It checks once more before the chat ends about anything still unanswered.
- **Nothing is deleted.** Old notes are moved to `90-Archive/`. Everyday questions use the indexes. Say "check archive" to search older notes.
- **Archive the example incident** that setup creates once you have real ones.
- **Keep one Sidekick per person.** It is built around one person's role, systems, and preferences.

## Folder layout (after setup)

| Folder | What goes there |
|---|---|
| `00-Inbox/` | Items that haven't been filed yet |
| `10-Incidents/` | Open incidents and ones resolved in the last 90 days, plus `known-errors/` (one file per system: error, cause, fix) |
| `20-Systems/` | One note per system or service |
| `30-Runbooks/` | Step-by-step procedures, the support checklist, and the rotation |
| `40-Tasks/` | Tasks and recurring obligations |
| `50-Projects/` | Active projects |
| `60-People/` | Colleagues and contacts |
| `70-Meetings/` | Meeting notes and decisions |
| `80-Knowledge/` | General how-tos and concepts |
| `85-Work-Log/` | Daily logs and support-week notes |
| `90-Archive/` | Older notes. Not scanned unless you say "check archive" |
| `_attachments/` | Screenshots and files |
| `_staging/` | Drop zone for imports |
| `_templates/` | Note templates |
| `_system/` | Search indexes split by type, conventions, answer preferences, changelog. A script rebuilds the indexes |
| `.github/` | Copilot instructions and skills (the "brain") |

`Home.md` is the starting page, `Upcoming.md` lists open due dates, and `Links.md` holds every saved URL. Each area folder has a short `README.md`. The index, not the README, is the catalog of notes.

## Troubleshooting

- **Copilot isn't following the Sidekick rules.** Make sure you're in Agent mode with the Sidekick folder open as the workspace, and that `chat.useAgentSkills` is turned on.
- **A skill didn't run.** Name it directly, for example "use the capture-workflow skill".
- **Answers are too long or too short.** Say so ("keep answers shorter"). The preference is saved in `_system/preferences.md`.
