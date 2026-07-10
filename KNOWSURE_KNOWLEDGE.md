# KnowSure Knowledge Base
Local reference file for AI-assisted video production. Codex (or any agent) should read this
file in full before generating scripts, prompts, or pipeline code for KnowSure videos.

---

## 1. What KnowSure Is

KnowSure is an AI-generated insurance-education video series, built by Imran (CPCU/Capgemini
insurance veteran — content & season structure), Navin (claims specialist — platform/monetization
research), and Aayan (AI production — generation pipeline, cost, tooling). Long-term goal: B2B
licensing of the finished library to carriers and MGAs for training/marketing use, after proving
the format on YouTube/TikTok/Instagram/LinkedIn.

This file is the living source of truth for KnowSure. It should grow alongside the project and
serve both production and business work: episode generation, Higgsfield prompting, SOPs, cost
tracking, marketing, distribution, analytics, and revenue experiments. The intended next step is
to mirror these files into Obsidian and eventually use them as a structured, high-fidelity RAG
knowledge base for KnowSure agents.

### Current production defaults

- **Current Episode 1 production characters:** Prince and Amy.
- **Canonical visual references:** `reference-sheets/prince.png` and `reference-sheets/amy.png`.
- **Canonical locations currently available:** `reference-sheets/livingroom.png` and
  `reference-sheets/kitchen.png`.
- **Important naming rule:** Prince/Amy are the active production names for the first generated
  video. Do not silently map them to Polly/Claimy or Maya/Parker. If the team later decides Prince
  and Amy are renamed skins of an older pair, record that decision here explicitly.
- **Current pilot objective:** make one 60-second proof-of-quality episode from a basic insurance
  concept, measure the production quality and Higgsfield credit usage, and use the process to
  build the first real episode-production SOP.
- **Current automation posture:** start manual. Drafting text artifacts is agent-assisted, but
  every Higgsfield generation step requires explicit human go-ahead until a budget ceiling and
  repeatable SOP exist.

Two character pairs exist in the source material — treat them as two possible "skins" for the
same underlying format, and pick ONE as the flagship before scaling:

**Skin A — "Polly & Claimy" (short-form, 90 sec, meme/YouTube-Shorts energy)**
- **Polly Premium** — 20s, calm, organized, has "adulting" figured out. Sharp dress, tablet or
  sleek notebook. Delivers the actual teaching.
- **Clumsy Claimy** — 20s, chaotic energy, disheveled, life is a series of unfortunate events.
  Learns in real time, asks the dumb-but-relatable question the viewer is thinking.
- Tone: fast cuts, on-screen text pop-ups, SFX (record scratch, sad trombone, dun-dun-dunnn),
  cold open into a mishap, direct-to-camera outro hook for the next episode.

**Skin B — "Maya & Parker" (long-form, 6-8 min, Pixar-style narrative)**
- **Maya** — mid-20s, responsible, patient, secretly worried she sounds boring. Warm earth tones.
- **Parker** — mid-20s, chaotic, blunt, learns through mistakes. Brighter colors, expressive face.
- Tone: scene-based sitcom structure (Hook → Setup → Misunderstanding → Reveal → Twist →
  Realization → Lesson → Button), genuine warmth, friendship beat at the end, no laugh track.

**Recommendation for a 60-second format:** use Skin A's energy (Polly/Claimy) compressed into
Maya/Parker's clearer 4-beat teaching arc (see Section 3). 60 seconds is closer to the 90-second
short than the 8-minute narrative, so default to Skin A unless told otherwise.

### Season map (source of truth for topic selection)
1. **Insurance Basics** — what is insurance, risk & risk management, principles, types
   (life/health/P&C), policy structure, insurer vs. policyholder, indemnity, premiums/claims/losses,
   tort/negligence/liability, regulatory foundations.
2. **Insurer Operations** — underwriting, claims investigation, distribution, premium audit,
   reinsurance, insurer finance, compliance/ethics, data & tech, customer experience.
3. **Personal Lines** — homeowners, auto, renters/condo, exclusions, endorsements, claims
   scenarios, loss prevention.
4. **Commercial Lines** — commercial property, GL, workers' comp, commercial auto, BI, crime,
   marine/inland marine, commercial claims, risk control, endorsements.
5. **Advanced Risk & Emerging Issues** — ERM, data analytics, fraud, advanced underwriting,
   regulatory change, climate/cat models, cyber, insurtech, ethics, future of P&C.

---

## 2. The 60-Second Script Template

Every video teaches exactly ONE concept (premium, deductible, exclusion, subrogation, etc.).
Never combine two concepts in a 60-second cut — that's what the "next video" hook is for.

```
[0:00–0:08] HOOK — cold open into a mishap or a wrong assumption the chaotic character states
            confidently and incorrectly. High-energy music starts instantly.
[0:08–0:20] PROBLEM — the cost/consequence lands. Calm character reacts; sets up the term.
[0:20–0:45] EXPLANATION — the "aha" moment. ONE clean analogy (subscription, entrance fee,
            community pot, etc.) delivered in under 20 seconds of dialogue. Visual metaphor
            described as an on-screen graphic (jar filling with coins, thermometer bar, etc.).
[0:45–0:55] REALITY CHECK — snap back to the mishap; apply the term directly to what just
            happened to the chaotic character.
[0:55–0:60] OUTRO HOOK — direct address to camera, tees up next episode's term, CTA to
            subscribe/click.
```

Dialogue budget: ~130–150 spoken words total for 60 seconds at natural comedic pacing (leaves
room for SFX beats and silent reaction shots). Write actual lines, not summaries — Codex should
output finished dialogue, on-screen text/GFX callouts, and SFX cues per beat, matching the voice
established in Section 1.

