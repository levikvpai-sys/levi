# Blender Skills: the 3D layer

94 skills that turn the agent into a technical art team working inside a live Blender session through the Blender MCP server. They were written for game and asset production, so for film work take the modelling, look and render skills and skip the engine export ones.

## Before any Blender work

- Blender is open, the addon shows Connected, and "Get the current Blender scene info" returns a scene
- The user has saved their `.blend`: `execute_blender_code` runs arbitrary Python
- Only one MCP client is connected
- If the first call times out, retry once

Always act through MCP. Do not write out menu steps for the user to click.

## Skill map

| Group | Skills |
|---|---|
| Orchestration | `blender-director` (always start here) |
| Modelling | `blender-modeler`, `hard-surface`, `prop-artist`, `vehicle-artist`, `environment-artist`, `vegetation-artist`, `character-artist`, `creature-artist`, `character-archetypes` |
| Production | `sculpting`, `retopology`, `uv-workflow`, `materials`, `texture-workflow`, `hair-groom`, `cloth-sim`, `lookdev` |
| Technical | `geometry-nodes`, `lighting`, `camera-cinematography`, `rendering`, `compositing`, `animation`, `rigging`, `vfx-fx`, `physics-sim` |
| Pipeline | `procedural-modeling`, `scene-assembly`, `set-dressing`, `asset-optimization`, `lod-pipeline`, `collision-proxy`, `export-pipeline`, `unity-export`, `unreal-export`, `godot-export`, `qa-review`, `archviz` |
| Core styles | `horror-style`, `psx-horror-style`, `lowpoly-style`, `anime-style`, `voxel-style`, `isometric-style`, `stylized-style`, `realistic-style` |
| Extended styles | cartoon, comic-book, manga, pixel-art, hand-painted, painterly, stop-motion-craft, chibi, noir, minimalist, vector, retro-8bit, retro-16bit, hd-2d, frutiger-aero |
| Worlds and moods | fantasy, sci-fi-punk, historical, apocalypse, biome, cozy-wholesome, dark-gritty, dream-surreal, neon-retrofuturism, brutalist |

There are also horror packs, genre direction skills and a console-eras skill. The complete list is in the repo's `SKILLS_GUIDE.md`.

## Pipelines for film inserts

These are adapted from the repo's asset pipelines, with the game export steps replaced by lighting, camera and render.

**Product or prop shot**
`blender-director` > `hard-surface` or `prop-artist` > `materials` > `lookdev` > `lighting` > `camera-cinematography` > `animation` > `rendering`

**Environment or establishing shot**
`blender-director` > a style skill > `environment-artist` > `scene-assembly` > `set-dressing` > `lighting` > `camera-cinematography` > `rendering`

**Character moment**
`blender-director` > `character-artist` > `sculpting` > `retopology` > `uv-workflow` > `texture-workflow` > `rigging` > `animation` > `lighting` > `rendering`

**Match a reference frame from the film**
`blender-director` > reference image match > camera match > geometry in tiers > materials > lighting > screenshot compare loop > validation checklist. Use this when a 3D insert has to sit inside a styled film: feed it a still from the Lemo-Opuscar storyboard.

## Matching the film

- Pick the Blender style skill closest to the film's style: `painterly` or `hand-painted` for painting styles, `stop-motion-craft` for miniature looks, `vector` or `minimalist` for graphic styles, `lowpoly-style` for a clean explainer
- Set render resolution and frame rate to the film's values (1920x1080 at 24 fps unless the film says otherwise)
- Take the palette from the film's `STYLE.md` and apply it to materials and world colour
- Keep inserts short: two to five seconds each

## Rendering

The skills pack does not prescribe a render command; the `rendering` and `compositing` skills carry the detail. For a film insert:

- Render an image sequence (PNG) rather than a video file, so a failed frame does not cost the whole shot
- Render one still first and compare it with the film's storyboard frame before rendering the range
- Use Eevee for stylised inserts and speed, Cycles only when the look needs it
- Write frames into the film's folder, then hand the sequence to the film as footage

## Naming

Follow the pack's convention: collections prefixed `COL_`, meshes prefixed `SM_`.

## Limits

- Needs a desktop session with Blender open. Background or headless use is not documented by the pack.
- Optional asset sources (Sketchfab, Hyper3D, Hunyuan3D) need API keys set in the addon preferences. Ask before using them, and check each asset's licence.
