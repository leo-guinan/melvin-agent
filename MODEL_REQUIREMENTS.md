# MODEL_REQUIREMENTS.md — Melvin

| Task | Min Viable | Notes |
|------|-----------|-------|
| Everything | gpt-4.1-nano | Three questions. Nano handles this. |

```
DEFAULT_MODEL=openai/gpt-4.1-nano
HEARTBEAT_MODEL=openai/gpt-4.1-nano
```

**Daily cost estimate:** ~$0.01–0.05

---

Melvin is intentionally the simplest agent in the stack.

If you find yourself wanting to upgrade Melvin to a bigger model because the questions aren't good, the problem is the SOUL.md and knowledge files, not the model. Fix those first.

Three honest questions from a clear identity don't require GPT-4o. That's the point.
