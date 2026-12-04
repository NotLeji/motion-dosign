# Code Engine Handoff Adapters

Always lock `motion-brief.md` first. If the user has not chosen a tool yet, consult `references/tool-picker.md`. If a dedicated skill is installed for the chosen engine, **invoke that skill for engine syntax** and pass the locked brief as the single source of truth.

### A. Givemotion
- **Installed Skill Check:** If the `givemotion` skill is available, load and follow it for all HTML/API/CLI syntax.
- **Brief -> Givemotion Mapping:**
  - Copy the Direction + Shot List summary into the top HTML comment block.
  - Translate Color Roles, Typography Scale, and Easing tokens into `:root` CSS custom properties.
  - Map Shot List scenes to `<section class="scene">` inside `data-sequence` or a continuous camera world (`gm.camera`). **Overlap math:** each `data-transition` subtracts its length from the total (`sum(scene_durations) - sum(transition_durations) = target_total`; e.g., 5 scenes with four `0.5s` transitions need `22.0s` nominal sum to render `20.0s`).
  - Map Section 3 audio/BPM cues using Givemotion's beat cuts (`data-cuts="beats: ..."` or explicit timestamps) and audio tags per `givemotion`'s `references/media-audio.md`.
  - Translate continuity hand-overs to `data-morph` across scenes or `gm.fly` within one scene. When clearing outgoing text before a `morph`, bring the incoming scene's hero in early (`0.10-0.16s` into the clip) to avoid a mid-morph dead-air gap.
  - On scenes exiting via `push-*` transitions, assert headline exit with `gone-by` rather than `in-frame` in `data-expect`.
  - Follow the style-frame -> `npx givemotion check video.html` -> `npx givemotion review video.html --brief motion-brief.md` (explicit `--brief` generates `beats.png` from `motion-brief.md`) -> `npx givemotion render` loop; feed review visuals directly into Phase 5 (`critique-rubric.md`).

### B. HyperFrames
- **Installed Skill Check:** If a `hyperframes` skill is installed, invoke it for CLI/project syntax.
- **Brief -> HyperFrames Mapping:**
  - Pick the runtime adapter matching the brief's motion language: **GSAP** (choreographed timelines/type/UI), **Anime.js** (lightweight SVG/staggers), **Lottie** (pre-built vector marks), **Three.js / TypeGPU** (3D/shaders), or **CSS/WAAPI** (simple deterministic clips).
  - Keep every animation strictly seekable on HyperFrames' deterministic clock (avoid unseeded randomness or wall-clock timers).
  - Store Color Roles, Typography Scale, and Easing tokens in a shared stylesheet/tokens file; structure scenes as clean seekable segments aligned to `motion-brief.md` timecodes.
  - Export test stills at key beats (`0.0s`, hero settles, transitions, end card) before final FFmpeg MP4 render, then run Phase 5 critique.

### C. Remotion
- **Installed Skill Check:** If a `remotion` skill is installed, invoke it for Remotion API/CLI details.
- **Brief -> Remotion Mapping:**
  - Convert all `motion-brief.md` seconds into integer frames: `frames = Math.round(seconds * fps)`.
  - Centralize Direction tokens (palette, type scale, spacing, spring configs) in `src/theme.ts`.
  - Map each Shot List row to a `<Sequence from={startFrame} durationInFrames={lenFrames}>` (or `<TransitionSeries>` when transitions overlap).
  - Translate easing intent: `spring({ frame, fps, config: { damping, stiffness, mass } })` for weighted entrances; `interpolate(..., { easing: Easing.bezier(...), extrapolateLeft: 'clamp', extrapolateRight: 'clamp' })` for camera/A-to-B/exits.
  - Render key still frames (`npx remotion still`) for style-frame approval and Phase 5 critique before full MP4 render.

### D. GSAP / HTML / Canvas / WebGL (Live Web)
- **Brief -> Web Mapping:**
  - Map direction tokens to CSS custom properties and GSAP defaults (`gsap.defaults` / named eases).
  - Structure multi-beat sequences as modular child timelines added to a master `gsap.timeline({ paused })` with labeled beats matching the Shot List.
  - Animate compositor-safe properties only (`transform`, `opacity`, `clip-path`, `filter`); include a `@media (prefers-reduced-motion: reduce)` graceful static/fade state for live web deliverables.
