# Blender-edit: Wren's lean Blender (Wren v25, 2026-12-03)

Companion to [App---build](https://github.com/camaresh197-sudo/App---build) (Hula Vaquero). Also kept there as `tools/wb/`.

Blender cut down to what Wren actually uses in the sandbox: open and save `.blend`, bmesh and mathutils,
Cycles CPU and Workbench renders, and glTF export. One setup script and one CLI, so the same jobs stop
being rewritten each session (`tools/hero_rig/` holds 120+ one-off scripts).

## Setup (once per sandbox, about 30 s)
    bash setup.sh
Installs `bpy==5.3.0` on Python 3.13 (the same build CI uses), strips the parts below, then runs a self-test
(render plus GLB export). Measured 2026-12-03: 918 MB down to 802 MB; self-test 0.4 s.

Removed: every built-in add-on except Cycles and glTF (FBX, BVH, SVG, Rigify, pose library, node wrangler,
VR, Hydra, extensions), the USD, MaterialX, OpenVDB and OSL Python bindings, the brush and node asset library,
script templates, and the CUDA, HIP and SYCL denoisers. Kept on purpose: the oneAPI, HIP-RT and SYCL Cycles
libraries (linked into bpy itself; removing them breaks `import bpy`), fonts, colour management, studio lights.

## Use
    W="python3.13 -I wb.py"   # run from App---build so blender/... paths resolve
    $W info    blender/character_rigged.blend     # one-line totals + only what needs a look (~320 chars); --full lists every object (~9,000)
    $W render  blender/character_rigged.blend     # game, portrait, side, back + one sheet PNG, Cycles 16 spp, 600 px
    $W measure blender/character_rigged.blend --bones uarm_l,uarm_r   # mm, with left/right mirror error
    $W export  blender/character_rigged.blend out.glb                 # byte-identical to tools/blend_to_glb.py
    $W pen     blender/character_rigged.blend INNER OUTER             # BVH ray-parity penetration count

Lighting is the game's, copied from App---build `godot/hula/scripts/hero3d.gd` `_world()`: sun 1.25, warm fill 0.38, blue ambient 0.55,
no shadows, linear tonemap (Blender "Standard"), direct light only. `game` and `portrait` use the game's two cameras.
Checked against a Godot 4.6.3 render (`images/godot_vs_blender.png`: Godot body, Blender body, Godot face, Blender face): suit, skin and hat colours match. The face does NOT:
the game draws eyes, brows, mustache and lips in code and hides the hat and hair in the portrait, so judge faces in Godot.
(v25 first used an invented studio rig with AgX; it washed the colours out. Don't reintroduce one.)
Render defaults come from `blender/AGENTS.md`: shape keys zeroed (`--keep-keys` to keep), the file's own lights
hidden and a fixed three-light rig added (`--keep-lights`), every prop rendered and anything hidden named in a
`NOT RENDERED` line (v24 missed the hat clip because renders hid the hat). `close` frames the `head` bone.
Master, 4 views at 600 px on 2 cores: about 10 s. Eevee works but takes about 60 s per frame (software GL): skip it.

`info`'s inward-normal share is a centre test: trust it on closed, roughly convex parts only (hat brims read high).
The Draco and MeshOptimizer "not available" errors on export are from the pip build and harmless (not used).

## Files
- `setup.sh`: install, strip, self-test.
- `wb.py`: the CLI.
- `NOTES.md`: what was measured and why each choice was made (findings W149, W150).
- `images/`: the Godot comparison and the default render sheet of `character_rigged.blend`.
