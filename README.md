# game-asset-strategy

An Agent Skill that helps AI coding agents decide **when to generate game art assets with code** versus **when to route them to specialized external tools or ready-made assets**.

## Installation

Install with the [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add dmpty/game-asset-strategy
```

You can also inspect available skills in this repository first:

```bash
npx skills add dmpty/game-asset-strategy --list
```

## What It Does

When building games, AI coding agents often waste time and tokens trying to hard-code organic characters, realistic props, or complex bespoke models—while underutilizing code's real strengths in shaders, lighting, procedural geometry, and atmosphere.

This skill gives the agent a focused decision framework and routing workflow:

1. **Four-Dimension Evaluation**: Evaluates each game asset by formulaic nature, human familiarity (uncanny risk), repetition vs. uniqueness, and camera distance/exposure.
2. **Three-Tier Asset Routing**: Separates assets into **Pure Code / Shaders**, **Hybrid (Code + Textures)**, and **Specialized Tools / Ready-Made Assets**, while guarding against real-time tool pitfalls (such as Blender Python primitive sculpting for organic models or using 2D video output as 3D entities).
3. **External Tool & API Key Check**: Whenever an asset is unsuitable for code generation, the agent checks for user-provided external tools or credentials (e.g., Tripo, Meshy, image generators, or local asset packs) before proceeding, and asks the user how to proceed if none are available.

## Repository Structure

```text
game-asset-strategy/
├── LICENSE
├── README.md
└── skills/
    └── game-asset-strategy/
        └── SKILL.md
```

## License

[MIT](./LICENSE)
