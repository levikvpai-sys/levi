# Blender: what to bring in, and how

What the person must supply, which format each asset should arrive in, and what to fix after import.

Verification: the Blender manual and API pages could not be opened while this was written. Format and release facts come from search excerpts of official pages; the operator names and the clean-up steps are standard practice recalled from memory. Check an operator exists in the connected Blender version before relying on it.

## What the person supplies before a shot

1. **Product photos:** front, back, both sides, top and three-quarter, in neutral light on a plain background. One real dimension in millimetres. A CAD file if one exists.
2. **Logo as SVG** with text converted to outlines, and label artwork flat at print resolution.
3. **Brand colours as hex,** with each finish named: matte, gloss, metal, glass.
4. **Font files,** with their licence.
5. **Format:** aspect ratio, resolution, frame rate, length of each shot, delivery codec.
6. **Camera:** the move, described by its start and end framing, a focal length, and a reference clip.
7. **Light and mood:** reference frames; an HDRI or location photos if the shot must match a place.
8. **For work over real footage:** the original files (not recompressed), camera, lens, sensor size, frame rate, colour profile or LUT.
9. **Legal:** approved wording, things that must not appear, which assets need a commercial licence.
10. **Approval gates:** clay animatic, then one look frame, then the final render.

Without items 1 to 3 a hero product cannot be accurate. Say so instead of guessing.

## Formats

| Format | Use it for | Import operator |
|---|---|---|
| glTF / GLB | default for generated and web assets: materials and textures in one file | `bpy.ops.import_scene.gltf` |
| USD / USDZ | multi-asset scenes, studio and Apple pipelines | `bpy.ops.wm.usd_import` |
| FBX | rigs and animation (Mixamo) | `bpy.ops.wm.fbx_import` (new), `bpy.ops.import_scene.fbx` (old) |
| OBJ | static mesh with an `.mtl` | `bpy.ops.wm.obj_import` |
| Alembic | baked animation and simulation caches | `bpy.ops.wm.alembic_import` |
| STL | CAD and print geometry, no UVs or materials | `bpy.ops.wm.stl_import` |
| PLY | scans, point clouds, Gaussian splats (Blender 5.3) | `bpy.ops.wm.ply_import` |
| SVG | logos | `bpy.ops.import_curve.svg` |
| Images, video | image planes, video textures | `bpy.ops.image.import_as_mesh_planes` |
| HDRI (`.exr`, `.hdr`) | lighting | World > Environment Texture |

Fonts: `bpy.data.fonts.load()` onto a Text object, then convert to mesh.

## After every import

- **Scale.** FBX is in centimetres (errors of 100 times are common). STL and OBJ carry no unit. SVG arrives tiny at the origin. Scale to the supplied real dimension.
- **Axis.** Blender is Z up. glTF is Y up and converted for you; check the others.
- **Transforms.** Apply rotation and scale before modifiers, bevels or physics.
- **Textures.** OBJ and FBX point at external files: run `bpy.ops.file.find_missing_files`, then `bpy.ops.file.pack_all()`.
- **Colour space.** Base colour and emission are sRGB. Roughness, metallic, normal, ambient occlusion and displacement are Non-Color. A packed glTF texture is red occlusion, green roughness, blue metallic.
- **Normals.** Blender expects OpenGL normal maps. For a DirectX map, invert the green channel.
- **Assert.** Print object dimensions, material count and `image.has_data` for each texture, and read the output before moving on.

## Logos and real products

- **Logo:** import the SVG, extrude and add a small bevel on the curve, convert to mesh, fix n-gons, scale to a real width. Convert the brand hex from sRGB to linear before using it as a colour.
- **Hero product:** model from dimensioned orthographic photos, or from CAD converted to STL, OBJ or USD.
- **Labels:** flat artwork on its own UV island, or a decal plane held on with Shrinkwrap. Never generate label text with AI.
- **Scans:** import as OBJ, PLY or GLB, then decimate and remove the baked lighting.
- **Gaussian splats:** native in Blender 5.3, and reported as not fully correct in render. Backgrounds only.

## AI-generated 3D

Versions change fast and published comparisons are mostly from vendors. No neutral benchmark was found.

| Tool | Reported strengths | Licence, per third-party summaries |
|---|---|---|
| Meshy | quad topology option, pose control | free tier CC BY 4.0, paid plans own the output |
| Tripo | fast, light clean topology | free tier non-commercial, paid commercial |
| Rodin (Hyper3D) | quad or triangle output, PBR | commercial on paid plans |
| Hunyuan3D | high detail, PBR | community licence excludes the EU, UK and South Korea |
| TRELLIS.2 | PBR, runs locally on a 24 GB GPU | MIT |

Read the licence on the vendor's own page before a paid job.

**Input image:** one subject on a plain white or transparent background, filling most of a frame of 1024 px or more, evenly lit with no hard shadows. Give front, back and side views for a product: an unseen side is invented.

**Clean-up:**

1. Scale to the real dimension, set the origin to the base, apply transforms
2. Merge by distance, recalculate normals, shade smooth
3. Decimate, or ask the generator for quads; retopologise by hand only for a deforming mesh or a hero close-up
4. Fix the material: the base colour usually has lighting baked in, roughness is flat, metallic is wrong
5. Rebuild every label and logo from vector

Use generated meshes for background and mid-ground props. Model the hero product.

## Matching footage, and Blender as control for AI video

- **Still plate:** match the camera with fSpy (check it works with the Blender version in use).
- **Moving plate:** track and solve in the Movie Clip Editor. Set sensor width and focal length from the camera first; match frame rate and resolution exactly.
- **Light:** an HDRI from the location is accurate; one estimated from the plate is only plausible.
- **Shadows:** Cycles shadow catcher on a ground plane, multiplied over the plate.
- **Colour:** composite in scene-linear and apply the view transform once. Use the Standard view transform when the plate must pass through unchanged.

For a hybrid shot, the most controllable route is: render a clay or textured animatic with the final camera, repaint the first and last frames with an image model, then generate between them with a first-and-last-frame or reference-video model. Product shape and text drift in video-to-video, so composite the real Blender render of the product on top for hero shots. This route is reasoned from how the models work; no direct test was found.

## Asset sources and licences

| Source | Terms |
|---|---|
| Poly Haven, ambientCG | CC0. Trademarks on depicted objects are not cleared |
| BlenderKit | commercial use allowed, no reselling as assets |
| Sketchfab | set per asset: CC0 and CC BY are fine (BY needs a credit), NC is not, ND forbids changes, Editorial is never for advertising |
| Mixamo | royalty-free including commercial; no redistribution of raw assets |
| Quixel / Fab | sources conflict: check the licence on the listing |

Keep a log for each asset: source, licence, date.
