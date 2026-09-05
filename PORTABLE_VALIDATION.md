# Portable library implementation validation

This record covers the portable library, generic renderer, multi-instance scene, timestamped animation, GLB, and derived-cache increment on Unreal Engine 5.8. Earlier anatomical and YogaDownload reference evidence remains in [VALIDATION.md](https://github.com/bobbyjayblack/project-open-skeleton/wiki/VALIDATION). Numerical agreement with those authored motions does not establish physiological accuracy or exact reconstruction of the demonstrations.

## Automated verification

The consolidated Windows editor run completed at **2026-09-05 05:13:36 UTC** with **26 suites, zero warnings and zero failures**, in **49.67 seconds**. It includes all seven original motion suites, their **540 supported routes and 210 gait-ramp cases**, and the refactored motion player. The scene recording regression also exports a structure and identification mapping during recording, then verifies the original recording destination and library registration. The offline test command disables Unreal Editor's Home Screen internet polling through its startup console-variable override; it does not suppress warnings.

| Area | Verification |
| --- | --- |
| Canonical protocol | Shared C++/Python golden bytes, SHA-256, UUIDv5 profiles and UUIDv8 content; exact float64 native round trips; recipes, metadata, source winding and microseconds retained. |
| Input validation | Corrupt compression, hierarchy cycles, case-insensitive joint ID collisions, invalid indices, missing references, conflicting UUIDs and allocation limits rejected without replacing destination data or visible models. |
| Library | Offline dependency closure; deduplicated definitions and customizations; exact UUID resolution; conflicting writes leave existing content intact. |
| Generic renderer | Synthetic nonhuman joints, nonidentity reference rotations, asymmetric meshes, rigid transforms, selected instance/bone picking, independent LODs and complete bone inventory. |
| Scene and timing | Shared 120 Hz clock, command order, pauses, duplicate UUID independence, geometry locks while recording, replay seek, parked-scene restoration and scripted clip time excluding paused intervals. |
| Streaming animation | Bounded nearby chunk decoding, off-grid interpolation, exact timestamps, atomic recording finalization, checkpoint recovery after interruption, and budget rejection before replacing output poses. |
| GLB | Units/axes/winding, inverse binds, STEP/LINEAR/CUBICSPLINE channels, rigid skins, embedded native identity, external edits, stripped metadata and unsupported deformation. |
| Cache policy | Persistent settings, LRU eviction, pinned batches, resumable reservations, insufficient physical disk space, completion invalidation, authored-library/journal protection and cancellation without disabling cached playback. |

The five Python standard-library codec tests also pass. Local reports are `Saved/Automation/index.json`, `Saved/MotionTests.log`, `Saved/PortablePythonTests.log` and `Saved/RendererLazyBoundsBuild.log`; these generated artifacts are excluded from Git. Run `Scripts/Test.ps1` and `Scripts/test_skeleton_codec.py -v` to reproduce.

The final packaged C++ `bake-sequence` job regenerated the two-human example from its existing input scene. It contains exactly **60,000,000 microseconds**, with **9,049 male-track samples and 10,359 female-track samples**. Each retains all **7,201 mandatory grid timestamps**, the original instance/customization/rig bindings, and identical held poses throughout the requested 40–42 second pause. Additional timestamps differ by track; motion resumes afterward. Copying only its `.osanim` to an isolated directory succeeds; a Python encode/decode round trip reproduces the complete document and animation UUID `7ab691cf-8a30-87df-9106-3d4553dd8027`. Evidence is `Saved/SequenceOfflineVerification.json`. The example generator creates new instance UUIDs if the input scene itself is regenerated, so subsequent generated scenes have different animation identities.

The fixed-grid capture preserved its stored poses but did not satisfy the requested source agreement between samples: an independent audit of exact male Walking source knots found **8.557810 mm and 1.224621 degrees** at an omitted knee event between 800000 and 808333 microseconds. `Saved/RecordingOffgridAudit.json` records this counterexample. Adaptive recording addresses that separate interpolation problem without changing the source motion or discarding mandatory samples.

The expanded `RecordedHumanOffgrid` test checks **133,044 independent source comparisons**: both reference profiles' scripted Walking entry/ramp/steady motion and complete Mountain entry, their actual live Scene Walking captures, and sharp corners in a foreign clip. Probes include odd eighths and sixteenths, known gait events, the earlier failing elbow timestamp, and 37-microsecond foreign-clip offsets. Maximum measured world-joint error is **0.437690 mm and 0.030407 degrees**, below the 1 mm and 0.1 degree target. All mandatory samples remain exact and all stored poses remain rigid. `Saved/RecordedHumanOffgrid.json` contains per-case results and the fixed-grid counterexamples. These tests establish measured coverage, not an all-activities or continuous-time theorem.

The sampler also passes exhaustive integer-microsecond synthetic checks, 64-track refinement, nonidentity hierarchy ordering, explicit cuts, cancellation and resource limits. Supplemental samples are independent per track: the foreign-clip regression stores 30 moving-track samples while its held companion retains just four mandatory samples. Live male and female cases store 235 and 245 samples respectively while preserving the shared mandatory clock. The native writer regression verifies identical streaming/in-memory content identities, independently timed chunks, cross-bucket recovery, seeking and shorter-track holds. Checkpoint retry tests force both a second-track write failure and a journal replacement failure, preserve the prior checkpoint, and recover without duplicated references or samples. Reusing compressed geometry at finalization retains its trusted digest: corrupting the journal fails without replacing the destination, and restoring it permits an identical retry. Lazy world-transform and bounds queries retain current articulation for rendering, picking and camera framing without submitting intermediate simulation poses.

## Precomputed content

Packaging creates **114 cooked render assets** for the two bundled profiles, three display levels, and 19 joint groups. All 114 were loaded in a fresh process with finite bounds and no renderer warnings. Arbitrary imports use the runtime prepared-geometry path.

The finite bundled motion catalog attempts **272 products**. **96 pass** the strict interpolation check and **176 retain procedural playback** with recorded quality reasons. All 40 static holds per profile pass, as do Walking and Cat & Cow loops and Bridge, Shoulderstand and Wheel entry/exit routes. The remaining candidates are attempted and rejected without changing the motion or loosening tolerances. See [MOTION_CACHE.md](https://github.com/bobbyjayblack/project-open-skeleton/wiki/MOTION_CACHE) for exact product behavior, source revision invalidation and reproducibility.

The final archived catalog revision `801548714c276ca86c482897ec123f1057f3d9c5d8090c03b7b8265398d60df2` matches both Editor and Game builds. Actual shipped chunks were decompressed and SHA-256 checked against the independently validated 96-product set: all geometry, 12,596 pose samples, customization bindings, and 176 quality outcomes remain identical after the final recording and renderer corrections. The 273 catalog/product/quality files total 47,698,775 bytes. Local comparison evidence is in `Saved/BundledPayloadComparison.json`.

## Packaged controls and headless jobs

The Windows Development application was exercised through its visible controls and native file dialogs. A human was duplicated, and the two instances retained independent UUIDs and placements. Selected-structure, whole-scene and GLB exports were saved. Independent Python checks of the scene and GLB found 412 anatomical mesh nodes, validated both GLB digests, and recovered the exact native scene from the embedded payload.

The offline two-human animation opened paused at zero. Seeking to five seconds displayed supported sitting; playback from twelve seconds at 2× speed reached 13.62 seconds in hands-and-knees before pausing. The loop toggle operated, and closing replay restored the original two male instances at their parked articulation. A live recording then captured a Mountain request on one instance while the other remained at rest; an individual pause held the moving instance midway through its route. Stop finalized the `.osanim` in the isolated Exports directory. The identification toggle displayed distinct flat colors across both instances. These checks inspect representative frames and controls, not physiological validity.

The final archive completed successfully with a **41.39-second BuildCookRun stage**. Its visible controls were exercised again: duplicate a human, record a Walking request on the duplicate while the original stays at rest, pause during a supported intermediate posture, and stop/save. The exported clip reopened paused at zero; seeking past its duration clamped to the final articulation at **23.65 seconds**. Closing replay restored the selected duplicate and its parked articulation, paused. The application closed cleanly before performance measurement. See `Saved/PortableFinalPackage.log` and `Saved/PackagedFinalInterface.log`.

Independent Python validation of that final UI recording found **2,839 mandatory samples per track**, with **eight extra samples only on the moving track**: 2,839 resting samples and 2,847 moving samples. The resting pose remains constant; the moving track changes on 634 samples. Both visible instance UUIDs and the complete offline dependency closure are retained; animation UUID is `f6e68d46-1719-8cc3-86b7-121d6fa41384`. Evidence is `Saved/FinalUIOfflineVerification.json` and the unedited [intermediate recording frame](https://media.githubusercontent.com/media/bobbyjayblack/project-open-skeleton/main/Docs/Images/portable-final-recording.jpg). Earlier export checks also verified **412 unique `(instance_uuid, bone_id)` rows** and the selected structure's exact identity. Native captures show [scene placement](https://media.githubusercontent.com/media/bobbyjayblack/project-open-skeleton/main/Docs/Images/portable-scene.png) and [identification mode](https://media.githubusercontent.com/media/bobbyjayblack/project-open-skeleton/main/Docs/Images/portable-identification.png).

All **nine packaged JSON/wrapper cases** were rerun successfully against the final archive. Malformed JSON, unsupported versions, missing exact UUIDs and external GLB references return exit code 1 with structured errors. Native offline inspection, rigid GLB inspection and three-clip GLB import return 0. The PowerShell wrapper propagates success/failure with spaces in all paths and confirms the regenerated example UUID `7ab691cf-8a30-87df-9106-3d4553dd8027`. Evidence is in `Saved/PackageHeadlessVerification` and `Saved/Package Headless Cases`, completed at 05:21:50 UTC. The final five Python codec tests pass in 0.033 seconds (`Saved/PythonCodecFinalConsole.log`).

## Measured 64-model performance

The final Windows Development package passed all four cold/warm workload cases on **2026-09-05**, using an **Intel Core i9-13900K, NVIDIA RTX 4090, 64 GiB system RAM, Windows 11 25H2**, and a verified **1920×1080 viewport**. The repeated workload contains 64 mixed-height instances of the two human definitions. The distinct workload contains 64 different geometries, including eight synthetic nonhuman rigs with additional tail joints and bones. Both contain approximately five million original triangles before display simplification.

All overall, steady and recording-phase p95 values meet the **33.3 ms acceptance gate**, and also fall below 16.667 ms. However, **60 fps was not sustained across the complete distinct-anatomy runs**: recording initialization and finalization block the application, and chunk writes cause occasional long frames. A favorable percentile does not remove those stalls.

| Workload / receiving cache | Overall p95, ms | Steady p95, ms | Recording p95, ms | Overall mean fps | Recording mean fps |
| --- | ---: | ---: | ---: | ---: | ---: |
| Repeated / cold | 7.228 | 7.226 | 8.143 | 225.99 | 153.21 |
| Repeated / warm | 7.900 | 7.897 | 9.435 | 198.67 | 122.87 |
| Distinct / cold | 12.851 | 12.844 | 14.631 | 48.11 | 59.12 |
| Distinct / warm | 11.806 | 11.802 | 13.729 | 52.80 | 64.17 |

“Overall” includes the complete start/save boundary frames. “Steady” excludes only those two frames; recording-phase metrics likewise exclude the start/save calls while retaining chunk-flush stalls. Each case contains at least 60 seconds of steady measurements and 20 seconds of active recording after initialization returns. Counts are 14,615, 12,931, 5,628 and 6,866 overall frames respectively. The live 0.1-second stall clamp remains enabled, so animation time slows during long render stalls rather than catching up to wall time.

| Workload / receiving cache | Initial CPU load, s | In-process reload, s | Start recording, s | Stop/save, s | Longest recording frame, s |
| --- | ---: | ---: | ---: | ---: | ---: |
| Repeated / cold | 9.188 | 7.300 | 0.540 | 4.103 | 0.724 |
| Repeated / warm | 7.347 | 7.286 | 0.558 | 4.497 | 0.721 |
| Distinct / cold | 169.545 | 14.185 | 17.057 | 39.871 | 0.864 |
| Distinct / warm | 58.184 | 14.747 | 17.914 | 52.087 | 0.896 |

Loading excludes synthetic-fixture construction, which takes approximately 12 seconds for distinct anatomy; asynchronous GPU initialization can continue during warm-up. The warm geometry cache reduces distinct-model CPU loading, but each fresh process still creates its render resources. Recording setup snapshots and validates the full dependency closure; finalization and library registration remain synchronous. Moving these operations and chunk compression off the interactive thread is a remaining responsiveness improvement. In these runs, the worst complete save frame was **52.098 seconds**; users should not expect uninterrupted interaction when saving 64 distinct full structures.

| Workload / receiving cache | Baseline process RAM, GiB | Peak process RAM, GiB | Peak decoded geometry, GiB | Peak GPU local allocation, GiB | Peak GPU shared allocation, GiB |
| --- | ---: | ---: | ---: | ---: | ---: |
| Repeated / cold | 0.974 | 1.207 | 0.043 | 0.492 | 0.139 |
| Repeated / warm | 0.980 | 1.214 | 0.041 | 0.494 | 0.139 |
| Distinct / cold | 0.975 | 7.370 | 1.387 | 2.369 | 2.127 |
| Distinct / warm | 0.973 | 7.300 | 1.327 | 2.370 | 2.124 |

Process working set and decoded geometry are sampled after loading and each displayed frame; DXGI allocations are sampled once per second. Decoded geometry excludes motion tracks and engine baseline memory. GPU local/shared values are per-process DXGI segment allocations including render targets and driver resources, not just skeleton buffers. Peaks can occur at different times and should not be added as a single simultaneous footprint.

Camera orbit, independent animation phases, and repeated ray selection run throughout the measurements. Every recorded frame has **one selected LOD0 model and 63 LOD2 models**, with all 64 visible; this scene framing does not exercise LOD1 residency. All 262 attempted picks hit, selected models remain LOD0 on every frame, and the four engine logs contain no ensures. The [unedited 64-model preview](https://media.githubusercontent.com/media/bobbyjayblack/project-open-skeleton/main/Docs/Images/portable-64-models.png) shows the distinct-geometry workload. Separate renderer tests exercise the intermediate LOD and full-resolution picking behavior.

Machine-readable results, per-frame CSVs, previews and recordings are in `Saved/Benchmarks/20260905-012350-ab2b3b3d`, with all four cases collected in `aggregate.json`. The final runner log is `Saved/FinalValidatedBenchmarkRunner.log`. These local measurement artifacts are excluded from Git; the tables above retain the measured results with the project documentation.

Independent Python validation of all four exported recordings completed at **05:48:24 UTC**, checking **17,475,852 finite rigid transforms** across 256 tracks. Every file preserves 64 exact instance/customization/rig bindings, a complete offline dependency closure, all mandatory 120 Hz timestamps, and strictly increasing per-track samples. The two distinct-anatomy recordings each retain eight nonhuman rigs' three extra tail joints at their scaled reference transforms. Across all files, 351,199 supplemental track samples preserve independent refinement.

| Recording | Animation duration, microseconds | Mandatory samples per track | Supplemental track samples |
| --- | ---: | ---: | ---: |
| Repeated / cold | 15,783,333 | 1,895 | 90,185 |
| Repeated / warm | 15,858,333 | 1,904 | 90,811 |
| Distinct / cold | 14,866,667 | 1,785 | 85,378 |
| Distinct / warm | 14,775,000 | 1,774 | 84,825 |

These approximately 15-second animation durations within 20-second wall-clock recording phases reflect the documented slowdown during stalls, not missing simulation samples. The independent report is `recordings-validation.json` in the same benchmark directory. This audit checks interchange and rigid-transform integrity; the separate off-grid source comparisons above establish measured motion agreement.

## Reproduction and scope

```powershell
.\Scripts\Build.ps1
.\Scripts\Test.ps1
. .\Scripts\UnrealEnvironment.ps1
$skeletonPython = Join-Path (Get-UnrealRoot) 'Engine/Binaries/ThirdParty/Python3/Win64/python.exe'
& $skeletonPython .\Scripts\test_skeleton_codec.py -v
.\Scripts\Package.ps1
.\Scripts\Benchmark.ps1
```

Performance runs use isolated `-SkeletonDataDir` roots. "Cold" means an empty receiving Library and Cache, with packaged assets still installed; it does not mean the operating-system filesystem or GPU driver cache was flushed. Each case uses a fresh process, a required 1920×1080 viewport, ten seconds of warm-up, and at least sixty seconds of steady frame measurements. The three measured phases cover twenty seconds before recording, twenty seconds after recording setup completes, and twenty seconds after recording finalization completes. Start/stop calls and their complete boundary frames are timed separately and also included in the overall frame distribution. Acceptance requires overall, steady, and recording-phase p95 to meet 33.3 ms individually. Chunk-flush stalls remain in the recording measurements.

Measurements include independently phased animation, camera movement, selection/picking, and automatic LOD with one selected LOD0 skeleton. Fixture construction, CPU scene loading, in-process reload, process RAM and DXGI GPU allocations are reported separately. The earlier `20260904-235136-2529cb3a` run is diagnostic only: its fixed wall-clock schedule left insufficient active recording time for distinct anatomy. The final harness starts the recording measurement clock after setup returns and verifies the complete phase duration.

The subsequent `20260905-003921-ebfae60f` run is also diagnostic only. Its repeated/cold recording managed 2.94 fps, with recording p95 of 251.56 ms, despite an overall p95 of 5.92 ms dominated by fast non-recording frames. Shared refinement unnecessarily emitted every model at the union of all tracks' extra timestamps. This prompted independent per-track refinement and the additional recording-phase acceptance gate; the old aggregate acceptance flag is not valid evidence of recording performance.

Automatic library bake jobs are disabled during performance measurement; compatible completed motion caches remain usable. This measures warmed interactive playback and recording, rather than simultaneous library generation. The cold run prepares its derived geometry cache after measurement so the next fresh process can measure loading from that populated cache. Background baking, budgets and cancellation are verified separately. Ordinary desktop applications remain open; the tests do not claim an otherwise idle machine.

The 8 GiB decoded-cache budget does not cap the whole process. Engine baseline, authored immutable data, import/validation temporaries, rendering allocations and GPU resources have separate lifetimes. Reported working-set peaks are sampled, rather than an operating-system guarantee that no transient allocation was higher.

Physical OpenXR headset, tracking, controller, and VR performance checks remain pending because no headset is available. Synthetic nonhuman benchmark rigs verify generality and rendering load; they are not supplied as anatomically validated species assets.

## Versioned library and publication

The publication update adds an exact 981,390-byte [Library snapshot](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LIBRARY), checksum manifest, noncommercial license and generated wiki documentation. Both native files pass the Python codec; the snapshot index matches the animation's exact customization record and its definition matches the separate immutable object. This documentation/snapshot update does not claim a rerun of the renderer benchmarks above. The packaged import into an initially empty receiving data directory passed, and all five Python codec tests passed again. The wiki generator produced 15 documentation pages and a sidebar. Only packaging notice handling and unused Android file-server configuration changed; the C++ evaluator is unchanged.

See the [documentation index](https://github.com/bobbyjayblack/project-open-skeleton/wiki/Home) for all project guides and the generated GitHub wiki.


---
Source: [Docs/PORTABLE_VALIDATION.md](https://github.com/bobbyjayblack/project-open-skeleton/blob/main/Docs/PORTABLE_VALIDATION.md). Regenerate with `Scripts/build_wiki.py`; edit the repository source to keep both copies aligned.
