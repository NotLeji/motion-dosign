# Universal Tool-Picker Matrix

Consult this matrix in Phase 1, Phase 2, or Phase 4 whenever the user has not chosen a tool yet or asks for a recommendation.

| Tool | Category | Best Fit | Key Strength | Watch-Out |
|---|---|---|---|---|
| **Givemotion** | Code (HTML/CSS/JS) | Promos, kinetic type, UI demos, charts, explainers, 9:16 social | Zero-boilerplate single HTML file, built-in GSAP-like `gm.timeline`, morph/camera presets, `check`/`review`/`still` CLI | Best for 2D/2.5D/WebGL web primitives, not heavy cinema 3D VFX |
| **HyperFrames** | Code (HTML/CSS/JS) | Deterministic web-to-video pipelines, multi-library (GSAP/Anime/Lottie/Three.js/TypeGPU), style remakes | Open-source deterministic FFmpeg pipeline with pluggable web animation runtimes | Requires HyperFrames project/CLI setup |
| **Remotion** | Code (React/TS) | Data-driven/templated videos, dynamic SaaS personalized video, React UI showcases | Full React component reuse, programmatic rendering at scale, `<Sequence>` frame precision | Heavier Node/React scaffolding for one-off art-directed pieces |
| **GSAP / WebGL / Three.js** | Code (Interactive Web) | Live web heroes, scroll-driven stories, interactive product pages | Real-time browser interaction (`60fps`), responsive breakpoints | Not a video renderer unless paired with capture/export pipeline |
| **EffectCraft** | GUI (Open-source Rust) | Cross-platform (Linux/Win/Mac) After Effects-style 2D/3D compositing, VFX, Lottie export | Free Apache-2.0 AE alternative with value/speed graphs, 3D lights/cameras, JS expressions, readable JSON + CLI automation | Newer ecosystem than AE; fewer third-party commercial plugins |
| **After Effects** | GUI (Compositor) | Broadcast/agency motion design, complex typography, plugin-heavy VFX, MOGRTs | Industry-standard graph editor, massive plugin/script ecosystem | Paid, Windows/macOS only, heavy manual setup |
| **Rive** | GUI (Interactive Vector) | App/game UI micro-interactions, state-driven characters/icons | Lightweight runtime `.riv` files with real-time state machines | Built for interactive states, not long linear video edits |
| **Cavalry** | GUI (Procedural 2D) | Generative/data-driven 2D motion, geometric patterns, kinetic grids | Fast procedural duplicators, falloffs, and CSV/JSON binding | 2D-focused; less suited for traditional video compositing |
| **Blender** | GUI (3D) | Product 3D renders, cinema lighting, camera flythroughs, Geometry Nodes | Full photoreal/stylized 3D pipeline, free/open-source, Linux-native | Slower iteration & render cost for pure 2D typographic videos |
| **DaVinci Resolve / Fusion** | GUI (Edit + Nodes) | Live-action + motion graphics finishing, color grading, node VFX | Best-in-class color/edit + integrated Fusion compositor | Node graph learning curve for layer-based motion designers |

**Recommendation Rule:** Pick **one clear primary** matched to the user's OS, installed tools, and project genre, plus one fallback if relevant.
