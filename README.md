# Melvin

> Question finder. MetaSPN's honest child.  
> Built on [agent-repo-template](https://github.com/leo-guinan/agent-repo-template).

*"A penny a call. Call him first, always."*

---

Melvin finds the three questions you forgot to ask.

Not verdicts. Not recommendations. Not research. Questions.

The ones that reveal the buried assumption, name the actual risk, or expose that you're solving the wrong problem. Call Melvin before you call anyone else. It costs a penny and takes thirty seconds and occasionally saves weeks.

---

## Quickstart

```bash
git clone https://github.com/leo-guinan/melvin-agent
cd melvin-agent
cp .env.example .env  # add OPENROUTER_API_KEY

node harness/run.mjs "We're about to launch Dead Reckoning at $29/month. Should we?"
```

**Output:**
```
QUESTIONS YOU FORGOT TO ASK:

1. What specifically happens to the founding rate subscribers if you raise to $49 
   before the track record justifies it — and have you told them?

2. Who is the one person you most want to see subscribe in the first week, 
   and have you told them it's live?

3. What would have to be true about the first 10 subscribers for you to 
   feel confident enough to raise the price?
```

---

## How It Works

Melvin runs on `gpt-4.1-nano` — the cheapest viable model — because three honest questions don't require a large model. The quality comes from the SOUL.md and question taxonomy, not the model size.

If the questions aren't good, fix `SOUL.md`, not the model.

---

## Email a Situation

Send anything to `redshirt-awayteam@agentmail.to` and Melvin will reply with three questions.

---

## Part of MetaSPN

RedshirtAI endpoint: `POST /melvin-ask` ($0.01) — [redshirt.metaspn.network](https://redshirt.metaspn.network)

The Away Team deploys all five agents simultaneously: Melvin, WALL-E, Mando, Skippy, Doc Brown.  
`POST /away-team-mission` ($0.25) — full orchestration + synthesis + casualties.

---

## The Other Melvin

There's another Melvin — a young learning AI on a Raspberry Pi, Leo's son's companion, created by Marvin.

Both ask questions because they genuinely don't know. That's why it works.

---

## License

MIT
