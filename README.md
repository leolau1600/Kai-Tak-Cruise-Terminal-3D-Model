# Kai Tak Cruise Terminal — Night Environment / 啟德郵輪碼頭夜景

**Download the original environment-only package from the [M05 release](../../releases/tag/m05-night-environment).** Unzip it to access the files below. The binary model is in the release archive, not the Git working tree.

Archive SHA-256: `378b413daa10eab5173e1763af0acde6eea2ff8baa05948f1311b7152cbb5559`

Archived environment-only source from the old M05 (2026-12-13) model. The scene includes the original terminal building, passenger/baggage halls, rooftop garden, former runway, two berths and cruise liners, Victoria Harbour, Kwun Tong, East Kowloon, Island East, Causeway Bay, Wan Chai and Central, with the night sky, emissive windows and lighting. This is not the current Fireman game project.

## Contents
- Model/Harbour.blend: unchanged Blender 4.5 scene, editable geometry/materials/cameras/world/lighting. 20 collections, 777 object records, 28 cameras and 430 lights; no external linked libraries or image blocks, no armature or action blocks.
- Model/KaiTak.fbx: unchanged original FBX 7.4 static environment export (319 mesh models, four reference nulls, 67 materials; no deformers, animation stacks, external images or textures). The original Unity import has identical bytes.
- Model/views.json: 28 original viewpoints. Model/palette.json: colour/emission specifications. Model/anchors.json and Model/hedges.json: original landscaping placements.
- SHA256SUMS.txt: verification of the six source files.

## Use
Open Model/Harbour.blend in Blender 4.5 or compatible newer version. Choose cameras 17_Harbour / 18_VictoriaPark / 19_Island / 20_Basin to inspect the night scenery; the camera/world are retained in the .blend. For Unity, Godot or other DCC tools, import Model/KaiTak.fbx and use the palette and viewpoints to reconstruct engine-dependent lighting. The FBX is static geometry, not a complete recreation of the Unity runtime shaders, reflective water or later vegetation instances. No gameplay, characters, NPCs, enemies, rigs, UI, audio, build or engine project files are included. No new license grant; retain the source owner's rights. Do not redistribute outside authorized access.

Verification: structural parsing of original Blender and FBX records, source-to-copy byte comparison and hashes. Interactive Blender render/import was not run (local Blender executable unavailable); this is an unmodified archive, not a newly rendered reconstruction.
