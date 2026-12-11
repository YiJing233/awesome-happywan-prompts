# 3D White-Box Pre-Vis to Photoreal Drama (30s One-Take)

> Exact camera path and 5-actor spatial blocking driven by a 3D clay pre-vis video with live English dialogue.

- **Category:** Short Drama
- **Duration / Ratio / Resolution:** `30s` · `16:9` · `1080P`
- **Mode:** `r2v` · **Native Audio:** Yes (English)
- **Tags:** `3D White-Box Control` · `One-Take Drama` · `5-Actor Lock` · `English Dialogue`
- **Watch Live Video with Native AI Audio:** [https://tryhappywan.app/en/happywan-prompts/godfather-whitebox-blocking-30s](https://tryhappywan.app/en/happywan-prompts/godfather-whitebox-blocking-30s)
- **Grade or Customize This Prompt:** [happywanprompt.com/en/grader](https://happywanprompt.com/en/grader)

## Overview

Official HappyWan 3D White-Box Pre-Vis showcase: translates a simple 30-second low-poly 3D blocking animation directly into a single-take photorealistic mob council scene locking 5 distinct actors, foreground occlusions, and sharp English lip-sync without a single cut.

## Reference Asset Manifest

| Slot | Type | Role / Lock |
|---|---|---|
| `@Video1` | video | 30-second low-poly 3D pre-visualization dictating exact camera path, character walk trajectories, occlusion, and framing |
| `@Image1` | image | Low-key warm study with dark wood wainscoting, Venetian blinds, black leather armchair, and practical desk lamp |
| `@Image2` | image | Multi-angle look sheets for Michael (corduroy jacket), consigliere lawyer, Sonny, Member A, and Member B |

## Copy-Paste 45s/Multi-Shot Prompt

```text
[HAPPYWAN DIRECTOR SPEC · 30s · 16:9 · 1080P · Short Drama]

[Reference Manifest]
- @Video1 (video): 30-second low-poly 3D pre-visualization dictating exact camera path, character walk trajectories, occlusion, and framing
- @Image1 (image): Low-key warm study with dark wood wainscoting, Venetian blinds, black leather armchair, and practical desk lamp
- @Image2 (image): Multi-angle look sheets for Michael (corduroy jacket), consigliere lawyer, Sonny, Member A, and Member B

[00:00-00:10] Shot 1 (Tracking):
Single unbroken 30-second shot following @Video1 camera blocking inside @Image1 low-key wood-paneled study. The lawyer rises and walks past seated Michael (@Image2) in the black leather armchair as Member A crosses past him on screen-left, forming a classic layered cinematic occlusion frame.
[Native Audio]: Soft footsteps on hardwood, quiet room tone, Michael delivers calm firm English line with exact lip-sync: 'We can't wait. We can't wait.'

[00:10-00:20] Shot 2 (Static):
Holding the exact @Video1 spatial composition without cutting, Michael remains legs-crossed with hands on leather armrests delivering his pivotal warning while Member A stands partially framed on screen-left and the lawyer moves back toward the desk.
[Native Audio]: Compact natural American English delivery by Michael: 'Don't care what Sollozzo says about a deal. He's gonna kill Pop. Got to get Sollozzo.' Gravelly off-frame voice from screen-left: 'Mike is right.'

[00:20-00:30] Shot 3 (Static):
Sonny steps into the right edge of frame (visible below the chest per @Video1 blocking) confronting Michael before turning counter-clockwise out of frame as Michael holds a quiet composed gaze to the 30-second mark.
[Native Audio]: Tense questioning English from right edge: 'What about this McCluskey? What do we do with this cop?' Footsteps retreat into quiet room ambience.

[Director & Continuity Guardrails]
- Give @Video1 absolute authority over camera movement, walking trajectories, and foreground occlusions—never cut away to close-ups just for off-screen speakers.
- Explicitly instruct the model to discard clay/mannequin textures from @Video1 and rebuild full photorealistic skin, corduroy, wool, and warm tungsten lighting.
```

## Director Notes & Anti-Drift Tips

- Give @Video1 absolute authority over camera movement, walking trajectories, and foreground occlusions—never cut away to close-ups just for off-screen speakers.
- Explicitly instruct the model to discard clay/mannequin textures from @Video1 and rebuild full photorealistic skin, corduroy, wool, and warm tungsten lighting.

---

[← Back to Awesome HappyWan Prompts](../README.md) · [Watch Live Output on TryHappyWan.app](https://tryhappywan.app/en/happywan-prompts/godfather-whitebox-blocking-30s)
