# Project Context — HackathonLab

> The project **constitution**. Loaded by every planning skill so they share the same
> ground truth. Event-specific facts live in `hackathons/<slug>/brief.md`, not here.
> When scope changes, update this file and append to `decision-log.md`.

- **Track:** quick-flow  _(quick-flow | bmad-method | enterprise)_
- **Created:** 2026-12-07T17:49:14Z
- **Generalised:** 2026-12-11 (see decision log)

---

## Project Goal

A reusable brainstorming and research workspace that, for **any** hackathon, takes the
builder from an event link to one explicitly chosen idea, backed by verified rules,
prior-art research and a feasibility check.

"Done" for a given hackathon = a selection recorded in `hackathons/<slug>/decision-log.md`.

## Primary Users

- **The builder** (solo engineering student by default; teams noted per event in `brief.md`).
- **Later:** that event's judges and the end users of the chosen idea.

## Scope

1. Intake: verify each event's rules, dates, themes, judging criteria and deliverables.
2. Ideation: wide, theme-aware idea generation.
3. Prior art: past winners, existing products and repos, to rule out saturated ideas.
4. Scoring against the event's own judging criteria plus builder constraints.
5. Feasibility spikes on the top few.
6. Builder makes an explicit selection.

## Default Constraints (an event's brief can override them)

- Event facts are verified from official sources and cited.
- Selection weighs **originality, technical depth, real-world impact, demo quality**,
  re-weighted to match the event's published criteria.
- Sponsor technology is used where it genuinely fits, not as a token.
- **Solo-feasible** within the event's time and a small budget.
- Prefer public datasets and free-tier infrastructure.
- No generic AI wrappers or oversaturated categories.
- Respect each event's rules on AI assistance and originality.
- **Conserve Claude usage:** lean sessions, minimal subagent fan-out, reuse artifacts.

## Non-Goals

- No application code here. A chosen idea is built in its own repo.
- No PRD, architecture or stories until the builder selects an idea for an event.

## Key Roles

- **Builder / decision-maker:** makes every final selection.
- **Assistants:** Claude Code and Codex (research, critique, later development support).
- **Reviewers:** each event's judges (criteria verified per event).

## Glossary

- **Brief:** verified facts about one event (`hackathons/<slug>/brief.md`).
- **Shortlist:** ideas that pass prior-art and feasibility screening.
- **Selection:** the builder's explicit choice; gates any planning or building.

## Decision Thread

Workspace-level decisions: [`decision-log.md`](./decision-log.md).
Event-level decisions: `hackathons/<slug>/decision-log.md`.
