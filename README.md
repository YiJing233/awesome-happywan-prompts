# Awesome HappyWan Prompts & Best Practices (Alibaba Wan 4.0 / Black Falcon)

**English** | [简体中文](README_ZH.md)

[![Prompt Grader](https://img.shields.io/badge/Free%20Tool-0--100%20Prompt%20Grader-E5481F?style=flat-square)](https://happywanprompt.com/en/grader)
[![25 Real Demos](https://img.shields.io/badge/Showcase-25%20Real%20Videos-0A84FF?style=flat-square)](https://tryhappywan.app/en)
[![Agensi Agent Skill](https://img.shields.io/badge/Free%20Agent%20Skill-Agensi.io-D4FF00?style=flat-square&labelColor=050507)](https://www.agensi.io/skills/happywan-prompt-director-45s-70-ref-ai-video-architect)
[![Machine Readable](https://img.shields.io/badge/JSON-prompts.json-16A34A?style=flat-square)](prompts.json)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-141413?style=flat-square)](LICENSE)

A field-tested open-source playbook and prompt library for **Alibaba HappyWan (Wan 4.0 / Black Falcon)**: **5 deep-dive best-practice guides** (audio/dialogue syntax, 45s prop routing, 70-reference manifests, mode pitfalls, API HTTP 400 debugging, and credit-saving workflows), **25 structured 15s–45s prompt breakdowns** (`prompts/*.md` + [`prompts.json`](prompts.json)), and free browser/agent tools.

<table>
  <tr>
    <td align="center" width="33%">
      <a href="guides/04-manga-to-anime-45s-workflow.md">
        <img src="assets/manga-storyboard-split-demo.jpg" alt="Manga Storyboard to 45s Sakuga Anime Split-Screen Demo" width="100%" />
      </a><br />
      <sub><a href="guides/04-manga-to-anime-45s-workflow.md"><b>Manga → 45s Sakuga Anime</b></a> · <a href="https://tryhappywan.app/en/use-cases/manga-to-anime-45s">Watch Live Split-Screen ↗</a></sub>
    </td>
    <td align="center" width="33%">
      <a href="prompts/bamboo-forest-wuxia-duel-45s.md">
        <img src="assets/bamboo-forest-wuxia-duel-45s.jpg" alt="Bamboo Forest 45s Wuxia Sword Duel" width="100%" />
      </a><br />
      <sub><a href="prompts/bamboo-forest-wuxia-duel-45s.md"><b>45s Wuxia Sword Duel</b></a> · <a href="https://tryhappywan.app/en/happywan-prompts/bamboo-forest-wuxia-duel-45s">Watch With Audio ↗</a></sub>
    </td>
    <td align="center" width="33%">
      <a href="prompts/arcane-rain-brawl-45s.md">
        <img src="assets/arcane-rain-brawl-45s.jpg" alt="Arcane-Style 45s Rain Bridge Brawler Duel" width="100%" />
      </a><br />
      <sub><a href="prompts/arcane-rain-brawl-45s.md"><b>45s Arcane Rain Duel</b></a> · <a href="https://tryhappywan.app/en/happywan-prompts/arcane-rain-brawl-45s">Watch With Audio ↗</a></sub>
    </td>
  </tr>
</table>

---

## Quick Navigation

- [Best-Practice Field Guides (`guides/`)](#best-practice-field-guides)
- [1-Minute Cheat Sheet (Audio Syntax · Mode Pitfalls · Credit-Saving Pipeline)](#1-minute-happywan-cheat-sheet)
- [Interactive Free Tools & AI Agent Skill](#interactive-free-tools-no-login-required)
- [25 Structured Prompts (`prompts/` & `prompts.json`)](#25-structured-happywan-prompts-with-native-ai-audio)
- [Model Benchmarks & Comparisons (2026)](#model-benchmarks--comparisons-2026)
- [Contributing](CONTRIBUTING.md)

---

## Best-Practice Field Guides

Real community-tested engineering notes covering what actually prevents drift, lip-sync melt, and wasted credits on 45-second renders:

| Guide | What You'll Learn |
|---|---|
| **[01 · Native Audio, Dialogue & On-Screen Text Syntax](guides/01-audio-and-dialogue-syntax.md)** | The 4 audio/text delimiters (`「」`, `{}`, `「<>」`, `""`), speech-rate red lines (**≤ 5 EN words/sec**, **≤ 10 CJK chars/sec**), multilingual/dialect locks, and `@Audio1` beat-sync cuts. |
| **[02 · 45s Consistency, Cut Timestamps & Prop Routing](guides/02-45s-consistency-and-prop-routing.md)** | 6-block director architecture, explicit hard-cut timestamps, **single-camera-move-per-shot** rule, **prop routing** to stop teleporting objects, and surgical Edit fixes. |
| **[03 · 70-Reference Manifests, Mode Pitfalls & Credit-Saving Pipeline](guides/03-70-reference-manifest-and-pitfalls.md)** | Positive + negative reference declarations (`owns` vs `ignore`), **4-mode mutual exclusion pitfalls** (`References` vs `Frames` vs `Edit` vs `Extend`), and the **480P → 1080P `happywan-prime`** workflow. |
| **[04 · Manga Storyboard → 45s Sakuga Anime Workflow](guides/04-manga-to-anime-45s-workflow.md)** | Exact 14-asset stack (2 color turnarounds + 12 bubble-free 3-panel B&W strips), 24 hard cuts, 00:40 monochrome impact frame, and copy-paste master prompt ([Web Prompt Guide ↗](https://happywanprompt.com/en/guides/happywan-anime-manga-prompt-guide)). |
| **[05 · API HTTP 400 Troubleshooting & Debugging Checklist](guides/05-api-error-400-and-troubleshooting.md)** | Fixes for the 6 most common DashScope / Higgsfield 400 errors (empty `[]` arrays, `Frames`+`References` clashes, 45s ref cap, workspace MaaS domain, non-direct media URLs). |

---

## 1-Minute HappyWan Cheat Sheet

### 1. Native Audio & Text Delimiters
| Syntax | Function | Example |
|---|---|---|
| `「 ... 」` | Spoken dialogue (keep **≤ 5 EN words/s** or **≤ 10 ZH/JA chars/s**) | `@Image1 whispers in Cantonese: 「今晚终于赶上了。」` |
| `{ ... }` | Foley & environmental SFX at the exact beat | `{wet leather footsteps}` · `{espresso steam hiss}` |
| `「< ... >」` | Non-verbal vocalizations (breaths, sighs, laughs) | `@Image1 exhales 「<sharp breath>」 before pivoting.` |
| `" ... "` | Rendered on-screen text / signage | `Neon rooftop sign reads "NIGHT MARKET".` |

### 2. Avoid the 4 Most Common Pitfalls
1. **Never mix `first_frame_url` / `last_frame_url` (`Frames`) with `reference_*` arrays (`References`)** in the same API/UI call—they are mutually exclusive modes.
2. **Pure `Extend` mode takes 1–10 source videos only**—do not attach extra images or audio tracks when extending a closing frame.
3. **Limit each timestamped shot to ONE primary camera move** and schedule **2–4 logical hard cuts** across 45s instead of forcing one static camera to hold for 45 seconds.
4. **Always prototype at `480P` · `10s–15s` (`happywan-prime`) first**; only scale to `1080P` · `45s` after references and timing lock cleanly, and fix small flaws with timestamped `Edit` rather than re-rolling the full clip.

---

## Interactive Free Tools (No Login Required)

| Tool | What It Does | Live URL |
|---|---|---|
| **HappyWan Prompt Grader & Auto-Upgrader** | Paste any draft prompt → scores 0–100 across 6 anti-drift rules, compare 4 Grade-A 100/100 benchmarks, and auto-rewrite into a 3-act 15s–45s script | [EN](https://happywanprompt.com/en/grader) · [中文](https://happywanprompt.com/zh/grader) · [日本語](https://happywanprompt.com/ja/grader) · [한국어](https://happywanprompt.com/ko/grader) |
| **Live Prompt Fine-Tuning Workbench** | Swap subjects, settings, camera choreography, lighting, and guardrails with live diff & JSON export | [happywanprompt.com/en](https://happywanprompt.com/en) ([中文](https://happywanprompt.com/zh) · [日本語](https://happywanprompt.com/ja) · [한국어](https://happywanprompt.com/ko)) |
| **AI Agent Skills (`SKILL.md` on Agensi)** | Install directly into Claude Code (Opus 5.6), Cursor, Codex, or Gemini CLI: 2 free multi-shot directors + 2 vertical paid packs (Manga→Anime & Vertical Short Drama) | [HappyWan v2.0 (Free)](https://www.agensi.io/skills/happywan-prompt-director-45s-70-ref-ai-video-architect) · [Seedance 2.5/2.6 v2.0 (Free)](https://www.agensi.io/skills/seedance-2-5-2-6-prompt-director-4k-multi-shot-architect) · [Manga→Anime 45s ($2)](https://www.agensi.io/skills/manga-to-anime-45s-director-storyboard-impact-frames) · [Short Drama & Dialogue 45s ($3)](https://www.agensi.io/skills/short-drama-dialogue-45s-director-vertical-ai-cinema) |
| **42-Item Camera & Realism Keyword Bank** | Click-to-bundle tested focal lengths, directional lighting, fabric/skin physics & foley cues | [happywanprompt.com/en/modifiers](https://happywanprompt.com/en/modifiers) |
| **25 Real 45s Showcase & Pricing Calculator** | Hover-to-play 25 real 15s–45s HappyWan demos with native AI audio, instant search, 15s/30s/45s filters & 480P/720P/1080P budget estimator | [tryhappywan.app/en](https://tryhappywan.app/en) ([Pricing](https://tryhappywan.app/en/happywan-pricing)) |
| **Workflow Blueprints & Global Access** | Live split-screen Manga→Anime 45s, `happywan-prime` vs standard, and running HappyWan outside China without a Chinese phone number | [Manga→Anime](https://tryhappywan.app/en/use-cases/manga-to-anime-45s) · [Prime vs Standard](https://tryhappywan.app/en/use-cases/happywan-prime-vs-standard) · [Outside China](https://tryhappywan.app/en/use-cases/use-happywan-outside-china) |

---

## 25 Structured HappyWan Prompts (With Native AI Audio)

Every template below is stored directly in this repository as a copy-paste Markdown file under [`prompts/`](prompts/) and bundled for scripts/agents in [`prompts.json`](prompts.json), with live hover-to-play video + native AI audio previews on [TryHappyWan.app](https://tryhappywan.app/en).

### Cinematic Film (5)

| Template | Specs | Key Technique | Repo Prompt | Live Video |
|---|---|---|---|---|
| **Bamboo Forest Sword Duel** | `45s` · `21:9` | 35mm wuxia choreography, 1.0x real-time physics, 180° axis lock | [Markdown](prompts/bamboo-forest-wuxia-duel-45s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/bamboo-forest-wuxia-duel-45s) |
| **Butterfly Back to the Page** | `45s` · `16:9` | 70 multimodal refs, 9 worlds continuous one-take | [Markdown](prompts/butterfly-book-70-refs-45s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/butterfly-book-70-refs-45s) |
| **The Search: Hollywood Concept Trailer** | `45s` · `21:9` | 30-shot anamorphic ring narrative, English narration + BRAAAM hits | [Markdown](prompts/hollywood-soap-bubble-45s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/hollywood-soap-bubble-45s) |
| **The Female Knight: Rembrandt-Lit IMAX Epic** | `30s` · `21:9` | Pure Text-to-Video (zero refs), Panavision C-series optics | [Markdown](prompts/female-knight-epic-30s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/female-knight-epic-30s) |
| **Rainbow Rain Garden One-Take** | `15s` · `16:9` | Macro-to-wide glide, liquid-to-alabaster papercraft morph | [Markdown](prompts/rainbow-rain-garden-15s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/rainbow-rain-garden-15s) |

### Commercial Ad (5)

| Template | Specs | Key Technique | Repo Prompt | Live Video |
|---|---|---|---|---|
| **HappyWan × RUN Neon Carbon Sneaker** | `30s` · `16:9` | Product macro lock, crimson energy halo, desert buggy race | [Markdown](prompts/happywan-x-run-sneaker-30s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/happywan-x-run-sneaker-30s) |
| **Coastal Summer Resort Fashion Film** | `30s` · `16:9` | 35mm editorial montage with 15s wardrobe-change identity lock | [Markdown](prompts/coastal-summer-fashion-30s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/coastal-summer-fashion-30s) |
| **Bauhaus Headphones: 9-Style Timestamp Edit** | `30s` · `16:9` | Frame-accurate V2V style swaps synced to original beat | [Markdown](prompts/bauhaus-headphone-edit-30s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/bauhaus-headphone-edit-30s) |
| **Playing Card to Cyber-Neon Supercar** | `15s` · `16:9` | Pre-vis motion-referenced showroom transformation | [Markdown](prompts/card-to-supercar-transform-15s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/card-to-supercar-transform-15s) |
| **Color-Shifting Leather Fringe Handbag** | `15s` · `9:16` | Fixed one-take luxury tabletop ad with playful physics | [Markdown](prompts/color-shift-fringe-bag-15s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/color-shift-fringe-bag-15s) |

### Anime & Stylized VFX (6)

| Template | Specs | Key Technique | Repo Prompt | Live Video |
|---|---|---|---|---|
| **Manga Storyboard to 45s Sakuga Anime Battle** | `45s` · `16:9` | 2 color turnarounds + 12 B&W 3-panel strips, 00:40 impact frame | [Markdown](prompts/manga-storyboard-sakuga-45s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/manga-storyboard-sakuga-45s) |
| **Arcane-Style Rain Bridge Brawler Duel** | `45s` · `16:9` | Fortiche 3D+2D hand-painted gouache, kinetic strikes & impact frames | [Markdown](prompts/arcane-rain-brawl-45s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/arcane-rain-brawl-45s) |
| **Digital Life & Human Memory** | `45s` · `16:9` | Feature-film PBR 3D robot animation across 12 locked assets | [Markdown](prompts/digital-life-anime-45s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/digital-life-anime-45s) |
| **Silver Kitten's 5-Style Storybook Odyssey** | `45s` · `16:9` | Stop-motion → watercolor → 16-bit pixel → ink → papercraft | [Markdown](prompts/silver-kitten-adventure-45s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/silver-kitten-adventure-45s) |
| **Midnight Geometry Show** | `30s` · `16:9` | Pure 2D flat Bauhaus/Constructivist motion graphics, 18 relay cuts | [Markdown](prompts/midnight-geometry-mg-30s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/midnight-geometry-mg-30s) |
| **Cyborg Glitch-Afterimage Breakout** | `15s` · `16:9` | 6-shot high-speed sci-fi combat with diegetic glitch trails | [Markdown](prompts/cyborg-afterimage-escape-15s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/cyborg-afterimage-escape-15s) |

### Short Drama & Dialogue (5)

| Template | Specs | Key Technique | Repo Prompt | Live Video |
|---|---|---|---|---|
| **Another Possibility (1992 Crime Drama)** | `45s` · `21:9` | Fincher-inspired precinct lighting, naturalistic English ensemble acting | [Markdown](prompts/san-francisco-crime-45s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/san-francisco-crime-45s) |
| **19th-Century Vienna Ballroom Waltz** | `45s` · `16:9` | 4 locked characters, live string quartet, Viennese German dialogue | [Markdown](prompts/vienna-ballroom-waltz-45s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/vienna-ballroom-waltz-45s) |
| **What Is Happiness? (6-Language Global Portrait)** | `45s` · `16:9` | ARRI Alexa 65 85mm close-ups across 7 countries & 6 languages | [Markdown](prompts/what-is-happiness-45s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/what-is-happiness-45s) |
| **3D White-Box Pre-Vis to Photoreal Drama** | `30s` · `16:9` | Clay 3D spatial blocking to photoreal 5-actor crime scene | [Markdown](prompts/godfather-whitebox-blocking-30s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/godfather-whitebox-blocking-30s) |
| **Golden-Hour Traditional Lion Dance** | `30s` · `16:9` | Volumetric sunset shafts, realistic fur physics & gong audio | [Markdown](prompts/traditional-lion-dance-30s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/traditional-lion-dance-30s) |

### E-commerce UGC & Viral Formats (4)

| Template | Specs | Key Technique | Repo Prompt | Live Video |
|---|---|---|---|---|
| **K-Pop 4-Member Electro-Goth MV** | `45s` · `16:9` | Word-for-word vocal lip-sync to `@Audio1` across two grand sets | [Markdown](prompts/kpop-electro-goth-mv-45s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/kpop-electro-goth-mv-45s) |
| **Peephole Home Tour: 8-Style Timestamp Edit** | `30s` · `16:9` | Everyday apartment footage → halftone / neon 3D / gongbi painting | [Markdown](prompts/peephole-multi-style-edit-30s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/peephole-multi-style-edit-30s) |
| **Surreal NYC Street Balloon-Horse Dance** | `30s` · `16:9` | Deadpan sunlit NYC dark-comedy commercial choreography | [Markdown](prompts/balloon-horse-nyc-dance-30s.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/balloon-horse-nyc-dance-30s) |
| **Fisheye Doorbell Santa Cat Comedy** | `30s` · `9:16` | Front-door fisheye cam → first-person POV with authentic purrs | [Markdown](prompts/christmas-cat-doorbell-ugc.md) | [Watch ↗](https://tryhappywan.app/en/happywan-prompts/christmas-cat-doorbell-ugc) |

---

## Model Benchmarks & Comparisons (2026)

Side-by-side breakdowns across single-pass duration, reference asset ceiling, native multilingual audio, and per-second cost:

- [HappyWan vs Seedance 2.5](https://tryhappywan.app/en/happywan-vs/seedance-2-5) · [HappyWan vs OpenAI Sora 2](https://tryhappywan.app/en/happywan-vs/sora-2) · [HappyWan vs Kling 3.0](https://tryhappywan.app/en/happywan-vs/kling-3-0)
- [HappyWan vs Google Veo 3](https://tryhappywan.app/en/happywan-vs/veo-3) · [HappyWan vs Runway Gen-4](https://tryhappywan.app/en/happywan-vs/runway-gen-4) · [HappyWan vs MiniMax Hailuo AI](https://tryhappywan.app/en/happywan-vs/hailuo-ai)
- [HappyWan (Wan 4.0) vs Wan 2.6](https://tryhappywan.app/en/happywan-vs/wan-2-6) · [HappyWan vs Vidu Q2](https://tryhappywan.app/en/happywan-vs/vidu-q2) · [HappyWan vs Luma Ray 2](https://tryhappywan.app/en/happywan-vs/luma-ray-2)

---

## Contributing

Found a new HappyWan trick, API quirk, dialect lip-sync recipe, or tested 45-second prompt? See [CONTRIBUTING.md](CONTRIBUTING.md) — pull requests and issues are welcome!

## License

[CC0 1.0 Universal](LICENSE) — free to copy, remix, and share.
