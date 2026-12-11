---
name: idea-scoring
description: Score the surviving hackathon ideas against that event's own judging criteria plus feasibility and demo-ability, and write a ranked shortlist.md. Use after prior-art-check, or when the user asks which idea to pick.
---

# Idea Scoring

Score against what *this* event's judges reward, not a generic rubric.

## Build the rubric

1. Take the judging criteria from `brief.md` with their weights. If no weights are
   published, weight them equally and say so.
2. Add three builder-side columns (always included):
   - **Feasibility** — can the builder ship a working demo in the hours available,
     with their skills, free data and free-tier services?
   - **Demo-ability** — can it be shown convincingly in 2–3 minutes?
   - **Originality** — from prior-art status: fresh 5, crowded-with-differentiator 3,
     saturated 1.
3. Show the rubric to the builder before scoring if the weights are a judgement call.

## Score

- Score each idea 1–5 per column, with a one-phrase reason for any 1 or 5.
- Compute the weighted total. Feasibility below 3 is a red flag whatever the total.
- Rank, and keep the top 5–7 in `shortlist.md`.
- For each, write the single biggest risk.

## Rules

- Be honest about uncertainty: if two ideas are within a few points, say they tie.
- Scores are a tool for the builder's decision, not the decision.

## Output

`shortlist.md` table and a 3-line summary: the leader, the best long shot, and the
safest option. Next step: feasibility-spike on the top 2–3.
