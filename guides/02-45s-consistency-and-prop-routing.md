# Guide 02 · 45-Second Consistency, Cut Timestamps & Prop Routing

The #1 mistake creators make when moving from 5-second generators (Sora / Kling / Runway clips) to **HappyWan's 45-second single-pass canvas** is writing a single descriptive paragraph—or trying to stretch one static camera shot across all 45 seconds.

Both cause mid-clip drift: faces soften after second 15, props teleport between hands, and textures degrade toward second 35.

---

## 1. The 6-Block Director Script Architecture

Production-grade 45s HappyWan prompts perform best when structured into six explicit blocks:

1. **Scene Overview & Global Invariants** — Who is in the frame, where it takes place, film stock/lens family, and lighting direction.
2. **Asset Manifest** — Exact ownership of every `@Image`, `@Video`, and `@Audio` slot (see [Guide 03](03-70-reference-manifest-and-pitfalls.md)).
3. **Explicit Cut Schedule** — Declare upfront when cuts occur (e.g., `Hard cuts at 00:08, 00:18, 00:31; zero cross-dissolves`).
4. **Timestamped Shot Blocks** — 3 to 6 logical acts (`[00:00-00:08]`, `[00:08-00:18]`, etc.) where the end pose of Shot N flows naturally into Shot N+1.
5. **Prop Routing & Audio Cues** — Track every hero object and sound event across timestamps.
6. **Hard Continuity Locks** — Explicit list of invariants that must **never** mutate.

---

## 2. Prop Routing (Stopping Teleporting Objects)

In 45-second scenes involving a bottle, sword, smartphone, or handbag, HappyWan will randomly duplicate or drop the object unless you route its physical state over time.

```text
[Prop Routing — @Image2 (Matte Black Smartwatch)]
- 00:00-00:14: Worn snugly on @Image1's left wrist; screen displays a dim green pace readout.
- 00:14-00:26: @Image1 raises left wrist toward camera for an 85mm macro check; rain droplets bead across the sapphire glass without blurring the bezel.
- 00:26-00:45: Wrist drops back into natural running stride; watch remains strictly on the left wrist (never appears on right wrist or in pocket).
```

---

## 3. Single-Camera-Move-Per-Shot Rule

Stacking 3 camera motions into one beat (`fast FPV orbit + dramatic crane zoom + whip pan`) causes spatial collapse by second 20.

- **Limit each timestamped shot to ONE primary camera move** (e.g., `slow 35mm steadicam push-in`, `locked tripod 85mm close-up`, or `fluid lateral tracking shot`).
- **Design 2–4 logical cuts inside a 45-second clip** (wide establish → medium action → close-up payoff) instead of forcing a single locked static frame for 45 seconds.
- **Specify physical weight & inertia** (`real gravitational cloth drag`, `natural footsteps compressing wet gravel`, `1.0x real-time combat physics`) instead of hollow buzzwords (`8K`, `masterpiece`, `ultra realistic`, `cinematic magic`).

---

## 4. Copy-Paste 45s Anti-Drift Skeleton

```text
[HAPPYWAN 45S DIRECTOR SPEC · 16:9 · 24fps]
Global Look: Shot on 35mm anamorphic prime lenses, natural overcast daylight with wet asphalt reflections and subtle film grain. Hard cuts at 00:12, 00:26, and 00:37; zero morph transitions.

[Reference Manifest]
- @Image1: Owns lead character face, hairstyle, dark olive trench coat. Ignore original white studio backdrop.
- @Image2: Owns brass pocket watch (exact engraving and chain).
- @Audio1: Owns moody solo rain ambience and restrained cello swell.

[Prop Routing]
- @Image2 stays inside @Image1's right coat pocket from 00:00-00:26, pulled into right palm at 00:27, and clicked shut at 00:41.

[00:00-00:12] SHOT 1 (Wide Establish · Slow Steadicam Push-In):
Rain-soaked Tokyo backstreet at dusk. @Image1 walks briskly past warm izakaya lanterns; wet coat fabric swings with natural weight. {steady rain on umbrella and wet shoes}

[00:12-00:26] SHOT 2 (Medium Over-the-Shoulder · Gentle Lateral Track):
Hard cut inside a quiet wooden cafe. @Image1 sits opposite a blurred silhouette, sets folded umbrella beside the chair, and glances toward the rain-streaked window. {soft wooden chair creak, faint jazz radio}

[00:26-00:37] SHOT 3 (85mm Macro Insert · Locked Tripod):
Hard cut to @Image1's right hand lifting @Image2 onto the cedar table and thumbing the clasp open; warm tungsten lamp glints off the brass lid. {crisp metallic watch click}

[00:37-00:45] SHOT 4 (50mm Close-Up · Subtle Push-In):
Hard cut to @Image1's face. Calm micro-expression shift as @Image1 speaks softly in Japanese: 「時間通りだ。」 {watch lid snaps shut, cello resolves}

[Hard Continuity Locks]
- Maintain @Image1 facial structure, hair part, and trench coat buttons across all 4 shots.
- Preserve exact lighting color temperature (cool rain exterior → warm tungsten cafe interior).
- Natural human skin pores, realistic hand anatomy (5 fingers), zero CGI glow or logo distortion.
```

---

## 5. Fixing Flaws Without Re-Rolling the Whole 45s Clip

If 38 seconds of your 45-second render are great and only seconds `00:22-00:28` have a hand glitch or wardrobe flicker:
- **Do NOT re-roll from scratch.**
- Switch to **HappyWan Edit Mode** and target only the flawed timestamp range while explicitly locking everything outside it (`Keep 00:00-00:22 and 00:28-00:45 identical; fix right-hand grip on @Image2 during 00:22-00:28 only`).
