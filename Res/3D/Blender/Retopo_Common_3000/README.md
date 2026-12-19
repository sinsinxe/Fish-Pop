# Common Fish Retopology — 3,000 Triangle Target

## Contents
- FishPop_Common_Retopo_3000.blend — compact Blender scene containing the optimized meshes and materials. The original high-resolution meshes are not embedded.
- Textures/F001_BaseColor.jpg through Textures/F010_BaseColor.jpg — original base-color image bytes extracted unchanged from the source GLBs.
- Textures/F001_Normal.png through Textures/F010_Normal.png — 2048×2048 OpenGL tangent-space normal maps.

The original GLBs remain in Res/3D/GLB. Texture files are external sidecars referenced by relative paths, so keep the Textures folder beside the Blender file.

## Method
Low meshes retain source UV0 and base-color textures. Exact duplicated UV seam boundary pairs were stitched on working copies before UV-delimited Collapse reduction. F001–F009 use extra weighting around the head. F010 uses weighting for its center and radial tips. Each low mesh received a selected-to-active Cycles normal bake with +X, +Y, +Z swizzles, Non-Color map data, and a 16 px bake margin.

## Triangle counts
| Asset | Triangles |
| --- | ---: |
| F001 | 3,000 |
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