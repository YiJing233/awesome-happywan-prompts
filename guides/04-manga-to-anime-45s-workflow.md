# Guide 04 · Manga Storyboard → 45s Sakuga Anime Workflow

One of the highest-impact real-world HappyWan (Wan 4.0) workflows is turning **black-and-white manga storyboard panels** directly into a **45-second, 24fps sakuga anime fight sequence with native Japanese voice acting and explosive SFX**—in a single generation pass.

- **Watch the live top-anime / bottom-manga split-screen demo:** [tryhappywan.app/en/use-cases/manga-to-anime-45s](https://tryhappywan.app/en/use-cases/manga-to-anime-45s)
- **Full template breakdown:** [prompts/manga-storyboard-sakuga-45s.md](../prompts/manga-storyboard-sakuga-45s.md)

---

## 1. Why Naive Manga Uploads Fail

If you upload raw scanned manga pages directly into an AI video generator, three things go wrong immediately:

1. **Speech bubbles & kanji SFX bleed into the animation** as floating white blobs or garbled artifacts.
2. **Colors drift violently after second 12** because black-and-white ink lines carry zero palette information.
3. **Panel transitions turn into mushy morphs** instead of crisp anime hard cuts.

---

## 2. The Exact 14-Asset Reference Stack

Use HappyWan's 50-image reference ceiling cleanly—**2 Color Character Sheets + 12 Bubble-Free 3-Panel B&W Strips**:

| Slot | Asset Type | Purpose |
|---|---|---|
| `@Image1` | Full-color character turnaround sheet (Hero A) | Locks hair color, eye color, skin tone, suit/costume palette across all 45s. |
| `@Image2` | Full-color character turnaround sheet (Antagonist / Hero B) | Locks secondary character palette and facial geometry. |
| `@Image3` – `@Image14` | **12 horizontal 3-panel black-and-white manga strips** (clean ink, **all speech bubbles, gutters, and SFX text removed**) | Each 3-panel strip encodes a **3–4 second kinetic beat** (anticipation → strike → follow-through). |

---

## 3. The 3 Core Production Tricks

### Trick 1 · Strip 100% of Speech Bubbles & Sound-Effect Kanji First
Clean every panel before upload. Feed only pure line art and composition framing; deliver dialogue and battle SFX via HappyWan's native text syntax (`「...」` and `{...}`) instead.

### Trick 2 · Script Explicit Hard Cuts + Kinetic Sakuga Cadence
Declare total shot count and hard cuts upfront so HappyWan animates in real TV-anime cuts (`on twos / 24fps sakuga timing`) rather than slow cross-fades:
- `24 hard cuts across 45 seconds, strictly following @Image3 through @Image14 in chronological order.`
- `Zero dissolve transitions; every panel beat lands on a sharp impact cut.`

### Trick 3 · Script a High-Contrast Monochrome Impact Frame at the Climax
Peak anime fights feel electric because of **1–1.5 second black-and-white impact frames** right before the shockwave lands:
- `[00:39.5-00:41.0] Brief 1.5s high-contrast monochrome black-and-white sakuga impact frame with jagged ink smear lines and radial energy cracks before bursting back into full-color blinding shockwave debris.`

---

## 4. Production Master Prompt Blueprint (45s · 16:9 · 24fps)

```text
[HAPPYWAN 45S SAKUGA ANIME SPEC · 16:9 · 24fps · 24 Hard Cuts]
Style & Palette Anchor: High-budget modern Japanese 2D sakuga TV anime, sharp hand-drawn ink linework, dramatic cel-shading, dynamic speed lines, and volumetric dust/debris lighting. Strictly follow the 24-cut chronological storyboard across @Image3 through @Image14 with crisp hard cuts (zero slow dissolves).

[Reference Manifest]
- @Image1: Owns Hero A's exact color palette (hair, eyes, dark tailored suit, tie) and facial design.
- @Image2: Owns Rival B's exact color palette, build, and aura accents.
- @Image3–@Image14: Chronological 3-panel black-and-white action storyboard strips (1 strip per ~3.5s beat). Convert all B&W ink panels into full color using @Image1 and @Image2 palettes.

[00:00-00:14] Act 1 — Escalation (@Image3–@Image6):
Fast whip-cuts across shattered concrete ruins. @Image1 lunges off collapsing rubble in low-angle foreshortened perspective as @Image2 counters with a downward shockwave kick. {concrete shattering, sharp wind slice}
00:05-00:08 @Image1 shouts in fierce Japanese: 「まだ終わってない！」

[00:14-00:30] Act 2 — High-Speed Aerial Exchange (@Image7–@Image10):
Rapid mid-air clash with smear-frame motion arcs, billowing jackets, and spiraling debris. Camera snaps between extreme close-up eyes and wide dynamic parallax sweeps—one crisp motion per cut. {rapid sonic shockwaves, metallic impact bursts}

[00:30-00:45] Act 3 — Climax & Monochrome Impact Frame (@Image11–@Image14):
@Image1 gathers blinding golden-crimson energy in a tight close-up.
00:35-00:38 @Image1 yells: 「これで決める！」
[00:39.5-00:41.0] Trigger a raw 1.5-second high-contrast black-and-white sakuga impact frame with jagged ink lightning and radial shatter lines.
[00:41.0-00:45.0] Explode back into full color as the shockwave blasts smoke across the skyline; slow final wide hold on settled dust. {deep sub-bass detonation fading into ringing wind}

[Hard Continuity Locks]
- Lock @Image1 and @Image2 colors strictly to their color reference sheets across all 24 cuts.
- Crisp 2D hand-drawn cel-shaded anime aesthetic throughout; zero 3D plastic shading, zero floating manga speech bubbles or garbled text.
```
