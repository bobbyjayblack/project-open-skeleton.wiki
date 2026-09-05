# Project Open Skeleton

## Purpose and agreed scope

Build interactive, anatomically informed full skeletal simulations in Unreal Engine 5, with a path to additional species. Start with representative adult male and female human anatomy. Windows desktop and OpenXR VR are required targets.

The user has no headset available yet. Prepare VR support for later; do not install a vendor-specific runtime until the intended hardware is known.

The user supplied these inclusive standing-height bounds:

| Profile | Minimum | Maximum | Reference people |
| --- | --- | --- | --- |
| Adult male | 65.24 cm | 272 cm | Afshin Ghaderzadeh; Robert Wadlow |
| Adult female | 62.8 cm | 215.16 cm | Jyoti Amge; Rumeysa Gelgi |

“Bone bi-sections” means bone dimensions and proportions, not cutaway rendering. These are representative adult models, not reconstructions of the named people. Height does not uniquely determine individual anatomy. Never claim that uniformly scaled or procedurally authored geometry is validated anthropometry, especially at extreme stature.

## Required behavior

- Render a complete conventional adult skeleton, with individual anatomical bone identities distinct from animation rig joints. Account for all 206 conventional adult bones, including left/right counterparts, auditory ossicles, and hyoid; document fusion and counting conventions.
- Accept height in centimeters, enforce the profile bounds, and update dimensions and camera framing without restarting.
- Preserve anatomical joint relationships and clearance. Synovial joints require articular separation; sutures and fused structures must not be artificially exploded. Bones should remain rigid during articulation.
- Provide walking, fast walking, jogging, running, and sprinting as distinct selectable animations.
- Default to Shavasana. Every yoga selection travels through the resting pose before moving to its target. Implement all 39 entries in the YogaDownload pose guide at https://www.yogadownload.com/yoga-pose-guide.aspx, with source-specific entry, shape, and exit cues recorded in Content/Data/yoga_reference.json and Docs/YOGA_REFERENCE.md. Shavasana and Star remain additional poses. Describe this as the complete referenced guide, not every yoga posture in existence.
- Transitions must resemble staged human movement. Do not rotate or blend the entire body directly between lying and standing poses, and do not produce somersaults. Use intermediate support positions such as side roll, supported sitting, hands-and-knees, and half kneeling before standing; route floor poses through suitable floor support positions. Preserve the resting waypoint when changing yoga selections.
- Keep active supported routes continuous. Queue the latest new selection until the current route reaches its stable endpoint, then build the next route. Resizing must preserve route progress; gait playback starts after reaching standing and settles into standing before entering a floor route.
- Intentional inversions must establish the demonstrated head/forearm/shoulder/hand supports before lifting the legs, then lower them through controlled stages. They must not introduce somersault shortcuts. Cat & Cow repeats its spinal articulation and completes the current cycle at neutral before departing.
- Use the linked demonstrations as movement references. Record whether a video was visually inspected, sampled, or unavailable; do not describe written instructions alone as watched demonstrations. Author original motion and retain source links; do not redistribute the site's videos or images.
- Provide a toggle between natural bone shading and deterministic, unique per-bone identification colors. Keep stable IDs and a machine-readable color/name mapping. Flat colors alone do not guarantee recognition by an external model.
- Provide mouse/keyboard controls and an OpenXR route for supported VR hardware. Do not claim physical headset validation without testing a headset.

## Working rules

- The user has answered the initial scope questions and authorized implementation and required dependency installation. Proceed autonomously with reversible local work. Ask only for genuinely missing decisions, credentials, paid purchases, or external actions outside that scope.
- Use original assets or free assets with verified compatible terms. Record sources and modifications. Do not bundle restricted third-party assets or engine binaries. Do not assume a Creative Commons ShareAlike asset is compatible with Unreal's licensing.
- Preserve the distinction between required anatomical fidelity and current implementation evidence. Document approximations, unverified joint motion, and model limitations honestly.
- Keep anatomy, motion, UI, and environment setup separate enough to inspect and replace. Avoid speculative frameworks for species not yet implemented.
- Use centimeters and the Unreal coordinate system: X forward, Y right, Z up. Canonical definitions use parent-local reference translations/quaternions; vertices are local to their owning joint. Only legacy anatomy-v1 source files use absolute rest joint positions.
- Keep original asset generation reproducible. Keep generated caches, builds, logs, and local tool paths out of Git. Do not commit or push unless asked.
- Keep the authorized `Library/` snapshot under version control with its checksum manifest. It is separate from the mutable runtime user Library. Validate exact native identities and dependency closure before publishing snapshot updates; never overwrite a user's index with the repository index.
- Honor `LICENSE.md`: the project's original code and assets permit non-profit/noncommercial use by anyone; commercial use requires separate permission. Third-party rights remain separate. Preserve this distinction in documentation and distributions.
- Keep all documentation discoverable through `Docs/README.md`; regenerate wiki pages with `Scripts/build_wiki.py` after documentation changes. Publish main and the separate wiki repository only when authorized. Preserve measured validation as historical evidence rather than claiming a documentation-only change reran renderer benchmarks.
- Prefer existing supported local tools. Install only needed missing dependencies; headset runtimes depend on the user's actual hardware.

