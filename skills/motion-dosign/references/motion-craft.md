# Motion Craft: Tool-Agnostic Principles & Numbers

Universal craft rules that separate studio motion design from slide decks across every engine and GUI compositor.

## 1. The Three-Layer Hero Rule

Every hero moment carries three coordinated layers:
1. **Primary Move** — The intentional entrance, transform, or state change of the focal subject.
2. **Secondary Detail** — Physical feedback that sells weight: directional motion blur while fast, shadow expansion on lift, subtle tracking tighten, follow-through settle, or an impact accent (ring/glow/spark) framed **behind or around** the hero—never crossing over readable text.
3. **Ambient Life** — Continuous subtle motion during holds (slow camera push `1.03-1.08x`, drifting light field, live counter, subtle parallax). A hold is readable stillness for the eye, never a frozen JPEG.

## 2. Timing, Pacing & Reading-Hold Math

| Parameter | Concrete Standard |
|---|---|
| **Frame 0 Hook** | Visual presence at `0.0s`, clear movement by `0.3s`, first message legible by `~1.0s` *(Logo Stings & Title Sequences satisfy Frame 0 via geometric/atmospheric presence and defer text legibility to post-reveal settle)* |
| **Beat Cadence** | Widescreen `16:9`: visual change every `0.5-1.5s`; Vertical `9:16`: every `0.4-0.8s` |
| **Scene Length** | One core idea per scene: `2.5-5.0s` (`1.5-3.0s` for vertical social; up to `6-8s` for one continuous camera world) |
| **Reading Hold** | `hold >= 1.0s + 0.25s * word_count` (measured *after* settle). Never below `1.0s` for text, icon, or hero graphic. CLI commands/short badges count as `1-2` tokens each; concurrent headline + UI proof holds run in parallel provided each element individually meets its floor |
| **Element Lifecycle** | Plan all 3 stages per element: **In** -> **Living Hold** -> **Out or Hand-Over** |
| **Small UI / Badge / Icon In** | `0.25-0.45s` |
| **Headline / Kinetic Type In** | `0.50-0.80s` (total staggered group) |
| **Full Panel / Major Card Move** | `0.70-1.20s` |
| **Camera Move Between Shots** | `0.80-1.60s` (`0.40-0.60s` for punchy impact push) |
| **Transitions** | Standard push/wipe `0.4-0.8s`; whip `0.3-0.5s`; morph `0.7-1.0s` |
| **Exits** | `60-70%` of entrance duration (leave faster than you enter) |
| **Stagger** | `40-90ms` per item; cap entire staggered group at `<= 0.6s` |
| **Action Overlap** | Start the next action `0.1-0.3s` before the previous settles |
| **End Card** | `1.5-2.5s` with ambient motion (slow push, sheen, late-arriving tagline) |

## 3. Easing Semantics & Physical Weight

Match curve shape to physical intent—never apply one curve to everything.

| Motion Role | Curve Intent | CSS / Bezier Equivalent | Keyframe / Graph Spec |
|---|---|---|---|
| **Entering (snappy)** | Fast launch, long smooth settle | `cubic-bezier(0.16, 1, 0.3, 1)` (`expo.out`) | Outgoing speed high, incoming handle `75-85%` influence |
| **Entering (weighted/playful)** | Slight overshoot + settle (hero only) | `cubic-bezier(0.34, 1.56, 0.64, 1)` (`back.out(1.4)`) or spring (`damping 0.7-0.85`) | Value graph peaks `4-8%` past target, settles in `~0.25s` |
| **Leaving** | Accelerates cleanly out of frame | `cubic-bezier(0.55, 0, 1, 0.45)` (`power2.in`) | Outgoing handle `65-75%`, exits at peak velocity |
| **On-Screen A-to-B / Camera** | Smooth start, peak middle, gentle land | `cubic-bezier(0.65, 0, 0.35, 1)` (`power2.inOut`) | Symmetric bell in speed graph (`60-75%` both sides) |
| **Ambient Drift** | Weightless continuous breath | `sine.inOut` over `4-8s` | Gentle S-curve |
| **Continuous Loops / Tickers** | Constant velocity | `linear` | Flat speed graph (only for loops, spins, marquee) |

