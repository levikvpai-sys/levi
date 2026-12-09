# Blender: the 3D layer

How the agent gets control of Blender, how to work so each step is checked, and the settings that decide whether a render looks professional. What to import and how is in [blender-assets.md](blender-assets.md).

Verification: the MCP for Blender and Blender Skills facts were read from their repositories on 9 December 2026. The official Blender Lab server and Blender 5.x release facts come from search excerpts. The working method, render settings and API notes are recalled practice, not re-checked against the 5.3 documentation, so guard version-specific code with `bpy.app.version`.

## Four ways to control Blender

| Route | Needs | Best for |
|---|---|---|
| **A connected Blender bridge** (for example a Kolbo connector's `blender_*` tools) | Blender open on the user's computer with that service's extension signed in | works from a cloud session; structured operations, scene inspection, viewport capture, import from the media library, managed renders |
| **MCP for Blender** (`ahujasid/blender-mcp`, package `mcp-for-blender`) | Blender open on the same machine as the agent | the richest tool set: `execute_blender_code`, `get_scene_info`, `look`, asset search and import, 3D generation |
| **Official Blender Lab MCP server** | Blender 5.1 or later, installed as an extension | the server behind Claude's Blender connector; tool names not confirmed here |
| **Headless command line** | Blender installed, no window | final renders and batch jobs, with no timeout |

Pick one live route per Blender. MCP for Blender and the official server both default to port 9876 and must not run together. A second client on the same port breaks the connection.

Recommended split: build and check interactively through a live route, then run final renders as a detached headless process. A live route has a response timeout (180 s in MCP for Blender), so a long render inside it will fail.

### Route notes

**Connected bridge.** List sessions first; with none listed, Blender is not open or the extension is not signed in, and nothing else will work. Prefer the structured operations (create, transform, material, modifier, camera, keyframe) and fall back to Python only for what they cannot do. Python runs with full authority on the user's machine: show the exact code and its purpose, and expect an approval prompt inside Blender. Managed animation renders may be capped (250 frames in one such service).

**MCP for Blender.** Tools: `execute_blender_code`, `get_scene_info` (with `fields`, `query`, `root`, `limit`), `look` (modes `viewport`, `camera`, `angles`, `frames`; shading `rendered`, `material`, `solid`, `wireframe`, `xray`), `search_assets` and `import_asset` (Poly Haven, Sketchfab, Poly Pizza), `generate_3d` (Tripo, Hunyuan3D, Rodin, Meshy). `BLENDER_MCP_SAFE_MODE=1` blocks file, network and process access from scripts. The socket has no authentication: keep it on localhost. The first command sometimes fails; retry once. Ask Poly Haven for 1k or 2k files, larger ones freeze the interface. It refuses to start under `blender -b`.

**Headless.** Arguments run in order, so the render flag goes last.

```bash
blender -b shot.blend -E CYCLES -o //out/sh010_#### -F OPEN_EXR_MULTILAYER -s 1 -e 120 -a -- --cycles-device OPTIX
blender -b shot.blend -P build.py --python-exit-code 1 -- --arg value
```

Cycles needs no display and no GPU. EEVEE needs a GPU context and is fragile on servers, so render headless with Cycles. Viewport capture does not work with `-b`. Read script arguments with `sys.argv[sys.argv.index('--')+1:]`.

## Working method

1. **Inspect first.** Read the scene (objects, collections, render settings) before changing anything.
2. **Ask the user to save.** Then save incremental copies yourself as you go.
3. **One small step per call.** Each script does one thing and can be run again safely: `bpy.data.objects.get(name)` before creating.
4. **Name everything** and put objects in collections. Keep the pack's prefixes: `COL_` collections, `SM_` meshes, `CAM_` cameras.
5. **Look after every step.** Capture the viewport or the camera view and read it. Never chain five steps blind.
6. **Data over operators.** Use `bpy.data`, `bmesh` and `matrix_world`. Where an operator is unavoidable, wrap it in `bpy.context.temp_override(...)`.
7. **Real units.** Check `scene.unit_settings.scale_length == 1.0`, build at true size, apply scale before modifiers or physics.
8. **Gate the expensive work.** Clay animatic for timing and camera, then one look frame for light and material, then the full render. Get approval at each gate.

Act through the connection. Do not write out menu clicks for the user to perform.

## API changes that break old scripts

- Principled BSDF sockets were renamed in 4.0: `Subsurface Weight`, `Specular IOR Level`, `Transmission Weight`, `Coat Weight`, `Sheen Weight`, `Emission Color`. Emission strength defaults to 0.
- The EEVEE engine id was `BLENDER_EEVEE_NEXT` in 4.2 to 4.5 and is `BLENDER_EEVEE` again in 5.x. A tool that still lists the old id decides which one to send.
- EEVEE lost its Bloom and screen-space reflection switches in 4.2. Use `scene.eevee.use_raytracing` and a Glare node in the compositor.
- AgX is the default view transform since 4.0. Filmic is legacy.
- Actions have slots since 4.4, and 5.0 removed `action.fcurves`. `obj.keyframe_insert` still works.
- Grease Pencil was rewritten in 4.3.
- The 5.0 compositor uses `scene.compositing_node_group`, not `scene.node_tree`.

## Render settings for a film or commercial look

**Cycles**

| Setting | Value |
|---|---|
| Samples | 512 to 1024; 2048 or more for volumes and caustics |
| Adaptive sampling | on, threshold 0.01 |
| Denoiser | OpenImageDenoise, input passes albedo and normal, prefilter accurate |
| Bounces | max 12, diffuse 4, glossy 4 to 8, transmission 12, transparent 8 or more |
| Indirect clamp | 10; caustics off unless they are the point of the shot |
| Persistent data | on for animation |

Use enough samples that the denoiser does not flicker from frame to frame.

**Colour, motion, format**

- View transform AgX, look `AgX - Base Contrast` or Medium High Contrast; set exposure there
- Motion blur on, shutter 0.5 (a 180 degree shutter)
- Frame rate and resolution equal to the film's, at 100 percent
- `film_transparent` when the render will be composited

**Output**

- Render frames, never a video file, so a failed job resumes where it stopped
- Masters: multilayer EXR, 16-bit, DWAA or ZIP. These stay scene-linear
- Previews: PNG
- Encode: `ffmpeg -framerate 24 -i f_%04d.png -c:v libx264 -crf 16 -pix_fmt yuv420p out.mp4`, or ProRes with `-c:v prores_ks -profile:v 3`
- Passes for compositing: depth, mist, normal, cryptomatte object and material. The vector pass cannot be combined with motion blur

**Time.** Rough guide, not benchmarked: 1080p at 512 samples on a high-end GPU is 10 to 60 seconds a frame for a product shot and 2 to 10 minutes with interiors, volumes or hair. 4K is about four times that. Ten seconds at 24 fps is 240 frames. CPU only is 10 to 30 times slower. Say the estimate before starting.

## Camera and light

- **Lens:** 24 to 35 mm wide, 50 mm normal, 85 to 100 mm for products and faces. Sensor width 36 mm for full frame.
- **Depth of field:** on, focused on an object; f/1.8 to f/4 for a hero shot, f/8 and up for a pack shot.
- **Moves:** an empty with a Track To constraint; slow, eased, one move per shot.
- **Key:** an area light about 45 degrees off the camera axis and above; larger size means softer light.
- **Fill:** a quarter to an eighth of the key. **Rim:** behind the subject at one to two times the key.
- **Colour temperature:** 3200 to 6500 K.
- **HDRI:** Environment Texture into Background, with a Mapping node to rotate it. Hide it from the camera with `film_transparent` when only its light is wanted.
- **Light linking** (Cycles, 4.0 and later) to light one object without touching the rest.
- **Atmosphere:** a cube with a Principled Volume, density 0.01 to 0.05. Budget two to four times the render time.

## Blender Skills pack

`arjun988/blender-skills` (version 1.3.0, MIT) is 94 skill folders and about 175 reference files. Start at `blender-director`, which routes to the rest.

| Group | Count | Examples |
|---|---|---|
| Orchestration | 1 | `blender-director` |
| Modelling | 9 | `hard-surface`, `prop-artist`, `vehicle-artist`, `character-artist` |
| Production | 8 | `sculpting`, `retopology`, `uv-workflow`, `materials`, `lookdev` |
| Technical | 9 | `geometry-nodes`, `lighting`, `camera-cinematography`, `rendering`, `compositing`, `animation`, `rigging` |
| Pipeline | 12 | `scene-assembly`, `set-dressing`, `qa-review`, `archviz`, engine exports |
| Styles, worlds, genres, eras | 55 | `realistic-style`, `lowpoly-style`, `painterly`, `noir`, `stop-motion-craft` |

What to know before leaning on it:

- Most of the 94 are style and genre direction, not technical procedure.
- It is written for game assets (triangle budgets, engine exports). For film, take modelling, look and render skills and skip the exports.
- It names the old MCP: read `blender-mcp` as `mcp-for-blender`, "Connect to Claude" as "Start MCP Server", and `get_viewport_screenshot` as `look`.
- Its EEVEE table describes EEVEE before 4.2. Its Cycles guidance is sound.

**Pipelines for film inserts**

- Product or prop: `blender-director` > `hard-surface` or `prop-artist` > `materials` > `lookdev` > `lighting` > `camera-cinematography` > `animation` > `rendering`
- Environment: `blender-director` > a style skill > `environment-artist` > `scene-assembly` > `set-dressing` > `lighting` > `camera-cinematography` > `rendering`
- Match a frame from the film: reference image > camera match > geometry in tiers > materials > lighting > capture-and-compare loop

## Matching a styled film

- Choose the style skill nearest the film: `painterly` or `hand-painted` for painting styles, `stop-motion-craft` for miniatures, `vector` or `minimalist` for graphic styles, `lowpoly-style` for a clean explainer
- Take the palette from the film's `STYLE.md` for materials and world colour
- Keep inserts short: two to five seconds
- For a stylised insert that must render fast, EEVEE on a machine with a display is fine; Cycles when the look needs real light
