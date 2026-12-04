# 6-Pillar Motion Critique Rubric

Use this rubric in Phase 5 to critique any rendered clip, contact sheet, style frame, or preview regardless of software.

## 1. Evidence Gathering by Target

- **Givemotion:** Run `npx givemotion check <file>` and `npx givemotion review <file>` (or `still` at critical timestamps) and inspect contact sheets / `beats.png`.
- **HyperFrames / Remotion / Web:** Render key timestamps (Frame 0, mid-entrance, settle hold, transition midpoint, end card) or scrub exported preview frames.
- **GUI Software (EffectCraft, After Effects, Rive, Cavalry, Blender, Fusion):** Inspect user-provided video, frame stills, or screen captures at the critical beats listed in `motion-brief.md`.

Never guess visual quality from code or descriptions alone—state clearly what was visually verified vs inferred.

## 2. Scoring Matrix (1-5 per Pillar)

| Pillar | 5 (Studio Ready) | 3 (Acceptable Draft) | 1 (Failing / P0) |
|---|---|---|---|
| **1. Hook & Frame 0** | Immediate visual presence at `0.0s`, moving by `0.3s`, clear promise by `~1.0s` | Opens cleanly but takes `>1.0s` to engage | Empty/blank opening or sluggish fade-in |
| **2. Visual Hierarchy** | One unmistakable focal point per moment; hero `>=1.6x` support; mobile-legible | Readable, minor competition between hero and secondary text | Cluttered, competing focal points, tiny or clipped text |
| **3. Timing & Reading Holds** | Every text/hero holds `>= 1.0s + 0.25s/word`; lively beat cadence; no frozen holds | Mostly readable; 1-2 rushed beats or slightly long static hold | Text vanishes unread (`<1.0s`), or frozen `>2.0s` dead holds |
| **4. Easing & Continuity** | Curves match intent (enter/move/exit/ambient); scenes hand over smoothly ("things from things") | Functional motion; occasional generic fade or uniform ease | Robotic linear/identical easing, abrupt pops, ghosted text crossfades |
| **5. Brief & Brand Fidelity** | Exact palette roles, fonts, copy, aspect ratio, safe zones, and signature idea | Minor drift in spacing, accent restraint, or beat timing | Wrong copy, broken safe zones, off-brand palette, or ignored brief |
| **6. Polish & Anti-Slop** | Clean framing, secondary detail enhances hero, zero clipping/overlap artifacts | Minor visual seams or slightly busy background accents | Effects obscuring text, cut-off edges, template/PowerPoint feel |

**Pass Bar:** Every pillar `>= 4`, zero `P0` defects.

## 3. Severity Tiers

- **P0 (Blocker — must fix before delivery):** Unreadable/clipped text, ghosted overlapping copy, broken safe zones, wrong copy/logo, missing beat, or broken render/sync.
- **P1 (Craft Defect — fix in current pass):** Frozen holds, robotic/uniform easing, weak Frame 0, effects crossing hero typography, abrupt unmotivated cuts, or weak hierarchy.
- **P2 (Polish — fix if time allows):** Micro-stagger tweaks, secondary shadow/sheen refinement, subtle camera breathing, or tighter action overlap.

## 4. Critique Output Format

Always present critiques in this exact structure:

```markdown
## Motion Critique: [Project Title]

### Scoreboard
- Hook & Frame 0: X/5
- Visual Hierarchy: X/5
- Timing & Reading Holds: X/5
- Easing & Continuity: X/5
- Brief & Brand Fidelity: X/5
- Polish & Anti-Slop: X/5
- Overall Verdict: [Pass / Revise — reason]

### Top Ranked Timestamped Fixes (Max 5)
1. **[P0] @ 00:04.2 — [Short Fault Name]:** [What is visibly wrong] -> **Fix:** [Concrete, tool-appropriate change with exact timing/value]
2. **[P1] @ 00:00.0 — [Short Fault Name]:** ...
3. ...

### Verified vs Unverified
- Visually inspected: [list frames/clips/tools checked]
- Not yet verified: [e.g., audio sync, mobile 9:16 crop, final MP4 encode]
```
