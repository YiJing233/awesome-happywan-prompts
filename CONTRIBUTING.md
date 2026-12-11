# Contributing to Awesome HappyWan Prompts

Contributions are welcome! High-signal field notes, newly discovered pitfalls, API parameter quirks, and tested 15s–45s prompt templates help everyone get cleaner outputs with fewer wasted renders.

## What Makes a Great PR

1. **Tested Best Practices (`guides/`)**
   - Concrete cause → symptom → fix (e.g., lip-sync cadence rules, dialect triggers, `Edit` / `Extend` edge cases, new Wan 4.x model tier findings).
   - Include a clear **Bad vs. Good** prompt example whenever possible.
2. **Production Prompt Templates (`prompts/<slug>.md`)**
   - Must follow structured timestamps (`[00:00-00:15]`, etc.) and explicit `@Image` / `@Video` / `@Audio` bindings where applicable.
   - Include concrete camera optics, lighting, native audio cues (`「」` / `{}`), and continuity guardrails.
   - Avoid hollow buzzword padding (`8K`, `masterpiece`, `ultra realistic`).
   - Run your draft through the free [0–100 HappyWan Prompt Grader](https://happywanprompt.com/en/grader) and aim for **≥ 85/100**.

## Prompt Template Format

Create a new file in `prompts/<descriptive-slug>.md`:

```markdown
# <Title> (<Duration>s <Category>)

> <One-sentence summary of what the workflow achieves>

- **Category:** Cinematic Film | Commercial Ad | Anime | Short Drama | E-commerce UGC
- **Duration / Ratio / Resolution:** `45s` · `16:9` · `1080P`
- **Mode:** `r2v` | `t2v` | `edit` | `extend`
- **Native Audio:** Yes (<Language / SFX>)

## Reference Asset Manifest

| Slot | Type | Role / Lock |
|---|---|---|
| `@Image1` | image | Owns protagonist face & wardrobe; ignore original background |

## Copy-Paste Multi-Shot Prompt

```text
[HAPPYWAN DIRECTOR SPEC ...]
```

## Director Notes & Anti-Drift Tips
- <What broke in early tests and how you fixed it>
```

## License

By contributing, you agree that your submissions are released under [CC0 1.0 Universal](LICENSE).
