# Decision Log — HackathonLab

A threaded, append-only record of decisions made across BMAD planning workflows.
Every later skill (brief, PRD, architecture, stories) appends here so the reasoning
behind the plan stays visible and consistent.

**How to use:** add a new entry at the top of the log (newest first). Never rewrite
or delete past entries — supersede them with a new entry that references the old one.

## Entry format

```
### YYYY-MM-DD — <short title>
- **Decision:** <what was decided>
- **Rationale:** <why; alternatives considered>
- **Made by:** <skill/workflow, e.g. bmad-init, prd, architecture>
- **Supersedes:** <link to prior entry, if any>
```

---

### 2026-12-11 — Workspace generalised to any hackathon
- **Decision:** HackathonLab is now a reusable ideation workspace for any event.
  Event facts moved out of `project-context.md` into `hackathons/<slug>/brief.md`;
  Bharat Builds Winter Hacks became the first entry, `hackathons/bharat-builds-winter-hacks/`.
- **Rationale:** The builder enters several hackathons with different formats
  (code builds, agent builds, written challenges). One constitution plus per-event
  briefs avoids re-scaffolding and stops one event's constraints leaking into another.
- **Changes:** added CLAUDE.md, a per-event template, and skills hackathon-intake,
  idea-generation, prior-art-check, idea-scoring, feasibility-spike, judge-lens.
  Removed market-research (aimed at market sizing and investor research).
- **Made by:** builder with Claude
- **Supersedes:** scope of 2026-12-07 entry (track choice still stands)

### 2026-12-07 — Track selected: quick-flow
- **Decision:** Initialized this project on the **quick-flow** track.
- **Rationale:** Solo builder, no features defined yet; work is research &
  brainstorming toward selecting a hackathon project. Quick Flow keeps overhead low
  and conserves Claude usage. Revisit the track once a project is selected
  (likely stays Quick Flow given solo + hackathon timeline).
- **Scope gate:** Workspace initialized for research/brainstorming only. No PRD,
  architecture, tech-spec, or implementation plan until the builder explicitly
  selects a project.
- **Made by:** bmad-init
- **Supersedes:** none
