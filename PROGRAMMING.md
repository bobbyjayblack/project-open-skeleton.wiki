# Programming and scene playback

Native files and their canonical codec are specified in [PORTABLE_FORMAT.md](https://github.com/bobbyjayblack/project-open-skeleton/wiki/PORTABLE_FORMAT). [GLB_EXCHANGE.md](https://github.com/bobbyjayblack/project-open-skeleton/wiki/GLB_EXCHANGE) describes foreign rigid geometry, interpolation, and exact embedded round trips. [MOTION_CACHE.md](https://github.com/bobbyjayblack/project-open-skeleton/wiki/MOTION_CACHE) lists generated products, revision rules, and measured quality fallbacks. UUIDs identify library content; share a portable file or `osk1:` code when the receiving computer does not already have that content.

## Windows interface

The expandable sections above the anatomy controls provide:

- **Instances & placement:** select, add a built-in human, duplicate, remove, and edit placement. Focus selected (`F`) and Fit scene (`G`) control camera framing. Mouse and VR picking identify the owning instance and bone.
- **Import / export:** native/GLB file picker, path/reference/code input, selected `.oskel`, complete `.osscene`, and GLB exports. Refresh the local library list to open saved customizations or animation UUIDs.
- **Recording & playback:** record all active instances, stop/finalize, common pause, replay seek in seconds, speed, looping, and close replay.
- **Library precomputation:** persistent disk/RAM budget settings, start/resume bake, and cancellation.

Identification shading is scene-wide. The palette export contains one row per `(instance_uuid, bone_id)`; repeated copies can have the same source RGB. Every native and GLB export uses the original geometry regardless of display LOD.

Recording freezes membership, anatomy, height, and placement. Activity changes and individual-instance pauses remain available. Global pause freezes the common recording clock. Opened animation begins paused at zero; shorter tracks hold their last pose. Closing replay restores the parked live actors, paused at their prior articulation. It does not generate a route from an imported pose.

## Structured native jobs

Run a UTF-8 JSON job with the supplied wrapper, which waits for the actual game process and propagates its exit code:

```powershell
.\Scripts\RunSkeletonTask.ps1 -Task C:\SkeletonJobs\inspect.json `
  -Result C:\SkeletonJobs\result.json -DataDirectory C:\SkeletonJobs\Data
```

The wrapper defaults its result to `<job-path>.result.json`. For other programming languages, invoke `Builds/Windows/Development/OpenSkeleton/Binaries/Win64/OpenSkeleton.exe` directly with `-SkeletonTask=<absolute-json-path>`, `-SkeletonResult=<absolute-result-path>`, optional `-SkeletonDataDir=<root>`, and `-unattended -NoHMD -NullRHI -nosound`. Wait for that process rather than the desktop prerequisite launcher. Without an explicit `-SkeletonResult`, the application writes `Saved/SkeletonTaskResult.json`.

The result contains `success`, `operation`, operation-specific fields, and `error` on failure. The process exits nonzero when the operation fails. Version defaults to 1; another version is rejected. No shell commands are accepted inside a task.

| Operation | JSON fields |
| --- | --- |
| `inspect`, `validate` | `input`: native path, self-contained GLB, legacy anatomy-v1 JSON, `oskref1:` reference, or `osk1:` code |
| `import` | `input`; foreign GLB optionally supplies `species_key` and `sex_key`. All animations in a GLB are registered. |
| `export` | `input`, `output` ending in `.oskel`, `.osanim`, `.osscene`, or `.glb` |
| `bake-sequence` | `input` scene/structure, `output` native animation, `sequence` object below |
| `bake-library` | Bake the registered finite library in the selected data directory using its saved budgets. |
| `recover-recording` | `input` recording journal directory, `output` recovered native animation |

Example inspect job:

```json
{"version": 1, "operation": "inspect", "input": "C:/SkeletonJobs/model.oskel"}
```

Native inspect, validate, import, and native-to-native export validate chunks with streaming reads, including files larger than the in-memory adapter limit. Foreign GLB exchange and JSON unpacking need their decoded data in memory and retain documented allocation limits.

## Scripted sequences

Generate a complete executable example from the repository root using Unreal's bundled Python 3:

```powershell
. .\Scripts\UnrealEnvironment.ps1
$skeletonPython = Join-Path (Get-UnrealRoot) 'Engine/Binaries/ThirdParty/Python3/Win64/python.exe'
& $skeletonPython .\Scripts\create_sequence_example.py .\Saved\ExampleSequence
```

This writes a portable scene containing both built-in humans and `bake-sequence.json`. Invoke the job with the executable as above, then open the resulting `two-humans.osanim` in the interface. The script requests Mountain, two walking speeds, an individual pause/resume, and a return to rest over 60 seconds.

The `sequence` object contains integer `duration_us` (0 through 24 hours) and a `commands` array. Each command has integer `time_us`, exact `instance_uuid`, and exactly one action:

```json
{"time_us": 20000000, "instance_uuid": "UUID-FROM-INPUT-SCENE", "activity": 1}
```

```json
{"time_us": 25000000, "instance_uuid": "UUID-FROM-INPUT-SCENE", "paused": true}
```

```json
{"time_us": 30000000, "instance_uuid": "UUID-FROM-INPUT-SCENE",
 "clip": "C:/SkeletonJobs/matching.osanim",
 "source_instance_uuid": "TRACK-INSTANCE-UUID", "cut": true}
```

Activity 0 is Shavasana; 1–5 are walking through sprinting; 6 is Mountain. All activity IDs and names are defined in `SkeletonMotion.h` and the application selector. Human requests use the same queue, routes through rest, neutral Cat–Cow departure, and gait ramps as live playback. Arbitrary imported anatomy never receives automatic human motion, even if its joint names resemble the built-in rig.

A clip must match the target's customization UUID and rig digest exactly. If several tracks match, specify `source_instance_uuid`. Incompatible endpoints require `cut: true`; no transition is invented. Changing from an imported clip back to procedural human motion requires a new sequence. Individual pause freezes source clip time.

All instances advance on the same 120 Hz clock. Commands apply on the next simulation boundary in input order, after the preceding interval has advanced. Samples use int64 microseconds; the final duration sample is included. Live render stalls advance at most 0.1 seconds, preserving slowdown. Rendering submits transforms once per displayed frame. The independent script evaluator consumes the full requested timeline without wall-clock slowdown.

Recordings and scripted sequences retain every mandatory simulation sample and add adaptive intermediate samples independently for each track where necessary to preserve motion during interpolation. All tracks share the clock and mandatory boundaries; their additional timestamp lists may differ. Consumers must use each track's timestamps instead of assuming uniformly spaced frames or matching sample indices across tracks. The `recording_sampling` metadata describes the sampler policy and tolerances; it does not alter native v1 decoding or the source motion clock.

## C++ boundaries

`FSkeletonDefinition` and `FSkeletonCustomization` contain anatomy and exact identity without actor/component state. `FSkeletonIO` validates and exchanges portable documents; `FSkeletonLibrary` resolves exact saved content. `FSkeletonMotionPlayer` owns human route state. `USkeletonSceneController` owns scene instances, the shared clock, recording, and replay. `FSkeletonBaker` creates derived motion. `FSkeletonRenderer` owns shared joint-group geometry, LOD, and BVH picking.

`FSkeletonResolvedPose` contains ordered parent-local rigid transforms and the animated root. Compose placement above the animated root and hierarchy. Geometry receives customization scale exactly once; recorded local translations already include it. Floor correction is already in the recorded root and must not be applied again.

Treat definitions as immutable after finalization. Preserve loaded recipes verbatim. Stage and validate a complete candidate before replacing visible actors. Never substitute a different customization for a missing reference, silently retarget by joint name, or use simplified display data as exported anatomy.

## Versioned library and publication

See [LIBRARY.md](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LIBRARY) for a ready-to-run JSON import command using the exact tracked two-instance animation. Use `-DataDirectory` to test registration in an empty receiving library. Do not copy its index over an existing user index; import through the application so exact-content conflict checks remain active.

See the [documentation index](https://github.com/bobbyjayblack/project-open-skeleton/wiki/Home) for all project guides and the generated GitHub wiki.


---
Source: [Docs/PROGRAMMING.md](https://github.com/bobbyjayblack/project-open-skeleton/blob/main/Docs/PROGRAMMING.md). Regenerate with `Scripts/build_wiki.py`; edit the repository source to keep both copies aligned.
