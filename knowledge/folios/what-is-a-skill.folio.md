---
type: note
title: "What is a skill?"
status: stable
---
# What is a skill?

A **skill** is a procedure that lives in Zenvara's library, written so that the in-app chat can walk you through it step by step. A folio *explains* something and you read it top to bottom. A skill *does* something with you: you ask to be walked through the thing, and the assistant follows the procedure your installation has written down.

That difference is the whole point. When a team writes down "how we onboard a new supplier" as a folio, someone has to read it and then do it. Written as a skill, the assistant asks the questions the procedure starts with, walks the steps in order, and stops where the procedure says to stop — every time, the same way.

## What goes inside

A skill is a Markdown document with a small definition file beside it:

```
knowledge/skills/{name}.skill.yaml       # metadata
knowledge/skills/{name}/document.md      # the procedure
```

Note the shape: the document sits in a folder named after the skill, next to the `.skill.yaml`. The definition file is short:

```yaml
displayName: "Onboard a supplier"
description: "Collect the supplier's details, create the records, and verify the first order lands."
category: operations
tags:
  - suppliers
  - onboarding
status: active
```

Search matches the name, the `displayName`, the `description` and the body — so write the description as the thing the person would actually ask for.

## How the assistant finds it

Ask the chat a procedural question — "how do I onboard a supplier?", "walk me through closing the month" — and it searches this installation's own skills before answering from general knowledge. Two routes do that:

- A substring search over skill names, titles, descriptions and content. It works on every installation, with no setup.
- A semantic search over the whole knowledge estate — skills, folios, templates, and your installation notes — which finds documents by meaning rather than by matching words. It needs an embedding connection configured; until then the first route is what answers.

Because search is what surfaces a skill, the title and description matter as much as the body.

## Writing one

A skill is written in the second person, addressed to the assistant that will walk it. The shape that works:

- One opening paragraph: what this procedure achieves, and when to run it.
- An **ask these first** step — the two or three questions the procedure cannot start without.
- Numbered phases, one per real step, each naming the concrete thing it does rather than paraphrasing it.
- An explicit **stop when** — what "done" looks like. A procedure with no stated end runs forever.

Keep it to one procedure. If it covers two, it is two skills. If it explains without asking anyone to do anything, it is a folio wearing the wrong metadata.

## Skill, folio, or neither

A quick test:

- "What is X?" — a folio.
- "Walk me through X." — a skill.
- "How does Zenvara's API work?" — neither. The assistant already knows the platform; a skill that re-teaches it is a second copy that will drift out of date.

## Ideas to try

- Your month-end close, step by step, with the checks in the order your finance team actually does them.
- Onboarding: a new customer, a new supplier, a new team member.
- The runbook you page someone for at 3am, written as a walk rather than a wall of text.
- A review procedure — what to check, in what order, before something ships.

Two skills ship with this installation as worked examples: **Troubleshoot a failed run** and **Connect a new system**. Open either one in the Library to see the shape, then write your own — the procedures worth capturing are the ones your team keeps explaining to each other.
