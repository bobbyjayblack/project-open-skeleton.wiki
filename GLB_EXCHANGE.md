# GLB exchange

The packaged application imports and exports self-contained **GLB 2.0** files for rigid skeletal parts. Native `.oskel`, `.osanim`, and `.osscene` files remain the authoritative representation of anatomical metadata, content identities, double-precision geometry, and integer microsecond animation time. No network connection, Unreal Editor asset import, runtime Python, or material compilation is required by the GLB adapter.

## Export and exact native round trips

Each scene instance has a placement node, a separate animated motion-root node, its reference joint hierarchy, and one named mesh node per anatomical part. The mesh nodes follow their owning joint. A single glTF animation contains the synchronized root and parent-local joint tracks for all animated instances. Uniform customization scale is applied to geometry and reference positions once.

The normal glTF representation uses metres, float32 mesh/animation accessors, and parent-local translation/quaternion channels. These data can be opened by standard GLB tools. Bone labels and source part IDs appear in node extras; they are not a claim of anatomical validation. Textures, soft tissue, morphs, and deforming skin are outside this exchange subset.

The exporter also embeds the entire native document in an otherwise unreferenced BIN `bufferView`. Root `extras.project_open_skeleton` is a JSON **string** containing a protocol version, native buffer view index, native SHA-256 digest, visible BIN length, and visible-payload SHA-256 digest. The visible digest covers canonical glTF JSON with only this native sidecar metadata/view removed, plus all preceding visible binary bytes. It is independent of JSON object ordering and whitespace.

On reimport, the adapter restores native UUIDs, geometry, timestamps, and all instances only when the native bundle and visible payload both pass their integrity checks. The embedded bundle preserves the exact native values that standard glTF float32 accessors cannot represent.

If an external tool edits the visible model or animation, or removes the sidecar, the adapter imports the visible GLB as newly identified content. Recoverable old UUIDs are retained solely as provenance. The importer never silently substitutes stale embedded geometry for an externally edited visible model. Removing the native metadata forfeits exact native identity and precision preservation.

Hashes detect changed content; they do not establish the author, trustworthiness, license, or anatomical accuracy of a file.

## Foreign rigid skeletons

`FSkeletonGLB::ReadAll` retains every animation in the selected/default glTF scene as a separate native scene document. `Read` selects one such document using `AnimationIndex`. A file without animation produces one structure document. Unknown species/sex descriptors remain explicitly `unknown`; the importer does not infer them from geometry.

Foreign node names are preserved as labels/provenance. Stable file-local `node_N` joint IDs and `part_N` part IDs distinguish duplicate or missing names. Multiple triangle primitives on one mesh node form one anatomical part. The import report lists each resulting part and its owning joint. Imported labels and supplied species descriptors are unverified.

Supported inputs:

- Self-contained GLB 2.0 with a BIN buffer, dense accessors, and triangle primitives.
- Unskinned rigid mesh-node hierarchies with arbitrary species, joint names, part counts, and reference rotations.
- Skinned parts in which **every vertex of the whole part has the same single joint influence**, with weight 1 within `1e-6`. Inverse bind matrices are applied before converting the part into joint-local rigid geometry. A part spanning multiple joints is rejected instead of being split into invented anatomical parts.
- Positive uniform fixed node scales, baked into geometry and reference positions. Purely static affine hierarchies can be baked into rigid reference geometry. Animated hierarchies with shear, reflections, or nonuniform reference scales must first be normalized in the authoring tool.
- `STEP`, `LINEAR`, and `CUBICSPLINE` translation/rotation animation. Rotation spline outputs are normalized after interpolation. Import samples at 120 Hz plus all source key times rounded to integer microseconds; STEP channels also retain the preceding microsecond. This is a sampled approximation between imported samples, not lossless storage of arbitrary cubic curves.

Foreign animation is replayed as authored local transforms. It does not automatically receive human yoga, gait, ground-lift, balance, or contact corrections. Matching human joint names does not qualify an imported rig for the built-in human controller.

Deforming skin, morph targets, animated scale, perspective transforms, sparse accessors, compressed/extension-driven meshes, and external/data buffer or image URIs are rejected with an import error. Export a plain rigid, dense GLB from the authoring tool for this version. `KHR_materials_unlit` is accepted; other extension-dependent content needs normalization first. Imported parts receive deterministic identification colors; foreign textures and material shading are not preserved as native anatomy data. The native sidecar preserves original native colors without this conversion.

## Coordinates and winding

The adapter uses this explicit convention, with no additional front-axis rotation:

```text
Unreal centimetres = (100 * glTF.x, 100 * glTF.z, 100 * glTF.y)
glTF metres        = (Unreal.x / 100, Unreal.z / 100, Unreal.y / 100)
Unreal quaternion  = (-glTF.qx, -glTF.qz, -glTF.qy, glTF.qw)
```

Installed UE 5.8 `GLTFCore` already swaps axes for `GetPositions` and converts its node/quaternion accessors, but leaves distance units in metres and triangle indices in original glTF order. The importer applies unit conversion once and swaps triangle indices 1/2 once to retain the native format's conventional outward cross-product winding. A negative-determinant static affine bake adds the corresponding reflection correction. The renderer separately converts native winding to Unreal procedural mesh winding; these are distinct boundaries.

## Failure and size behavior

Import checks GLB headers/chunks, embedded buffer ranges, accessor alignment/counts, finite float data, graph cycles/depth, mesh and skin references, supported transforms, and animation targets before calling the runtime `GLTFCore` reader. Imports are assembled off-scene, and failure leaves the caller's existing document unchanged. File writes use a temporary sibling followed by a final move.

The file limit follows `FSkeletonIO::MaxFileBytes`. Additional bounds limit node/data-table counts, hierarchy depth, and decoded animation allocation. Foreign animation import currently accepts at most one hour per source clip. Native validation may impose stricter content limits. Exact timestamps that collapse to equal float32 glTF seconds cannot be exported as a faithful standard glTF track; use native export for that timeline.

## Verification

The editor automation suite `OpenSkeleton.Portable.GLBExchange` creates original reproducible fixtures in `Saved/Automation/GLBFixtures` and checks native identity/precision restoration, multi-instance export, edited-file fallback, foreign nonhuman reference rotations, units and winding, all three supported interpolation modes, and atomic rejection of malformed/unsupported data. The fixtures contain simple synthetic geometry; they test exchange correctness, not biological fidelity. Packaged-runtime verification separately exercises these fixtures through structured jobs and the visible import/export controls, as described in the project validation record.

The external format follows the [Khronos glTF 2.0 specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html). No Khronos sample assets or third-party anatomical meshes are bundled by these tests.

## Versioned library and publication

The supplied [Library snapshot](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LIBRARY) uses native formats. Import its self-contained animation before exporting GLB when exact source identities matter. GLB remains an exchange representation with the limitations above, and the [project license](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LICENSE) does not license arbitrary third-party imports.

See the [documentation index](https://github.com/bobbyjayblack/project-open-skeleton/wiki/Home) for all project guides and the generated GitHub wiki.


---
Source: [Docs/GLB_EXCHANGE.md](https://github.com/bobbyjayblack/project-open-skeleton/blob/main/Docs/GLB_EXCHANGE.md). Regenerate with `Scripts/build_wiki.py`; edit the repository source to keep both copies aligned.
