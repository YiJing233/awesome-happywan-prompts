# Guide 01 · Native Audio, Dialogue & On-Screen Text Syntax

HappyWan (Alibaba Wan 4.0) generates **synchronized voice, dialect, foley SFX, ambient beds, and background music in the same single pass** as the 45-second video. Most audio drift and garbled lip-sync happens because creators write prose descriptions instead of using explicit audio markers and respecting speech-rate limits.

---

## 1. The 4 Native Audio & Text Markers

Use distinct delimiters so the audio head separates spoken lines, sound effects, non-verbal vocalizations, and rendered text cleanly:

| Marker | Purpose | Concrete Example |
|---|---|---|
| `「 ... 」` | **Spoken dialogue / voiceover** (specify speaker, language/dialect, and emotional tone right before the brackets) | `@Image1 whispers in tired Cantonese: 「今晚终于赶上了。」` |
| `{ ... }` | **Foley & environmental SFX** (place directly at the action timestamp where the sound hits) | `{wet leather footsteps on cobblestones}` · `{espresso steam hiss}` |
| `「< ... >」` | **Non-verbal vocalizations** (breaths, sighs, laughs, gasps) | `@Image1 exhales sharply 「<heavy breath>」 before drawing the blade.` |
| `" ... "` | **Rendered on-screen text / signage / subtitles** (keep short and high-contrast) | `A neon rooftop sign flickers with crisp text "NIGHT MARKET".` |

---

## 2. The Speech-Rate Red Line (Preventing Lip-Sync Melt)

Over-stuffing dialogue into a 5-second beat forces HappyWan to speed-talk, swallow syllables, or blur teeth and lips.

- **English ceiling:** **≤ 4–5 words per second** (e.g., max 20–24 words inside a 5-second shot).
- **Chinese / Japanese / Korean ceiling:** **≤ 8–10 characters per second**.
- **Rule of thumb:** Leave **0.5–1.0s of breathing room** before and after a hard cut so speech does not clip across camera switches.

### Bad vs. Good Dialogue Prompting

```text
❌ BAD (crammed, no speaker lock, no cadence):
The detective talks fast about how he solved the 1992 murder case while walking through the rain and looking at the suspect who denies everything angrily.

✅ GOOD (locked speaker, exact time window, paced words, layered SFX):
[00:12-00:20] Medium close-up on @Image1 under flickering fluorescent precinct light.
{distant muffled siren and steady rain against glass}
00:13-00:17 @Image1 speaks in a calm, gravelly English tone: 「You signed the ledger at midnight.」
00:17.5-00:19.5 @Image2 scoffs 「<short dry laugh>」 and replies tightly: 「Prove it.」
```

---

## 3. Syncing Visual Cuts to `@Audio1` (Music Videos & Commercials)

HappyWan accepts up to **10 reference audio tracks** (`@Audio1`–`@Audio10`). When cutting an MV or ad to a supplied track:

1. **Declare beat-aligned edit points explicitly** (e.g., `Hard cut on every snare hit at 00:04, 00:08, 00:12, and 00:16 synced to @Audio1`).
2. **State whether `@Audio1` owns vocals, rhythm, or both:**
   - `@Audio1 owns the lead vocal and 128 BPM synth beat; lock @Image1–@Image4 lip-sync strictly to the vocal stem.`
   - Or for dialogue over BGM: `@Audio1 supplies soft background cello only at -18dB; keep spoken dialogue clear in the foreground.`
3. **Avoid conflicting acoustic descriptions:** If `@Audio1` is an upbeat electronic track, do not also ask for `dead silence` or `solemn solo violin` in the prompt body.

---

## 4. Multilingual & Dialect Tips

- HappyWan handles **English, Mandarin, Cantonese, Sichuanese, Japanese, Korean, German, French, and Spanish** natively.
- Always state the **accent/language + vocal register** explicitly (e.g., `warm Viennese German baritone`, `energetic Tokyo shonen anime male voice`, `quiet Mandarin voiceover with subtle room reverb`).
- For multi-speaker scenes (like a 45s dinner table or courtroom drama), bind **one voice identity per `@Image` tag** in the opening manifest so voices do not swap mid-scene.

---

## Next Step
- Check your own audio & continuity cues automatically with the free [HappyWan 0–100 Prompt Grader](https://happywanprompt.com/en/grader).
- Listen to 25 real HappyWan clips with native AI audio on [TryHappyWan.app](https://tryhappywan.app/en).
