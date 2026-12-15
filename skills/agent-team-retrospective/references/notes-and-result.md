# Notes and Result

This file defines what a personal note and a retro result contain. Where notes
live and where results are stored is project configuration (`notes_location`,
`keeper`). The skill prescribes no storage tool and no page layout.

## 1. Personal notes between retros

Every participant keeps its own notes. Write a note when the event happens, not
at retro time, when the context is gone.

### Categories

| Category | Write it when |
|---|---|
| `FRICTION` | Something caused rework, delay, errors or a returned handoff. |
| `WIN` | A practice, check or artifact saved work or caught a problem. |
| `PUZZLE` | Something behaved unexpectedly and the cause is unclear. |
| `REPEATED_BY_HAND` | You did the same manual steps again that a script, check or skill could do. |
| `TOOL_OR_SKILL_WISH` | A tool, script or skill would have saved real work. |

### Fields

- **date** and **category**;
- **ref:** a file, commit, test run, ticket or message that shows it;
- **fact:** what happened, without blame;
- **impact:** rework, delay, error or saving;
- for `REPEATED_BY_HAND`: how often, and the steps;
- for `TOOL_OR_SKILL_WISH`: what it would do, and the refs that show the need.

### Example

```text
- 2026-12-10 FRICTION  ref: commit 3f2a91c, issue #42
  fact: Handoff arrived without the updated error-code list; two rework cycles.
  impact: two extra iterations, one failed integration run.
- 2026-12-12 WIN  ref: CI run 1187
  fact: The pre-handoff contract check caught a renamed field before merge.
  impact: no rework in the client.
- 2026-12-13 REPEATED_BY_HAND  ref: session log of 12-11, 12-12, 12-13
  fact: Rebuilt the fixture database by hand three times (six commands each).
  impact: about 20 minutes per run; one run used stale fixtures.
```

### Rules

- Two or three lines per note: facts and refs, no fix in the note itself.
- No secrets, credentials or personal data.
- If something blocks work now, fix or escalate it now, and still write a note
  so the retro can look at the systemic cause.
- Write wins as well as friction.
- Submit every pending note in the notes round, each mapped to one of the
  format's prompts.
- After the result is out, clear the notes you submitted: delete or archive
  them, as your notes location allows. Notes written after your submission stay
  for the next retro.

## 2. `RETRO_RESULT`

The moderator session sends one `RETRO_RESULT` to every participant and the
keeper; `human` reads it where the keeper stores it. The fields below are a
contract, not a layout: the keeper stores the content in whatever form and place
the project uses, without changing what it says.

| Field | Content |
|---|---|
| `retro_id`, `date` | As in the briefing. |
| `status` | `held` or `skipped`. A skipped result carries only the id, the date, the status, `awaiting_human` and the run record. |
| `participants` | Ids, with absences per round. |
| `format`, `plan` | The format used, and the round plan as run. |
| `previous_actions` | Each due action with status (`done-effective`, `done-no-effect`, `not-done`, `dropped`, `unverified`, `undecided`) and its evidence. |
| `what_worked` | Practices to keep, each with its ref. |
| `clusters` | Title, evidence, `k of n`, control class, the causes explored, the agreed cause, and dissent or open questions. |
| `actions` | At most 3. Each with id, target artifact, change, owner (or `owner needed`), execution mode, verification metric, check by, and whether it is committed, a recommendation awaiting the lead, or on `awaiting_human`. |
| `tied` | Candidates tied at the cut: awaiting the lead's pick, or not committed. |
| `removed_candidates` | Candidates removed by an objection, with the objection and the rule. |
| `awaiting_human` | The standing list of items only `human` decides (section 3). |
| `skill_and_script_proposals` | Proposals from `REPEATED_BY_HAND` and `TOOL_OR_SKILL_WISH` notes that did not become actions, with their evidence. |
| `roti` | Each participant's score and the average. |
| `next_retro` | Adjustments that participants suggested for the next retro. |
| `run_record` | The moderator session, the moderator model, any fallback and from which round, the transport, whether the blind gates were real, and anything `data_rules` kept from the model. |

Actions take the id `<retro_id>-A<n>`, escalations `<retro_id>-E<n>`, so later
retros can refer to them. An id never changes. The keeper stores every later
`RETRO_DECISION` with the newest stored result.

## 3. `awaiting_human`

The list of items only `human` decides. Nothing waits for `human`: the team
goes on with everything else, and every result carries the list forward until
`human` decides.

| Kind | Comes from | `human` answers |
|---|---|---|
| `approval` | An action in `draft-for-human-review` or `human-only`: one that touches a hard line, comes from an `INFLUENCE_PROPOSAL` cluster, or targets an artifact outside its owner's `edit_rights`. | `approved` (for `human-only`: the human makes the change) or `rejected` |
| `recommendation` | A locked action under `recommend_to_human`. | `confirmed` (with an owner, if it has none), `changed` (with the change) or `rejected` |
| `escalation` | An `OUT_OF_CONTROL` item. | A decision, in one sentence |

Each item holds its id, its kind, `since` (the retro that added it), the
question for `human`, and its refs, such as the draft or the evidence.

- **Carrying:** every result, a skipped one too, holds the whole list: the
  previous result's items without those a stored decision from `human`
  answered, plus this retro's new items. An unanswered item is never dropped.
  A retro that could not read the previous results says so in place of the
  list; the next retro takes the list from the newest result that holds one.
- **Answers:** `human` gives decisions to the keeper whenever they choose, in
  any form. The keeper sends them as a `RETRO_DECISION` with `from: human`
  (`inter-session-protocol.md`, section 3) and stores it with the newest
  result. When the keeper is the moderator session, `human` writes the decision
  where the results are stored. The next retro applies it when it reads the
  previous results.
- **Until then:** the team acts on an item only as far as its execution mode
  allows without approval, such as writing the draft. An item on the list is
  not a due action, gets no status, and is no Groundhog Day signal.
- **After an answer:** an approved or confirmed action becomes a committed
  action, and its `check_by` counts from the decision. A rejected item is not
  carried forward.
- **Recurring themes:** when a later cluster matches an item on the list, add
  the new evidence to that item instead of drafting a new candidate.
- An action on the list used one of the three slots of the retro that locked
  it, and no slot of a later retro.