## Verification

- Build the editor and Windows application. Validate anatomy manifests, unique IDs/colors, expected bone count, finite geometry, nondegenerate triangles, bounds, and height input behavior.
- Exercise male and female bounds, mode changes, resting-to-yoga transitions, all gaits, and the color toggle. Inspect actual rendered output.
- Inspect intermediate transition frames as well as endpoints. Check support placement, limb twist, pelvis trajectory, interruption, and resizing during floor-to-standing and standing-to-floor routes. Finite transforms and valid endpoint poses alone do not establish natural transitions.
- Verify meaningful anatomical and motion properties; do not substitute a successful compile or 206-item count for anatomical validation.
- Keep setup, build, launch, asset generation, controls, and known limitations documented in README.md and Docs/.
- Report what was tested, what failed, and what requires unavailable hardware or external validation.

## Portable libraries and scene architecture

- Follow the frozen v1 contracts in `Docs/PORTABLE_FORMAT.md`. C++ and Python must agree on canonical bytes, SHA-256 digests, UUIDv5 profiles, and UUIDv8 content identities. Publish new fixtures before changing a codec; never silently reinterpret an existing version.
- A UUID is a lookup identity. Offline reconstruction requires the dependency closure in a native bundle or portable code. Preserve loaded uniform-scale recipes verbatim, full content digests, anatomical metadata, reference rotations, and source winding. Reject conflicts and missing exact references.
- Keep definitions immutable and separate from render components. Arbitrary species use their authored inventory and reference pose. Only exact bundled human definitions and permitted uniform height changes qualify for human procedural motion; shared joint names do not authorize retargeting.
- `.oskel`, `.osanim`, and `.osscene` contain portable data, not serialized Unreal objects. Validate into temporary data before replacing a visible scene. Enforce hierarchy, finite-value, UUID/digest, reference, and allocation checks. Preserve the current scene after failure.
- Self-contained GLB exchange supports rigid parts and matching translation/rotation animation. Follow `Docs/GLB_EXCHANGE.md` for units, handedness, inverse binds, supported interpolation, and rejection cases. Validate both embedded-native and visible-payload hashes before restoring original identities after GLB import.
- Use a shared 120 Hz scene clock, next-boundary commands in input order, a 0.1-second live-stall clamp, and one transform submission per displayed frame. Preserve queue/route/Cat–Cow/gait regressions after refactoring.
- Timestamped tracks bind exact instance/customization/rig identities. Compose placement, animated root, parent-local joints, and local vertices. Recorded floor correction is applied once. No implicit resizing, second floor lift, or invented clip transitions during replay.
- Live recording streams two-second chunks and locks structure/membership/placement. Individual pauses hold their tracks; global pause freezes recording time. Replay parks live actors and restores them paused at their prior articulation.
- Preserve every original shared 120 Hz recording sample without lossy reduction. Add intermediate microsecond samples independently per track where rigid interpolation diverges from the source motion; verify independent off-grid samples within 1 mm and 0.1 degrees. Supplemental timestamps need not be uniform or identical across tracks. Keep recording refinement separate from the library motion bake's 480 Hz limit and procedural fallback.
- Store user content under `%LOCALAPPDATA%/ProjectOpenSkeleton`, or `-SkeletonDataDir`. Keep authored Library, derived Cache, Exports, and Settings separate. Packaging and cache eviction must never replace or delete authored content.
- Default derived budgets are 256 GiB disk and 8 GiB decoded RAM. Bake finite registered customizations; reserve batches, pin active/upcoming data, pause resumably when insufficient, and avoid repeated bake/evict loops. GPU residency is bounded to visible resources; opaque engine/GPU buffers are never portable data.
- Shared joint-group rendering must preserve every bone identity/color and triangle mapping. Simplify bones independently with bounded deviations and boundary preservation; do not weld bones together or remove small bones. Selected models and exports retain original geometry. Use full-resolution BVHs for picking.
- Before declaring performance accepted, run both equal-priority 64-model workloads (repeated mixed heights and distinct geometry including synthetic nonhuman rigs) in the packaged Windows app at 1920x1080. Record actual frame distributions, loading, recording, selection, camera movement, and memory. Target 60 fps; require overall, steady, and recording-phase p95 <= 33.3 ms individually. Report measured 60 fps achievement separately. Aggregate fast playback frames must not conceal slow recording.
- Keep programmatic jobs and reproducible examples documented in `Docs/PROGRAMMING.md`. Run cross-language, corruption, offline round-trip, scene/replay, GLB, cache-policy, and existing seven motion suites. Use isolated data directories for automated tests and benchmarks.


---
Source: [AGENTS.md](https://github.com/bobbyjayblack/project-open-skeleton/blob/main/AGENTS.md). Regenerate with `Scripts/build_wiki.py`; edit the repository source to keep both copies aligned.