**Physical Craft Rules:**
- **Mass & Weight:** Large panels move slower with minimal overshoot; small chips/badges move fast and can spring lightly.
- **Anticipation:** Before a big fast throw or reveal, add a `5-10%` counter-move for `0.12-0.20s` (ease-in).
- **Overlapping Action:** Child parts trail parent landings by `60-120ms` (card lands -> icon arrives -> label settles).
- **Arcs:** Organic diagonal moves curve slightly rather than cutting robotic straight lines (decouple X and Y easing or use a curved motion path).
- **Speed Contrast:** Pair fast decisive entrances with slow readable holds and brisk exits. Uniform medium speed reads as template software.

## 4. Hierarchy, Typography & Frame Safety

- **One Hero Per Moment:** Hero scale is at least `1.6x` secondary elements; limit screens to 3 visual levels max (hero, support, ambient).
- **One Key Word Per Line:** Emphasize the single meaning-carrying word via accent color, heavier weight, scale, or highlight mark (revealed `0.2-0.4s` after line lands).
- **Strict Palette Roles:** Background, high-contrast primary ink, muted secondary (`55-70%` visual weight), and **one** accent reserved solely for emphasis and focus cues.
- **Mobile-Legible Scale (at 1080p baseline):** Display headlines `96-200px`, subheads `48-72px`, body/labels `>= 36px` (cropped/zoomed CLI or code proof lines stay `>= 28-36px`—never full-screen tiny terminal captures). In `9:16`, size headlines to fit margins cleanly with `<= 4-6` words per beat.
- **Frame Safe Zones:**
  - `16:9` Widescreen / Broadcast / Game Splash: `5%` action-safe margin, `10%` title-safe margin on all sides.
  - `9:16` TikTok / Reels / Shorts: `>= 14%` top margin, `>= 22-25%` bottom margin (captions/UI), `>= 12%` right margin (action buttons), `>= 6%` left margin.

## 5. Camera Grammar & Scene Continuity

- **Things Come From Things:** Derive new elements from existing geometry on screen—a dot expands into a card, an underline stretches into a chart axis, a button morphs into the next view. Reuse before spawning.
- **Camera Means "Look Here":** Push in only toward content the viewer must read next. To leave a scene, move laterally (push, whip, wipe), match-cut on motion, or carry an element across (morph)—never zoom into empty space as a transition.
- **Continuous World Over Hard Resets:** When possible, keep beats in one spatial world (planting the next beat small/dim before the camera travels to it) rather than wiping to blank screens.
- **Match Motion Vectors:** If Scene A exits left, Scene B enters from right (or inherits that momentum).

## 6. Anti-Slop Guardrails

| Amateur Tell | Studio Fix |
|---|---|
| Frozen holds (`1.5s+` zero pixel change) | Add slow `1.04x` camera push, ambient light drift, or micro-motion |
| Crossfading two text blocks on top of each other (ghosting) | Exit or mask out old text completely before landing new copy, or push/whip clean |
| Every element using the same curve and speed | Assign easing by role (enter/move/exit/ambient) and vary by visual mass |
| Effects/rings/sparks colliding over hero typography | Place bursts behind or framing the hero; clear clutter before reading hold |
| Flat zoomed-out UI screenshot scrolling slowly | Crop tight on the active UI region, dim the rest, add cursor/focus zoom + callout |
| Empty Frame 0 (`0.5s+` blank fade-in) | Start with composition geometry already alive at `0.0s` |
| Elements clipped by edges during camera pans | Check composition bounds at every camera extreme and keep safe margins |
| Everything bouncing with heavy overshoot | Restrict spring/overshoot to one hero beat per scene |
