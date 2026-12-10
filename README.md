# Awesome HappyWan Prompts (Alibaba Wan 4.0 / Black Falcon)

[![Prompt Grader](https://img.shields.io/badge/Free%20Tool-0--100%20Prompt%20Grader-E5481F?style=flat-square)](https://happywanprompt.com/en/grader)
[![Fine-Tuner](https://img.shields.io/badge/Workbench-Live%20Fine--Tuner-141413?style=flat-square)](https://happywanprompt.com/en)
[![Global Access](https://img.shields.io/badge/Guide-Use%20Outside%20China-0A84FF?style=flat-square)](https://tryhappywan.app/en/how-to-use-happywan)
[![Benchmarks](https://img.shields.io/badge/Benchmarks-9%20Model%20Comparisons-16A34A?style=flat-square)](https://tryhappywan.app/en/happywan-vs/seedance-2-5)

A curated, community-maintained collection of production-tested **45-second multi-shot prompt templates**, **70 omni-modal reference (`@Image` / `@Video` / `@Audio`) recipes**, **camera/lighting modifiers**, and **global access guides** for **Alibaba HappyWan (Wan 4.0)**.

---

## Interactive Free Tools (No Login Required)

| Tool | What It Does | Live URL |
|---|---|---|
| **HappyWan Prompt Grader & Auto-Upgrader** | Paste any 1-line prompt → scores 0–100 across 6 anti-drift rules and rewrites into a 3-act 15s–45s director script | [happywanprompt.com/en/grader](https://happywanprompt.com/en/grader) ([中文版](https://happywanprompt.com/zh/grader)) |
| **Live Prompt Fine-Tuning Workbench** | Swap subjects, settings, camera choreography, lighting, and guardrails with live diff & JSON export | [happywanprompt.com/en](https://happywanprompt.com/en) ([中文版](https://happywanprompt.com/zh)) |
| **42-Item Camera & Realism Keyword Bank** | Click-to-bundle tested focal lengths, directional lighting, fabric/skin physics & foley cues | [happywanprompt.com/en/modifiers](https://happywanprompt.com/en/modifiers) |
| **Official-Style 45s Showcase & Pricing Calculator** | Hover-to-play 15s–45s previews + 480P / 720P / 1080P per-second budget estimator | [tryhappywan.app/en](https://tryhappywan.app/en) ([Pricing](https://tryhappywan.app/en/happywan-pricing)) |
| **How to Use HappyWan Outside China** | Step-by-step guide to running Wan / HappyWan workflows globally without a Chinese phone number | [tryhappywan.app/en/how-to-use-happywan](https://tryhappywan.app/en/how-to-use-happywan) |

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

> Want to customize variables live or browse 12 full breakdowns (Commercials, Short Dramas, UGC, Anime & VFX)? Open the [12 Fine-Tunable HappyWan Recipes](https://happywanprompt.com/en/templates).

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
