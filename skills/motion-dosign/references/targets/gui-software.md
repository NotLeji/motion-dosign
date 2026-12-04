# GUI Software Handoff & Production Pack

Use this reference in Phase 4 when the target is desktop/GUI motion software (**EffectCraft**, **Adobe After Effects**, **Rive**, **Cavalry**, **Blender**, or **DaVinci Resolve / Fusion**).

## 1. Standard GUI Production Pack Format

Because the user executes inside a GUI timeline/node editor, deliver an unambiguous, build-ready **Production Pack** structured into seven parts:

1. **Project & Comp Settings** — Resolution, aspect ratio, FPS, duration (seconds + total frames), color space (`sRGB`/`Rec.709`), background color/alpha requirement.
2. **Comp & Layer Hierarchy Tree** — Indented precomp/layer/node structure from top to bottom, naming conventions, blend modes, track mattes, nulls, cameras, and adjustment layers.
3. **Timeline Marker & Beat Sheet** — Exact timecode + frame number for every beat, reading hold, audio hit, and transition.
4. **Keyframe & Curve Specification** — Per-hero property animations (`Position`, `Scale`, `Rotation`, `Opacity`, `Mask/Path`, `Camera`) with start/end frames, exact values, and Value/Speed Graph handle intent.
5. **Expressions, Rigging & Automation** — Reusable rigs (parent nulls, controller sliders), expressions, or JSON/CLI automation snippets where supported.
6. **Asset & Typography Manifest** — Exact font families/weights/sizes, SVG/PNG/footage specs, and safe-zone overlays.
7. **Export & Delivery Preset** — Codec/container (e.g., H.264 MP4 for web/social, ProRes 4444 with alpha for overlays, Lottie JSON, or PNG sequence) + review stills to share back for Phase 5 critique.

---

## 2. Software-Specific Handoff Notes

### A. EffectCraft (Open-Source Rust Compositor)
- **Comp & Layer Model:** Layer-based AE-style stack supporting solids, shapes, text, footage, nested precomps, null objects, adjustment layers, 3D cameras (with DOF), 3D lights (soft ray-traced shadows), parenting, track mattes, and blend modes.
- **Graph Editor Specs:** Specify linear, Bezier, hold, or roving keyframes plus explicit **Value Graph** vs **Speed Graph** curve shapes (e.g., fast enter with `75-85%` incoming speed-graph influence; symmetric S-curve for camera moves).
- **Expressions & Automation:**
  - Use JavaScript expressions (`wiggle(freq, amp)`, loop behaviors, property links to Null controller sliders) for secondary motion, camera breathing, and synced accents.
  - Because EffectCraft supports **readable JSON project formats** and **CLI/automation control**, note repetitive data-driven layers/templates cleanly so they can be scripted or batch-rendered. Label any JSON/CLI automation snippet as an illustrative structural spec unless an actual EffectCraft project or `--help` output is inspected in the workspace.
- **Exports & Lottie Parity Guardrail:** Specify H.264 MP4, ProRes (with alpha), PNG/TIFF/32-bit EXR sequences, GIF, or **Lottie** export. Whenever **Lottie** is requested alongside ProRes/MP4, split a pure-vector `MAIN_COMP_LOTTIE` branch (vector outlines, baked expressions, 2D scale camera proxy, zero adjustment layers/3D ray-traced lights/optical motion blur) sharing the same core vector precomps so raster/3D effects never break Lottie output.

### B. Adobe After Effects
- **Architecture:** Organize into `01_MAIN_COMP`, `02_SCENES` (precomps per beat), `03_ASSETS`, `04_AUDIO`. Drive camera moves via a 3D `CAM_CTRL` Null (separate X/Y/Z dimensions when arcing).
- **Graph Editor:** Give exact Speed Graph influence % (`80%` incoming for `expo.out` slams; `65%` both sides for A-to-B moves) and Value Graph overshoot peaks (`+4-6%` on hero landings).
- **Expressions:** Provide concise, paste-ready expressions (`loopOut("cycle")`, `wiggle()` on ambient nulls, `valueAtTime()` follow-through delays for staggered child layers, inertial bounce only on hero).
- **Polish:** Enable layer Motion Blur + Comp Motion Blur only on fast moves (`180 deg` shutter); include Essential Graphics/MOGRT bindings if reusable templates are requested.

### C. Rive (Interactive Vector Motion)
- **Deliverable Shift:** Replace linear Shot List with a **State Machine Spec**:
  - **Artboard & Hierarchy:** Vector groups, bones/constraints, clipping masks, feathering.
  - **Inputs:** Boolean (`isHovered`, `isActive`), Number (`progress 0-100`), Trigger (`onClick`, `onSuccess`).
  - **States & Transitions:** Idle loop, entry/exit timelines, transition durations (`150-350ms`), cubic interpolation curves, and blend states.
- **Handoff:** Export `.riv` plus an integration note naming every State Machine name and Input identifier for engineering.

### D. Cavalry (Procedural 2D)
- **System Spec:** Define the **Duplicator** layout (Grid/Linear/Point), **Behaviors** (Oscillator, Stagger, Spring, Noise), and **Falloffs** (Linear/Radial) that drive the whole system instead of hand-keyframing every copy.
- **Data Binding:** If data-driven/charts/templated, specify the CSV/JSON column schema and Index-mapped color/text arrays.

### E. Blender (3D Motion Design)
- **Scene & Camera:** Specify real-world scale, focal length (`50-85mm` for product polish, `24-35mm` for dramatic kinetic depth), depth of field (F-stop + focus empty), and 3-point/HDRI lighting mood.
- **Animation:** Translate easing to Graph Editor handle types (`Bezier`, `Back`, `Expo`) or procedural **Geometry Nodes** setups; keep camera rigs parented to an Empty (`CAM_RIG`) for smooth arcs.
- **Render & Output:** Specify Eevee (fast stylized) vs Cycles (photoreal), sample count, motion blur shutter, transparent film if compositing, and OpenEXR/MP4 output.

### F. DaVinci Resolve / Fusion
- **Node Flow:** Provide an ASCII node graph (`Background -> Text+/Loader -> Transform/DVE -> Glow/Blur -> Merge -> MediaOut`) matching each scene beat.
- **Timing & Easing:** Specify Fusion **Spline Editor** easing (`F9` smooth + custom handle tension) and Keyframe Stretcher bounds if building reusable Resolve Edit-page titles/macros.
