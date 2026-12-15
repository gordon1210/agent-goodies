# Retro Briefing

The briefing is a team's retro configuration. Every project-specific choice comes
from it; the skill itself names no session, tool, model, storage place or page
layout.

Whoever starts the moderator session supplies the briefing: a person, a scheduler,
or a session the project names. The standing fields usually live in a project
file that the starter points to; the starter adds the per-retro fields. When a
required field is missing, the moderator session asks the starter before it
opens the retro. Optional fields fall back to the defaults below.

Participants need some fields too: `moderator_session`, `notes_location`,
`signal_sources`, `edit_rights` and `data_rules`. The project
gives them these through its agent instructions or by pointing them to the
briefing file; write `moderator_session` out there rather than relying on its
default. `RETRO_OPEN` repeats what a participant needs during the retro.

## Standing fields

| Field | Meaning | Default |
|---|---|---|
| `team` | Short team name, used in retro ids. | `team` |
| `participants` | Participant ids (the session names) with a one-line role each. Any number from two upward. A lead or orchestrator session is listed like any other participant. | Required |
| `moderator_session` | Id of the moderator session. It is never a participant. | The session that received the briefing |
| `moderator_model` | How the moderator session reaches its facilitation model, in order of preference (see `moderator-session.md`). | The moderator session facilitates itself with a clean context |
| `model_timeout` | How long the moderator session waits for one model answer before it counts as failed. | 15 minutes |
| `human` | The person who holds the hard lines and decides the items on `awaiting_human` (`notes-and-result.md`, section 3). Never a participant, and no step waits for them: they read the results where the keeper stores them and send decisions through the keeper whenever they choose. | The project owner |
| `rounds` | `compact`, `full`, or a custom plan that maps the five stages to rounds. | `compact` |
| `deadlines` | Reply window per round and when the one reminder goes out. May differ per round. | Reply within 60 minutes; reminder after 30 minutes |
| `decision_authority` | `binding` (the team vote decides), `recommend_to_lead: <participant id>` (the lead confirms before the next retro), or `recommend_to_human` (every locked action waits on `awaiting_human`). | `binding` |
| `hard_lines` | Rules no retro action may change without `human`, whatever the decision authority. An action that touches one waits on `awaiting_human`. | None |
| `policies` | Project rules every action must respect, such as approved sources for skills or dependencies. | None |
| `edit_rights` | Which artifacts each participant may change on its own. | None known: every action is at least `draft-for-human-review` and waits on `awaiting_human`. A team that should act without the human sets this field. |
| `data_rules` | What may be sent to which model or provider, and what must never appear in notes or messages. | Required when `moderator_model` lists a model of another provider. Otherwise: the inputs `moderator-session.md` lists may go to the configured model, nothing else; no secrets, credentials or personal data anywhere. |
| `chat_language` | Language of all retro messages. | English |
| `result_language` | Language of `RETRO_RESULT`. | `chat_language` |
| `keeper` | Who receives `RETRO_RESULT` to store it and passes on decisions from `human`: a participant id, a person, or the moderator session itself. How and where it is stored is the keeper's project rule. | The starter, if a person; otherwise required |
| `previous_results` | Where the moderator session reads earlier results, or `ask keeper`; how many to read. | `ask keeper`; the last 3 |
| `notes_location` | Where participants keep their personal notes. | Each participant's own private file or memory |
| `state_location` | Where the moderator session keeps its state file per retro; ideally a place participants do not read. | The moderator session's working directory; the run record then says the gates were blind by instruction only if participants can read it |
| `transport` | `direct`, `relay`, `file_drop`, `human_relay` or `subagents` (`inter-session-protocol.md`, section 6). | `direct` |
| `signal_sources` | Where participants find objective signals: CI runs, issue tracker queries, logs. | Each participant's own work record |
| `reserved_slot` | Optional: one of the three action slots kept for a named risk class, such as security or test reliability. Only the team or the human sets it, never the moderator. | None |
| `skip_if_empty` | Close without a retro when no previous action is due and the first round brings no notes and no signals. | `true` |

## Per-retro fields

| Field | Meaning |
|---|---|
| `retro_id` | `<YYYY-MM-DD>-<team>-<nn>` |
| `start` | When the moderator session opens the retro. |
| `format` | Optional: the format for this retro (`moderator-playbook.md`, section 3), chosen by the starter. Never the format used last time. |
| `notes` | Optional remarks from the starter, such as a participant known to be absent. |

## Example

```yaml
team: shop
participants:
  - id: lead
    role: plans and splits work, reviews merges
  - id: backend
    role: API and data layer
  - id: frontend
    role: web client
  - id: qa
    role: test suites and release checks
moderator_session: retro-mod
moderator_model:
  - another provider's model, reached through its command-line client
  - a different model of the same provider, as a subagent
model_timeout: 15m
human: the project owner
rounds: compact
deadlines: { reply_window: 60m, reminder_after: 30m }
decision_authority: { recommend_to_lead: lead }
hard_lines:
  - release and deployment rules
  - anything that sends data to a new external service
policies:
  - no new runtime dependency without the lead's review
edit_rights:
  lead: [AGENTS.md, handoff templates]
  backend: [backend prompts, API contract checks]
  frontend: [frontend prompts]
  qa: [test checklists, CI test gates]
data_rules: no source code or customer data to the external model
chat_language: English
result_language: English
keeper: lead
previous_results: ask keeper
retro_id: 2026-12-15-shop-07
start: 2026-12-15T18:00
```
