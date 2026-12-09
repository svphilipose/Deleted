# AI PRD · Juno

## Problem & user

Roadmap items and risks at RocketShip are tracked across Jira, Slack, email, and the product roadmap, so slipping work and new blockers surface late and only when a PM goes looking. Product managers on RocketShip's product team need Juno to watch those sources, flag the status of each roadmap item and risk, and propose a next step for anything blocked. Archetype assumed: a watcher, which reads continuously and raises flags without ever acting on them. That puts the most detail on Context, Permissions, and Verification.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Live reads from Jira, Slack, email, and the product roadmap; DMs and unrelated projects excluded; no cached data older than 15 minutes |
| 02 Tools | Four read tools and one draft tool; no write or send tools; no tracker-update tool by design |
| 03 Loop | 6 turns per run; stops and hands back on a missing source or conflicting statuses; under 30 seconds and $0.40 per run |
| 04 Memory | Team-scope status legend and dismissed-flag notes; no per-item status stored; a PM correction always wins |
| 05 Permissions | read auto · draft auto · write blocked · send blocked |
| 06 Verification | Every flag needs a working source link and an explicit signal in that source; 100% of rows must pass or be marked unverified |

## 01 Context · Data Requirements

- **Required sources:** The Jira projects that hold roadmap epics and risk tickets (status, due dates, blocked flags, comments); the Slack channels the product team uses for roadmap and delivery discussion; the product team's shared email threads and inbox labels about roadmap items and risks; and the product roadmap document, which is the reference for what items exist and when they are due. [FILL IN: exact Jira project keys, Slack channel names, email labels, and the roadmap's location.]
- **Deliberate exclusions:** Slack DMs and private channels Juno was not added to, personal email outside the shared product threads, Jira projects not tied to the roadmap, and any people or HR data. A status flag needs project facts, not private conversation, and the privacy exposure outweighs the small extra signal.
- **How fresh it must be:** Read live at request time, with no cached snapshot older than 15 minutes. A change made in a source shows up in the next run's answer, and each flag states when its sources were last read.
- **When a source is unreachable:** Fail loudly. The email or answer opens with a notice naming the unreachable source, and every row that depends on it is marked "source unavailable" rather than given a guessed status. Juno never fills the gap from memory or from the other sources alone.

## 02 Tools · System Capabilities

- **The verb list:**
  - `read_jira` (read): items, status, due dates, blocked flags, and comments in the roadmap projects.
  - `read_slack` (read): messages in approved channels.
  - `read_email` (read): approved shared threads and labels.
  - `read_roadmap` (read): the product roadmap items and dates.
  - `draft_flag_report` (draft): builds the flag table (status color, notes, source links, next step for blocked rows) and shows it only to the requesting PM.
- **Deliberate omissions:** No `update_jira` or roadmap-edit tool, so Juno can report status but cannot change the source of truth and an error cannot corrupt it. No tool that messages or emails people, because the PM first answer limits Juno to reading sources.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** 6 turns per run: one read per source, one to reconcile, and one to draft.
- **Escalation trigger:** Stop and hand back to the PM when a required source is unreachable, when two sources disagree on an item's status and Juno cannot tell which is newer, when a flag would need a source Juno lacks access to, or when the turn ceiling is hit. The hand-back says what was done and what is missing.
- **Latency and cost target:** Most runs finish in under 30 seconds and under $0.40 per run. These are proposed targets and should be tuned against real usage.

## 04 Memory · Data Requirements

- **What persists, at what scope:** Team scope: the status legend (Green = On Track, Red = At Risk, Gray = Not Started) and the rules for what counts as a blocker. User scope: a PM's watch list and notes on flags they dismissed, with the reason. Item status itself is never stored and is re-read from the sources each run.
- **How long it keeps it:** The legend and blocker rules last until a person edits them. A dismissed flag lasts 14 days or until its source changes, whichever comes first. Session notes expire when the session ends.
- **Write rules:** A PM's correction outranks Juno. If the item's owner states a status in Jira, Slack, or the roadmap, that stated status outranks Juno's inference. Juno does not re-raise a dismissed flag unless its source changes.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | auto |
| draft | auto |
| write | blocked |
| send | blocked |

**Justification:** Read is auto because it is the pillar's core job and changes nothing, but it is limited to the sources in 01 Context. Draft is auto because the output is shown only to the requesting PM and nothing leaves the chat, so a bad draft costs one correction. Write is blocked because a wrong update to Jira or the roadmap would be hard to spot and would mislead every later report. Send is blocked because the PM's first answer limits Juno to reading sources, and a sent message cannot be recalled, so any delivery stays with a person.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** Each row is checked before the report is shown. It must have a working link to the source it came from. A Red (At Risk) status must be backed by an explicit signal in that source, such as a missed due date, a blocked label, or a stated blocker. Status shows as color only, with no Owner column. Every row with a blocker has a suggested next step. The bar is 100% of rows passing. Weekly, a PM spot-checks a sample of flags against the sources, with a target of at least 90% of Red flags confirmed as correct.
- **Failure behavior:** A row that fails is fixed if possible. Otherwise it is kept in the report, marked "unverified" with the reason, and the PM is told which rows failed. Rows are never silently dropped, and a missed check never turns into a confident status.
