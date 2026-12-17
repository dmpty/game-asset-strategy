---
name: game-asset-strategy
description: >-
  Decide whether a game art asset should be generated with code/shaders or delegated
  to specialized external tools and ready-made assets. Use before creating, modeling,
  texturing, or sourcing visual assets for a game so code focuses on math-driven and
  stylized elements while organic or high-familiarity assets are routed to external
  3D/2D generation tools (e.g., Tripo, Meshy) or pre-made libraries.
license: MIT
---

# Game Asset Strategy

Before generating or coding visual assets for a game, evaluate each asset to decide whether it should be built in code or produced with specialized tools / ready-made assets.

## 1. Four-Dimension Evaluation

Assess each game art asset against four criteria:

1. **Formulaic vs. Organic**
   - **Code excels**: Elements governed by math, physics, or shaders (waves, distance fog, lighting, particle systems, procedural terrain).
   - **Avoid code**: Organic shapes without clean mathematical definitions (human faces, anatomy, animals, natural cloth folds).
2. **Human Familiarity (Uncanny Risk)**
   - **Code excels**: Fictional, abstract, or stylized subjects (spaceships, sci-fi structures, beacons, low-poly architecture) where small imperfections read as intentional style.
   - **Avoid code**: Everyday subjects the human eye knows intimately (faces, hair, walking gaits, realistic props alongside human-scale characters), where minor inaccuracies immediately look fake.
3. **Repetition vs. Uniqueness**
   - **Code excels**: Parametric or mass-repeated assets (forests, starfields, modular track beams, waves).
   - **Avoid code**: Rooms full of distinct, one-off bespoke props and clutter.
4. **Camera Distance & Exposure**
   - **Code excels**: Distant, fog-obscured, or fast-moving elements where simple geometry holds up.
   - **Avoid code**: Close-up hero assets inspected slowly or up close.

## 2. Asset Routing Matrix

Route each asset into one of three categories:

| Category | Typical Game Assets | Strategy |
| :--- | :--- | :--- |
| **Pure Code / Shaders** | Water, sky, lighting, fog, rain/snow/fire, particles, spell VFX, procedural mountains/terrain, sci-fi vehicles & structures, stylized/low-poly modular geometry | Generate directly in code and shaders. |
| **Hybrid (Code + Textures)** | Skyboxes, rocks, walls, ground surfaces, distant backdrops | Build simple structural geometry in code and apply generated or external 2D textures. |
| **Specialized Tools / Ready-Made Assets** | Realistic humans, faces, hair, character animations, animals, realistic clothing, close-up everyday props | Do not hand-code geometry. Generate via specialized tools or import pre-made assets (GLTF/GLB, FBX, animation packs); use code only for loading, integration, and lighting. |

### Tool Boundary Pitfalls

- Do not use code-driven Blender Python scripts to assemble organic characters, creatures, or plants from primitives, and do not rely on Blender offline ray-tracing effects for real-time game engines.
- Do not treat 2D video-generation output as a multi-angle 3D game asset.

## 3. Execution Flow for Non-Code Assets

When an asset falls into **Specialized Tools / Ready-Made Assets** (or requires generated textures in **Hybrid**), follow these steps instead of brute-forcing it in code:

1. **Check Available Tools & Credentials**: Inspect the environment (environment variables, config files, available MCP servers/CLIs, workspace asset folders, and conversation context) to see whether the user has provided external asset-generation tools or API keys — such as 3D model generation APIs (e.g., Tripo, Meshy, Rodin), 2D image/texture generators, or local asset libraries.
2. **Delegate When Available**: If a matching tool, API key, or ready-made asset is available, use it to produce or load the asset, and limit code to importing, rigging/placement, and lighting integration.
3. **Pause and Confirm When Unavailable**: If no specialized tool, API key, or ready-made asset is present, stop before writing fallback geometry. List the specific assets that are unsuitable for code generation and ask the user whether they want to:
   - Provide a specialized tool or API key (e.g., Tripo),
   - Supply ready-made external assets, or
   - Adjust the asset's art direction or framing (e.g., stylized, non-human, or distant) so it fits code generation.