---

## 3. Higgsfield Production Reference

Higgsfield is a multi-model AI video workspace (not a single model). It orchestrates Kling 3.0
(incl. Omni / Motion Control), Sora 2, Veo 3.1, Wan, Seedance 2.0, Minimax Hailuo, and Higgsfield's
own Cinema Studio / DoP tools from one workspace, with a node-based canvas for chaining
image → video → assembly. Two access paths exist: the Higgsfield MCP server (connects into an
agent like Claude/Codex with no API key, credit-based) or direct API/CLI for scripted pipelines.

### 3.1 Core rule: one prompt, one job
Higgsfield's own guidance is explicit — do not put identity changes and camera motion in the same
prompt. Each tool reads prompts differently:
- **Image/identity tools** (Soul ID, Nano Banana, Seedream, Flux) → face, wardrobe, expression.
- **Video tools** (Kling, Veo, Sora, Seedance, Cinema Studio) → motion, camera, time.
Mixing the two in one prompt causes visual drift and warped composition. Always generate the
character/keyframe first, lock it, then animate it in a separate prompt.

### 3.2 The MCSLA formula
Structure every video-generation prompt around five explicit fields — this is Higgsfield's
recommended shape and should be the literal template Codex fills in per shot:
- **M — Model**: which engine (e.g., Kling 3.0 for structured/branded continuity, Seedance 2.0
  for fast social cuts, Veo 3.1 for cinematic close-ups, Cinema Studio for 21:9 film look).
- **C — Camera**: named move only (static, dolly-in, orbit, tracking, pan) — never combine with
  identity instructions.
- **S — Subject**: the locked character(s) by name/Soul ID reference, not re-described from
  scratch each time.
- **L — Look**: lighting, color grade, mood, aspect ratio, resolution tier.
- **A — Action**: what happens in this shot only — one action, one emotional beat.

### 3.3 Character consistency (Soul ID)
- Train each KnowSure character **once** in Soul ID from 20+ well-lit reference images at varied
  angles, no sunglasses/extreme expressions, consistent lighting across the reference set.
- Before the first shoot, generate a **character reference/turnaround sheet** for Polly and
  Claimy (or Maya and Parker): 4 full-body views (front/left/right/back) + 3 portrait close-ups
  (front/left/right) on a neutral background, identity locked across every panel. Store this
  sheet's output image as the canonical identity anchor.
- Every subsequent shot references the trained Soul ID by name — never re-describe the character's
  face/hair/build in a new prompt, only wardrobe/pose/expression changes for that shot.
- For a two-character show, Higgsfield's "Elements" system holds a secondary character/object
  consistently in-frame alongside the primary Soul ID subject.

### 3.4 Keyframe → motion workflow ("Popcorn")
1. Generate a still keyframe per shot with fixed fields (subject, framing, lighting/color, mood).
   This keyframe is the locked visual anchor — treat it like a storyboard panel.
2. Feed that keyframe into a video model with a **separate** motion prompt (camera move + action
   only). The animation moves inside the locked frame instead of rebuilding the scene.
3. Never put camera movement in the keyframe/image prompt — it belongs only in the video prompt.

### 3.5 Clip length & assembly
- Individual generations run **3–15 seconds** at 720p or 1080p (Cinema Studio supports 21:9,
  16-bit cinematic grade). A 60-second video is therefore **5–10 stitched clips**, not one
  generation.
- Assemble clips on the Higgsfield Canvas (or an external NLE) in timeline order; add captions,
  GFX overlays (jar-of-coins, thermometer bar, "MAX LIMIT" labels), and SFX in the assembly pass,
  not the generation pass.
- Keep continuity notes between shots (wardrobe, prop state, time of day) since each generation is
  a fresh context with no memory of the prior clip beyond the locked Soul ID.

### 3.6 Voice
- Higgsfield supports voice cloning with multilingual lip-sync, directed per take for emotion.
- Clone one voice per character once; reuse across every episode rather than regenerating.
- Generate dialogue audio per shot from the finished script lines (Section 2), matched to lip-sync
  on the corresponding video clip.

### 3.7 Negative-constraint hygiene
Maintain a running list of failure patterns to avoid re-prompting around each time (identity
drift on side profiles, warped hands on gesture-heavy lines, camera moves baked into stills). Log
these in `prompts/negative_constraints.md` as they're discovered so Codex stops repeating them.

---

## 4. Pipeline (what Codex should build)

```
1. INPUT:      insurance concept + season/episode number
2. SCRIPT:     generate 60-sec script using Section 2 template + chosen character skin
3. STORYBOARD: break script into 5-8 shots, each tagged with timestamp + beat type
4. PROMPTS:    for each shot, emit an MCSLA-formatted keyframe prompt + a separate motion prompt
5. VOICE:      emit per-line dialogue text tagged by character for TTS/voice-clone generation
6. ASSEMBLY:   emit a shot list / EDL (order, duration, captions, SFX/GFX cues) for stitching
7. QA:         checklist — identity consistency across shots, insurance-content accuracy,
               pacing against the 60-sec budget, caption sync
```

Output format per shot (Codex should produce exactly this structure):

```
SHOT #: [n]
TIMESTAMP: [start–end]
BEAT: [hook/problem/explanation/reality-check/outro]
KEYFRAME PROMPT (MCSLA): Model: __ | Camera: static | Subject: [Soul ID name] | Look: __ | Action: __
MOTION PROMPT: Model: __ | Camera: [move] | Action: __
DIALOGUE: "[character]: line"
SFX/GFX: [cue]
```
