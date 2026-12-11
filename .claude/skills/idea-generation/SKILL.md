---
name: idea-generation
description: Generate a wide, varied list of hackathon ideas for an event whose brief.md exists, using several distinct methods so ideas don't all look like an LLM's first answer. Use when the user asks for hackathon ideas or to brainstorm for an event.
---

# Idea Generation

Diverge first. Judging comes later (prior-art-check, idea-scoring).

## Before you start

Read `hackathons/<slug>/brief.md`. Note the format, themes, sponsor tech, time and
team. If the problem is revealed on the day, generate **preparation angles** instead
(domains to study, reusable components, likely problem types).

Ask the builder one or two quick questions if the brief doesn't say: what they're
good at, and any domain they know first-hand (their city, college, family business,
a hobby). First-hand knowledge is the most reliable source of original ideas.

## Methods — use at least four, and label each idea with its method

1. **Lived pain** — problems the builder or people near them actually face.
2. **Theme × place** — the theme applied to a specific Indian (or local) context:
   a district, a language, a trade, a public service.
3. **Sponsor-tech-first** — what does the sponsor's API or service make newly easy?
   Only keep ideas where removing that tech would break the idea.
4. **Data-first** — start from a public dataset or open API and ask who needs it acted on.
5. **Workflow, not chat** — take a slow manual workflow and automate a step end to end.
   Avoid "chat with your X".
6. **Constraint flip** — offline-first, low-end phone, voice-only, regional language,
   no-literacy, very low bandwidth.
7. **Past-winner remix** — take a winning idea's *mechanism* into a different domain.
8. **The obvious idea, then step past it** — write down what everyone will build,
   then list three ways to be more specific or more ambitious.

## Rules

- Aim for 15–25 ideas. Quantity and variety beat polish here.
- One line each, plus who it's for and the pain it removes.
- Each idea must fit the event format and the builder's time.
- Write them into `ideas.md`. Don't score or cut yet.

## Output

The filled table in `ideas.md` and a two-line note on which methods produced the
most promising ones. Next step: prior-art-check.
