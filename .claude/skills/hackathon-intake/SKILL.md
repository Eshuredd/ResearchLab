---
name: hackathon-intake
description: Start work on a new hackathon. Given an event link, create hackathons/<slug>/ from the template and fill brief.md with verified, cited facts — format, dates, judging criteria, deliverables, and rules on AI use. Use when the user shares a hackathon URL or names a new event.
---

# Hackathon Intake

Every later skill depends on `brief.md`, so get it right and keep it factual.

## Steps

1. Pick a short kebab-case slug. Copy `hackathons/_template/` to `hackathons/<slug>/`
   (skip if it exists — then update the brief instead).
2. Read the official pages: landing page, rules/terms, FAQ, judging page, and any
   problem statements or sample questions. Open collapsed FAQ sections. If a page
   needs sign-in, say so and ask the builder to paste the text.
3. Fill every field in `brief.md`. Copy judging criteria names verbatim, with weights
   if published. Use the event's time zone for every date.
4. Classify the **format**, because it changes what a good idea looks like:
   - *code build* — ship a working product or demo
   - *agent build* — problem given on the day; judged on engineering and defence
   - *design / pitch* — judged on the concept, research and presentation
   - *written challenge* — answers produced with a named tool
   If the problem is revealed on the day, say so clearly: ideation then means
   preparing a toolkit and domain knowledge, not picking a project.
5. Record the **AI-assistance rules**. If the submission must be the builder's own
   work or made with a specific tool, write that at the top of the brief.
6. Mark anything you could not confirm as `UNVERIFIED`. Never fill gaps from memory
   or from unofficial sites; those can go under "Sources" as leads only.
7. Ask the builder for anything only they know: team, hours available, skills, budget.
8. Add a first entry to the event's `decision-log.md`: "Intake complete".

## Output

A filled `brief.md`, plus a 3–5 line summary to the builder: format, deadline,
top judging criteria, and any rule that rules ideas in or out.
