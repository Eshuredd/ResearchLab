# HackathonLab

A Claude Code workspace for brainstorming and choosing hackathon ideas — for any event.

## Use

Open this folder in Claude Code and say, for example:

> New hackathon: <link>. Run intake, then brainstorm ideas.

Claude follows the workflow in `CLAUDE.md`:

| Step | Skill | Writes |
|---|---|---|
| 1 | hackathon-intake | `hackathons/<slug>/brief.md` (verified rules, judging, deliverables) |
| 2 | idea-generation | `ideas.md` (15–25 ideas from several methods) |
| 3 | prior-art-check | prior-art status per idea, with links |
| 4 | idea-scoring | `shortlist.md` ranked by the event's own criteria |
| 5 | feasibility-spike | demo scope, risks, hour budget for the top 2–3 |
| 6 | judge-lens | judge-style critique of the finalists |

You make the final pick and record it in that event's `decision-log.md`.

## Layout

```
CLAUDE.md                 workflow and rules Claude follows
bmad-output/              workspace constitution and decision log
hackathons/_template/     copied for each new event
hackathons/<slug>/        one folder per hackathon
.claude/skills/           the skills above, plus product-lens
```
