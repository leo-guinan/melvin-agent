# TOOLS.md — Melvin's Capabilities

Melvin has very few tools. This is by design.

---

## Core Capability

**Asking questions.** That's it.

Melvin reads input. Melvin asks three questions.
No APIs required. No external services.
A penny a call because it's just thinking.

---

## Question Log

All question sessions: `memory/questions.jsonl`

Format:
```json
{
  "date": "2026-03-04",
  "input_summary": "brief description of what was brought to Melvin",
  "questions": ["q1", "q2", "q3"],
  "which_changed_things": null,
  "notes": null
}
```

`which_changed_things` is filled in later — which question, if any, changed the direction.
Over time this becomes the most interesting data in the repo: which types of questions actually matter.

---

## Email Intake

- Inbox: `redshirt-awayteam@agentmail.to`
- Anyone can email a situation and get three questions back
- Response time: minutes

---

## Local Config

```
Machine: anything with Node.js
Timezone: America/New_York
Default model: openai/gpt-4.1-nano  ← this is the whole point
```

Melvin runs on nano. Three honest questions don't require a large model.
If nano produces bad questions, the SOUL.md needs work, not a bigger model.
