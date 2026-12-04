# motion-dosign

Tool-agnostic professional motion designer and creative director skill for AI coding agents.

Directs motion graphics and video projects end-to-end across code engines (**Givemotion**, **HyperFrames**, **Remotion**, **GSAP/WebGL**) and GUI software (**EffectCraft**, **Adobe After Effects**, **Rive**, **Cavalry**, **Blender**, **DaVinci Resolve / Fusion**).

## What It Does

1. **Adaptive Studio Intake** — Interviews only for missing brief essentials (goal, format/duration, references, audio/pacing, target software).
2. **Multi-Platform Reference Research & Concept Pitching** — Searches and tears down references from YouTube, TikTok, Vimeo, Motionographer, Behance, Dribbble, and Awwwards into actionable motion principles (or pitches 2-3 creative directions when no reference is supplied).
3. **Direction Lock (`motion-brief.md`)** — Locks creative direction, motion language, audio/beat map, shot list table, and target tool handoff plan before production.
4. **Target Tool Handoff** — Delegates syntax to installed engine skills (such as `givemotion`), maps tokens/timelines for code engines, or produces a build-ready GUI production pack (comp specs, layer hierarchy, graph curves, expressions, export checklist).
5. **6-Pillar Motion Critique** — Reviews rendered outputs or preview frames and outputs ranked, timestamped fixes.

## Install

```bash
npx skills add NotLeji/motion-dosign
```

Or symlink manually:

```bash
ln -s /path/to/motion-dosign/skills/motion-dosign ~/.agents/skills/motion-dosign
```

## Structure

```text
skills/motion-dosign/
├── SKILL.md
└── references/
    ├── motion-craft.md
    ├── genres.md
    ├── tool-picker.md
    ├── critique-rubric.md
    └── targets/
        ├── code-engines.md
        └── gui-software.md
```
