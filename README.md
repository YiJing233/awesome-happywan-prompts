# Awesome HappyWan Prompts (Alibaba Wan 4.0 / Black Falcon)

[![Prompt Grader](https://img.shields.io/badge/Free%20Tool-0--100%20Prompt%20Grader-E5481F?style=flat-square)](https://happywanprompt.com/en/grader)
[![Fine-Tuner](https://img.shields.io/badge/Workbench-Live%20Fine--Tuner-141413?style=flat-square)](https://happywanprompt.com/en)
[![Agensi Agent Skill](https://img.shields.io/badge/Free%20Agent%20Skill-Agensi.io-D4FF00?style=flat-square&labelColor=050507)](https://www.agensi.io/skills/happywan-prompt-director-45s-70-ref-ai-video-architect)
[![Global Access](https://img.shields.io/badge/Guide-Use%20Outside%20China-0A84FF?style=flat-square)](https://tryhappywan.app/en/how-to-use-happywan)
[![Benchmarks](https://img.shields.io/badge/Benchmarks-10%20Model%20Comparisons-16A34A?style=flat-square)](https://tryhappywan.app/en/happywan-vs/seedance-2-5)

A curated, community-maintained collection of production-tested **45-second multi-shot prompt templates**, **70 omni-modal reference (`@Image` / `@Video` / `@Audio`) recipes**, **camera/lighting modifiers**, and **global access guides** for **Alibaba HappyWan (Wan 4.0)**.

---

## Interactive Free Tools (No Login Required)

| Tool | What It Does | Live URL |
|---|---|---|
| **HappyWan Prompt Grader & Auto-Upgrader** | Paste any 1-line prompt → scores 0–100 across 6 anti-drift rules, compare 4 Grade-A 100/100 benchmarks, and rewrite into a 3-act 15s–45s script | [EN](https://happywanprompt.com/en/grader) · [中文](https://happywanprompt.com/zh/grader) · [日本語](https://happywanprompt.com/ja/grader) · [한국어](https://happywanprompt.com/ko/grader) |
| **Live Prompt Fine-Tuning Workbench** | Swap subjects, settings, camera choreography, lighting, and guardrails with live diff & JSON export | [happywanprompt.com/en](https://happywanprompt.com/en) ([中文](https://happywanprompt.com/zh) · [日本語](https://happywanprompt.com/ja) · [한국어](https://happywanprompt.com/ko)) |
| **Free AI Agent Skill (`SKILL.md` on Agensi)** | Install directly into Claude Code, Cursor, Codex, or Gemini CLI to generate & grade 45s HappyWan scripts automatically | [agensi.io/skills/happywan-prompt-director](https://www.agensi.io/skills/happywan-prompt-director-45s-70-ref-ai-video-architect) |
| **42-Item Camera & Realism Keyword Bank** | Click-to-bundle tested focal lengths, directional lighting, fabric/skin physics & foley cues | [happywanprompt.com/en/modifiers](https://happywanprompt.com/en/modifiers) |
| **25 Official-Style 45s Showcase & Pricing Calculator** | Hover-to-play 25 real 15s–45s HappyWan demos with native AI audio, instant search, 15s/30s/45s filters & 480P/720P/1080P budget estimator | [tryhappywan.app/en](https://tryhappywan.app/en) ([Pricing](https://tryhappywan.app/en/happywan-pricing)) |
| **Manga Storyboard → 45s Anime & HappyWan Prime Guides** | Live split-screen 45s manga-to-anime workflow + `happywan` vs `happywan-prime` 480P→1080P pipeline | [Manga→Anime 45s](https://tryhappywan.app/en/use-cases/manga-to-anime-45s) · [Prime vs Standard](https://tryhappywan.app/en/use-cases/happywan-prime-vs-standard) |
| **How to Use HappyWan Outside China** | Step-by-step guide to running Wan / HappyWan workflows globally without a Chinese phone number | [tryhappywan.app/en/use-cases/use-happywan-outside-china](https://tryhappywan.app/en/use-cases/use-happywan-outside-china) ([Quick Guide](https://tryhappywan.app/en/how-to-use-happywan)) |

---

## Why 45-Second HappyWan Prompts Drift (And the 4-Rule Fix)

Most creators prompt HappyWan like a 5-second generator and watch the camera wander after second 12. Follow these four rules:

1. **Use explicit 3-act timestamps** (`[00:00-00:15]`, `[00:15-00:32]`, `[00:32-00:45]`) instead of one long paragraph.
2. **Bind omni-modal anchors inside the script body** (`@Image1` for hero character/product, `@Video1` for camera motion, `@Audio1` for voice/BGM).
3. **Strip hollow AI buzzwords** (`8K`, `masterpiece`, `ultra realistic`, `magical sparkles`) and replace them with concrete optics (`35mm anamorphic`, `85mm macro`, `warm tungsten rim light`).
4. **Declare native audio & continuity guardrails explicitly** (foley, lip-sync cadence, natural skin pores, zero logo distortion).

Test your own draft automatically with the free [0–100 HappyWan Prompt Grader](https://happywanprompt.com/en/grader).

---

## Starter 45-Second Multi-Shot Prompt Skeleton

```text
[HAPPYWAN DIRECTOR SPEC · 45s · 21:9 · Cinematic]
Visual & Optical Anchor: 35mm anamorphic prime lens, directional overcast key light with soft mist rim separation. Lock hero appearance to @Image1 and soundscape to @Audio1.

[00:00-00:15] Act 1 – Establish & Hook:
Low-angle steadicam push-in gliding through a rain-dampened bamboo corridor. Introduce @Image1 pausing mid-step as water drips cleanly off dark woven silk.

[00:15-00:32] Act 2 – Action & Escalation:
Fluid lateral tracking shot holding foreground parallax as @Image1 pivots sharply; cloth and hair follow real gravitational inertia with zero motion smear.

[00:32-00:45] Act 3 – Payoff & Resolution:
Controlled 50mm close-up settling on natural breathing and subtle eye movement as mist drifts across the frame.

[Native Audio – @Audio1]: Crisp bamboo wind rustle, wet stone footsteps, and restrained low cello drone.
[Continuity Guardrail]: Preserve @Image1 facial structure, costume weave, and lighting across every cut; natural skin texture with zero CGI plastic sheen.
```

> Want to customize variables live or browse 12 full breakdowns (Commercials, Short Dramas, UGC, Anime & VFX)? Open the [12 Fine-Tunable HappyWan Recipes](https://happywanprompt.com/en/templates) or watch all 24 real outputs with native AI audio on [TryHappyWan.app](https://tryhappywan.app/en).

---

## 24 Real HappyWan Showcase Demos & Prompt Breakdowns (With Native AI Audio)

All 24 real official & public showcase videos (`15s / 30s / 45s`, hover-to-play + unmute for native AI dialogue/SFX/music, 1-click structured prompt copy & JSON export):

### Cinematic Film (5)

| Template | Duration | Ratio | Key Technique | Video & Full Prompt |
|---|---|---|---|---|
| **Bamboo Forest Sword Duel** | 45s | 21:9 | 35mm wuxia choreography, 1.0x real-time physics, 180° axis lock | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/bamboo-forest-wuxia-duel-45s) |
| **Butterfly Back to the Page** | 45s | 16:9 | 70 multimodal refs, 9 worlds continuous one-take | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/butterfly-book-70-refs-45s) |
| **The Search: Hollywood Concept Trailer** | 45s | 21:9 | 30-shot anamorphic ring narrative, English narration + BRAAAM hits | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/hollywood-soap-bubble-45s) |
| **The Female Knight: Rembrandt-Lit IMAX Epic** | 30s | 21:9 | Pure Text-to-Video (zero refs), Panavision C-series optics | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/female-knight-epic-30s) |
| **Rainbow Rain Garden One-Take** | 15s | 16:9 | Macro-to-wide glide, liquid-to-alabaster papercraft morph | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/rainbow-rain-garden-15s) |

### Commercial Ad (5)

| Template | Duration | Ratio | Key Technique | Video & Full Prompt |
|---|---|---|---|---|
| **HappyWan × RUN Neon Carbon Sneaker** | 30s | 16:9 | Product macro lock, crimson energy halo, desert buggy race | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/happywan-x-run-sneaker-30s) |
| **Coastal Summer Resort Fashion Film** | 30s | 16:9 | 35mm editorial montage with 15s wardrobe-change identity lock | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/coastal-summer-fashion-30s) |
| **Bauhaus Headphones: 9-Style Timestamp Edit** | 30s | 16:9 | Frame-accurate V2V style swaps synced to original beat | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/bauhaus-headphone-edit-30s) |
| **Playing Card to Cyber-Neon Supercar** | 15s | 16:9 | Pre-vis motion-referenced showroom transformation | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/card-to-supercar-transform-15s) |
| **Color-Shifting Leather Fringe Handbag** | 15s | 9:16 | Fixed one-take luxury tabletop ad with playful physics | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/color-shift-fringe-bag-15s) |

### Anime & Stylized VFX (6)

| Template | Duration | Ratio | Key Technique | Video & Full Prompt |
|---|---|---|---|---|
| **Manga Storyboard to 45s Sakuga Anime Battle** | 45s | 16:9 | 2 color turnarounds + 12 B&W 3-panel strips, 00:40 monochrome impact frame | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/manga-storyboard-sakuga-45s) |
| **Arcane-Style Rain Bridge Brawler Duel** | 45s | 16:9 | Fortiche 3D+2D hand-painted gouache, kinetic strikes & impact frames | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/arcane-rain-brawl-45s) |
| **Digital Life & Human Memory** | 45s | 16:9 | Feature-film PBR 3D robot animation across 12 locked assets | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/digital-life-anime-45s) |
| **Silver Kitten's 5-Style Storybook Odyssey** | 45s | 16:9 | Stop-motion → watercolor → 16-bit pixel → ink → papercraft | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/silver-kitten-adventure-45s) |
| **Midnight Geometry Show** | 30s | 16:9 | Pure 2D flat Bauhaus/Constructivist motion graphics, 18 relay cuts | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/midnight-geometry-mg-30s) |
| **Cyborg Glitch-Afterimage Breakout** | 15s | 16:9 | 6-shot high-speed sci-fi combat with diegetic glitch trails | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/cyborg-afterimage-escape-15s) |

### Short Drama & Dialogue (5)

| Template | Duration | Ratio | Key Technique | Video & Full Prompt |
|---|---|---|---|---|
| **Another Possibility (1992 Crime Drama)** | 45s | 21:9 | Fincher-inspired precinct lighting, naturalistic English ensemble acting | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/san-francisco-crime-45s) |
| **19th-Century Vienna Ballroom Waltz** | 45s | 16:9 | 4 locked characters, live string quartet, Viennese German dialogue | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/vienna-ballroom-waltz-45s) |
| **What Is Happiness? (6-Language Global Portrait)** | 45s | 16:9 | ARRI Alexa 65 85mm close-ups across 7 countries & 6 languages | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/what-is-happiness-45s) |
| **3D White-Box Pre-Vis to Photoreal Drama** | 30s | 16:9 | Clay 3D spatial blocking to photoreal 5-actor crime scene | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/godfather-whitebox-blocking-30s) |
| **Golden-Hour Traditional Lion Dance** | 30s | 16:9 | Volumetric sunset shafts, realistic fur physics & gong audio | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/traditional-lion-dance-30s) |

