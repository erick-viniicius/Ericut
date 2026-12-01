# Ericut
Automated short- and long-form gaming video editor powered by knowledge-guided agents, pacing logic, and a deterministic FFmpeg pipeline.



# Automated Gaming Short & Long-Form Video Director

An automated video editing and motion-graphics pipeline for gaming content (shorts, reels, and long-form highlights), designed around **agentic decision-making guided by domain knowledge and style sheets** rather than rigid rules or massive monolithic prompts.

## Core Idea

Generic auto-clippers often produce soulless cuts or require heavy manual timeline work. This project separates **editorial discernment** from **deterministic rendering**:

1. **Pre-loaded Domain Knowledge (`style_sheet.md`, `catalogo_referencias.md`, `mapa_setup_obs.md`)**: Gives editing agents explicit context on pacing, visual hierarchy, safe zones, audio tracks, and sound/motion triggers so they make context-aware choices instead of blind cuts.
2. **Multi-Track Audio & Pacing Logic**:
   - **Mic track**: trims dead air above threshold with safe padding and feeds speech/caption timing.
   - **Game audio & combat context (*Clutch Guard*)**: prevents cutting active fights even during quiet mechanical focus, and applies speed-ramping on empty traversal.
3. **Frame-Accurate Action & Motion FX**:
   - **Kill / Impact sync**: aligns micro-blur, highlight zoom, border glow, and SFX cues to exact action frames.
   - **Contextual overlays**: skillshot/target framing, callout cards, suspense stingers, and dynamic kinetic captions.
4. **Deterministic Render Pipeline (PowerShell + FFmpeg + ASS)**: Compiles storyboards, subtitles, and filter graphs cleanly with reproducible outputs (`1080x1920`, `60fps`, `h264_nvenc`).

## Repository Structure (Work in Progress)

- `docs/` or `references/` — Style rules, motion catalogs, SFX mappings, and layout geometry specs
- `pipeline/` — Storyboard-to-filter builders and PowerShell/FFmpeg execution scripts
- `examples/` — Sample storyboards and configuration templates

## Roadmap

- [x] Define vertical layout separation (fixed top zone vs. dynamic gameplay zone) and multi-track audio rules
- [x] Catalog core editing patterns, pacing rules, and SFX/motion triggers
- [ ] Generalize game-agnostic scene & action detectors across multiple titles (shorts & long-form)
- [ ] Build automated storyboard generation and filter-graph assembly scripts
- [ ] Publish open templates, sample configs, and documentation for creators and developers
