---
name: feasibility-spike
description: Pressure-test the top 2–3 shortlisted hackathon ideas for buildability — smallest convincing demo, architecture sketch, data and API availability, hour budget and top risks. Use after idea-scoring or when the user asks if an idea is doable in the time.
---

# Feasibility Spike

Short, concrete, and only for the top 2–3 ideas.

## For each idea

1. **Smallest convincing demo** — the one flow a judge must see. Everything else is optional.
2. **Architecture sketch** — 4–8 boxes: inputs, processing, model or service calls,
   storage, UI. Mark where sponsor tech sits and why it's needed.
3. **Data and APIs** — name each one; confirm it's public or free and has the fields
   needed (check docs or sample data). Flag rate limits, sign-up approvals or costs.
4. **Hour budget** — setup, core feature, UI, demo prep, buffer (at least 20%).
   Compare with hours available in `brief.md`.
5. **Top 3 risks** — and how to de-risk each in the first two hours (a quick test
   call, a sample file, a throwaway prototype).
6. **Fallback** — what's the reduced version if the hardest part fails?

## Rules

- Verify API and dataset availability from their docs; don't assume.
- Don't write application code here. A short test call to confirm an API works is fine.
- Call out anything that would need paid services or credentials the builder lacks.

## Output

Fill the "Feasibility spikes" section of `shortlist.md` and give a verdict per idea:
**go**, **go with cuts** (say which), or **no-go**. Next step: judge-lens.
