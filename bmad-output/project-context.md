# Project Context — HackathonLab

> The project **constitution**. This document is loaded by every BMAD planning skill
> so they all share the same ground truth. Keep it tight, current, and authoritative.
> When a major decision changes scope, update this file and append the change to
> `decision-log.md`.

- **Track:** quick-flow  _(quick-flow | bmad-method | enterprise)_
- **Created:** 2026-12-07T17:49:14Z

---

## Project Goal

Discover and select one original, technically impressive, competitive project to
build for **Bharat Builds Winter Hacks** (WeMakeDevs × AWS). "Done" for this phase =
a single project explicitly selected by the builder, backed by verified hackathon
rules, competitor research, and a feasibility assessment.

**Current phase:** research & brainstorming only. No hackathon project chosen yet.

## Primary Users

- **Now:** the builder, who needs a well-researched shortlist and a clear selection decision.
- **Later:** end users of the chosen project (TBD, defined once a project is selected)
  and hackathon judges.

## Scope

In scope for this phase:
1. Verify official hackathon rules, deadlines, themes, and judging criteria (cite sources).
2. Problem discovery and ideation.
3. Competitor / prior-art research (incl. past hackathon winners) to rule out saturated ideas.
4. Technical feasibility analysis (solo builder, time, budget, AWS fit, public datasets).
5. Shortlist → explicit project selection.

No application features defined yet.

## Core Constraints

- Hackathon rules, deadlines, and judging criteria must be **verified from official sources**, never assumed.
- Selection criteria: **originality, technical depth, real-world impact, demo quality**.
- **Meaningful AWS integration** where it genuinely fits (not token usage).
- **Solo-developer feasible** within the hackathon timeline and a limited budget.
- Prefer **publicly available datasets** and **affordable / free-tier infrastructure**.
- Avoid generic AI wrappers and oversaturated idea categories.
- **Conserve Claude Pro usage:** lean sessions, minimal subagent fan-out, reuse artifacts.

## Non-Goals

- **No application development** until a project is explicitly selected by the builder.
- No PRD, architecture document, tech-spec, stories, or implementation plan yet.
- No generic "chat with your X" / thin LLM-wrapper projects.
- No ideas that require paid/proprietary datasets or costly infrastructure.

## Key Stakeholders / Roles

- **Builder / decision-maker:** solo engineering student (makes the final project selection).
- **Assistants:** Claude Code and Codex (research, planning, and later development support).
- **Reviewers:** hackathon judges (criteria to be verified).

## Glossary

- **Bharat Builds Winter Hacks:** the target hackathon, organized by WeMakeDevs with AWS.
- **Shortlist:** candidate ideas that pass originality + feasibility screening.
- **Selection:** the builder's explicit choice of one project; this gates all planning and development.

---

## Decision Thread

Running decisions live in [`decision-log.md`](./decision-log.md). The first entry is
the track choice from initialization. Consult it before making decisions that might
contradict earlier ones.

## Planning Status (count-based)

- **Track:** quick-flow
- **Stories defined:** _(updated by sprint-planning / story creation)_
- **Stories remaining:** _(count-based delivery — no points, no velocity)_

_This document plans the work. Implementation is handed to external dev tools via
ready-for-dev story files; the planning plugin never writes or tests application code._