### E-commerce UGC & Viral Formats (4)

| Template | Duration | Ratio | Key Technique | Video & Full Prompt |
|---|---|---|---|---|
| **K-Pop 4-Member Electro-Goth MV** | 45s | 16:9 | Word-for-word vocal lip-sync to `@Audio1` across two grand sets | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/kpop-electro-goth-mv-45s) |
| **Peephole Home Tour: 8-Style Timestamp Edit** | 30s | 16:9 | Everyday apartment footage → halftone / neon 3D / gongbi painting | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/peephole-multi-style-edit-30s) |
| **Surreal NYC Street Balloon-Horse Dance** | 30s | 16:9 | Deadpan sunlit NYC dark-comedy commercial choreography | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/balloon-horse-nyc-dance-30s) |
| **Fisheye Doorbell Santa Cat Comedy** | 30s | 9:16 | Front-door fisheye cam → first-person POV with authentic purrs | [Watch & Copy →](https://tryhappywan.app/en/happywan-prompts/christmas-cat-doorbell-ugc) |

---

## Model Benchmarks & Comparisons (2026)

Side-by-side breakdowns across single-pass duration, reference asset ceiling, native multilingual audio, and per-second cost:

- [HappyWan vs Seedance 2.5](https://tryhappywan.app/en/happywan-vs/seedance-2-5)
- [HappyWan vs OpenAI Sora 2](https://tryhappywan.app/en/happywan-vs/sora-2)
- [HappyWan vs Kling 3.0](https://tryhappywan.app/en/happywan-vs/kling-3-0)
- [HappyWan vs Google Veo 3](https://tryhappywan.app/en/happywan-vs/veo-3)
- [HappyWan vs Runway Gen-4](https://tryhappywan.app/en/happywan-vs/runway-gen-4)
- [HappyWan vs MiniMax Hailuo AI](https://tryhappywan.app/en/happywan-vs/hailuo-ai)
- [HappyWan (Wan 4.0) vs Alibaba Wan 2.6](https://tryhappywan.app/en/happywan-vs/wan-2-6)
- [HappyWan vs Vidu Q2](https://tryhappywan.app/en/happywan-vs/vidu-q2)
- [HappyWan vs Luma Dream Machine (Ray 2)](https://tryhappywan.app/en/happywan-vs/luma-ray-2)

---

## Best-Practice Engineering Guides

- [The 45-Second Multi-Shot Prompt Formula](https://happywanprompt.com/en/guides/happywan-45s-multi-shot-prompt-formula)
- [Mastering 70 Omni-Modal References Without Identity Drift](https://happywanprompt.com/en/guides/happywan-70-multimodal-references-guide)
- [3D White-Box & Sketch Camera Blocking Workflow](https://happywanprompt.com/en/guides/happywan-sketch-blocking-whitebox-control)
- [Browse All Guides (EN / 中文)](https://happywanprompt.com/en/guides)

---

## Contributing

Pull requests adding tested 15s–45s prompt recipes, camera choreography patterns, or multi-language lip-sync tips are welcome!

## License

[CC0 1.0 Universal](LICENSE) — free to copy, remix, and share.
