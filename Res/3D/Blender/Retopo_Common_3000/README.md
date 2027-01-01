# Common Fish Retopology — 3,000 Triangle Target

## Contents
- FishPop_Common_Retopo_3000.blend — compact Blender scene containing the optimized meshes and materials. The original high-resolution meshes are not embedded.
- Textures/F001_BaseColor.jpg through Textures/F010_BaseColor.jpg — original base-color image bytes extracted unchanged from the source GLBs.
- Textures/F001_Normal.png through Textures/F010_Normal.png — 2048×2048 OpenGL tangent-space normal maps.

The original GLBs remain in Res/3D/GLB. Texture files are external sidecars referenced by relative paths, so keep the Textures folder beside the Blender file.

## Method
Low meshes retain source UV0 and base-color textures. Exact duplicated UV seam boundary pairs were stitched on working copies before UV-delimited Collapse reduction. F001–F009 use extra weighting around the head. F010 uses weighting for its center and radial tips. Each low mesh received a selected-to-active Cycles normal bake with +X, +Y, +Z swizzles, Non-Color map data, and a 16 px bake margin.

## Posing the Common rigs
Each mesh has its own armature, `RIG_F001` through `RIG_F010`. Select an armature in Object Mode and switch to Pose Mode. Move `root` to position the whole character. Rotate the other bones to pose it. Select all bones and use Alt+R and Alt+G to reset rotations and location.

- F001–F009 share `body`, `head`, `spine.01`, `spine.02`, `tail` and `tail_fin`. Rotate the spine and tail around local Z for a sideways swim. The Fins collection follows each model's anatomy. Rest poses differ between models.
- F010 has five independently articulated arms. Each chain runs from `arm.01` through its own tip (`arm.01.tip`), with the same pattern for arms 02–05.
- Skinning uses up to four normalized deform weights per vertex. The original `Focal_Detail_Importance` groups are modelling masks. No actions are included. Use Generic for Unity animation import. Engine import has not been tested.

F001 uses mirrored UVs after symmetry repair. F006 retains a very small degenerate face and a five-sided cap with zero UV area from the source mesh.

## Triangle counts
| Asset | Triangles |
| --- | ---: |
| F001 | 2,906 |
| F002 | 3,000 |
| F003 | 3,000 |
| F004 | 3,000 |
| F005 | 3,000 |
| F006 | 3,012 |
| F007 | 3,000 |
| F008 | 3,000 |
| F009 | 3,000 |
| F010 | 3,000 |

F006 is 12 triangles over target because six small source seam holes were capped. One five-sided closure face remains in that asset. All final low meshes were checked for open boundaries, non-manifold edges, wire edges, loose vertices, UV0, and baked materials. The triangle reduction uses Blender Collapse decimation with a spatial focal-detail weight mask. It is a game-ready reduced mesh, not hand-built quad topology. Review in the target Unity scene and profile runtime draw calls and mobile GPU cost before treating 3,000 triangles as the final project-wide budget.
