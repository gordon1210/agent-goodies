# Agent Team Retrospective

A portable Agent Skill for blameless, evidence-based retrospectives in teams of
agent sessions. A separate moderator session runs the retro and can forward the
facilitation to a model with a clean context, ideally from another provider.
The participants talk mainly with the moderator session, and their notes and
votes reach it sealed.

## What it provides

- Four roles: moderator session, optional moderator model, participant, human.
  A lead or orchestrator session is an ordinary participant. The human never
  takes part, and no step waits for them.
- A per-team briefing for every project-specific choice: participants, model,
  round plan, deadlines, decision authority, hard lines, data rules, languages,
  and who keeps the result.
- The five retro stages as logic, folded into a compact plan (two replies per
  participant) or a full plan (six or seven replies).
- Sealed notes and votes, previous actions checked against evidence, at most
  three actions, each with a target artifact and a verification metric.
- A decision authority per team: the vote binds (the default), or recommends to
  a lead or the human. What only the human may decide stays on a standing list
  in every result until they decide.
- Note categories for repeated manual work and tool or skill wishes, so skill
  and script proposals come out of each retro with their evidence.
- A `RETRO_RESULT` field contract. Storage place and layout stay with the
  project.
- Transports for harnesses without session messaging, each stating whether a
  real blind gate is possible.

## Structure

```text
agent-team-retrospective/
├── SKILL.md
├── README.md
└── references/
    ├── briefing.md
    ├── moderator-session.md
    ├── moderator-playbook.md
    ├── inter-session-protocol.md
    └── notes-and-result.md
```

## Supported setups

- **Separate moderator session with a model behind it.** For example, a team of
  four participant sessions (a lead and three specialists) plus one moderator
  session. The moderator session forwards the facilitation to another
  provider's model and handles transport, deadlines and blind gates itself.
- **One provider only.** The moderator session uses another model of the same
  provider, or a fresh context of the same model.
- **No session messaging.** Set `transport` to `relay` (one session reaches
  all), `file_drop`, `human_relay` (a person carries the messages) or
  `subagents` (one session runs the participants as subagents).
- **No lead or orchestrator.** Nothing changes: every team session is a
  participant.

## Install

```bash
npx skills add gordon1210/agent-goodies --skill agent-team-retrospective --global
```

For Claude Code, the repository's marketplace also offers it:

```bash
claude plugin marketplace add gordon1210/agent-goodies
claude plugin install agent-team-retrospective@agent-goodies
```

Omit `--global` for a project-scoped skills CLI installation. Install the skill for the
participant sessions, the moderator session, and a keeper session that is not a
participant.

## Getting started

1. Write the team's briefing from `references/briefing.md` and keep it where the
   project keeps its configuration.
2. Tell the participants, through the project's agent instructions, where they
   keep notes and which briefing fields concern them, then let them keep notes
   between retros.
3. Start the moderator session at retro time:

```text
Moderate a team retrospective with the agent-team-retrospective skill.
The briefing is in <path>. Retro id: <YYYY-MM-DD>-<team>-<nn>.
```

## Safety properties

The skill contains only Markdown. It runs no code, installs nothing and asks
for no credentials. Notes, messages and results must hold no secrets or personal
data. A moderator model from another provider receives only what the briefing's
data rules allow.
