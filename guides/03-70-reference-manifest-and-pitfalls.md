# Guide 03 · 70-Reference Manifest Rules, Mode Pitfalls & Credit-Saving Pipeline

HappyWan supports up to **70 multimodal reference assets in a single call** (**50 images + 10 videos + 10 audio files**). Used properly, it locks multi-character films and complex product shoots; used carelessly, it causes style contamination, HTTP 400 API errors, or wasted render credits.

---

## 1. The "Positive + Negative" Reference Manifest

Never dump 10 images into the reference tray and hope HappyWan guesses what each image is for. Always write a **two-part manifest** stating both what each asset **owns** and what the model must **ignore**:

```text
[Reference Manifest]
- @Image1: Owns protagonist face, age, hair, and navy wool blazer. IGNORE original flat studio white background.
- @Image2: Owns matte titanium sneaker silhouette, sole tread, and side logo. IGNORE original studio shadows.
- @Image3: Owns dusk mountain highway color palette and wet asphalt reflections ONLY. IGNORE the sedan in @Image3.
- @Video1: Owns handheld 35mm camera tracking rhythm and shake amplitude ONLY. IGNORE original subjects and daytime lighting.
- @Audio1: Owns rhythmic synth bassline and footstep tempo.
```

### Style-Clash Warning
Do **not** mix conflicting rendering mediums in the same reference tray unless you explicitly script a timestamped style-transition (e.g., do not feed a photoreal portrait + a neon cyberpunk illustration + a flat watercolor background for a single realistic shot).

---

## 2. The 4 HappyWan Modes & Hard Mutual-Exclusion Pitfalls

HappyWan exposes four distinct operational modes (across DashScope API, Higgsfield, and third-party wrappers). Mixing incompatible inputs is the most common cause of failed jobs:

| Mode | Supported Inputs | Best Used For | Hard Mutual-Exclusion Pitfall |
|---|---|---|---|
| **References Mode** | Up to 50 images + 10 videos + 10 audio | Multi-shot 15s–45s narrative, product ads, manga-to-anime, MV lip-sync | **NEVER mix** `reference_*` arrays with `first_frame_url` / `last_frame_url` in the same request. |
| **Frames Mode** | `first_frame_url`, `last_frame_url` (or both) | Exact A→B transition bridges between two keyframes | Cannot attach omni-modal `reference_*` arrays simultaneously. |
| **Edit Mode (`edit`)** | Source video + targeted modification prompt (+ optional ref) | Swapping wardrobe, lighting, product label, or V2V style at exact timestamps | Consumes **more credits/compute** than fresh generation; only edit a structurally solid base clip. |
| **Extend Mode (`extend`)** | **1–10 source videos ONLY** | Seamless continuation starting from the closing frame of a clip | Do **not** attach extra reference images or audio files in pure Extend calls. |

---

## 3. The 480P → 1080P Credit-Saving Production Pipeline

Going straight to `1080P · 45s` on draft #1 burns budget fast when you are still tuning camera timing or reference bindings. Use the 3-stage pipeline:

1. **Stage 1 — Fast Blocking (`480P` · `10s–15s` · `happywan-prime`)**
   - Verify character identity lock, prop routing, and camera pace at minimal cost and fastest queue speed.
   - Check your prompt with the free [0–100 HappyWan Prompt Grader](https://happywanprompt.com/en/grader) before burning the first render.
2. **Stage 2 — Master Production Render (`1080P` · `30s–45s` · `happywan` or `happywan-prime`)**
   - Once the manifest and shot structure hold cleanly in Stage 1, scale up to full duration and `1080P` with native audio enabled.
   - Compare tier latency vs. cost in the [HappyWan Prime vs Standard Guide](https://tryhappywan.app/en/use-cases/happywan-prime-vs-standard) and estimate total spend in the [HappyWan Pricing Calculator](https://tryhappywan.app/en/happywan-pricing).
3. **Stage 3 — Surgical Fix & Final Polish (`Edit` → Upscale / FPS Boost)**
   - Fix any 3-second flaw via timestamped `Edit` rather than re-rendering 45 seconds.
   - Run downstream upscaling / FPS interpolation **only once at the very end** on the approved master cut.

---

## 4. Quick Pre-Flight Checklist Before Clicking Generate

- [ ] Every uploaded `@Image` / `@Video` / `@Audio` is explicitly referenced in the prompt body.
- [ ] Not mixing `first_frame_url` / `last_frame_url` with `reference_*` slots.
- [ ] All reference assets share a compatible visual medium (unless scripting an explicit multi-style transition).
- [ ] First prototype test is set to `480P` + shorter duration before locking the final `1080P · 45s` pass.
