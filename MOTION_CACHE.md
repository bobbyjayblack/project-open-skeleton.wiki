# Reproducible motion caches

`Scripts/Package.ps1` builds the Editor, generates bundled rigid render assets, runs `SkeletonMotionBake`, and then cooks and stages the Windows application. The motion commandlet writes `Content/Data/Motion/<customization_uuid>/<product>.osanim` and `catalog.json`. These generated files are excluded from Git and included in the package as ordinary portable data. The bundled profiles use their authored reference heights: male 175 cm and female 162 cm.

Each profile attempts 136 products: 46 held poses or repeating cycles, 40 entries from Shavasana, 40 exits to Shavasana, five gait starts, and five standard gait stops. The catalog lists available products and gives a detailed reason for each product that retains procedural playback. Cat & Cow is an eight-second repeating cycle. Gait periods come from the same cadence constants as procedural motion.

| Product | Playback |
| --- | --- |
| `hold-N` | One resolved frame for a static activity |
| `loop-N` | One complete gait or Cat & Cow cycle |
| `entry-N` | The supported route from Shavasana to the activity |
| `exit-N` | The supported route back to Shavasana |
| `start-N` | Two-second standing-to-gait ramp, beginning at gait phase zero |
| `stop-N` | 1.5-second gait-to-standing ramp, beginning at full weight and phase zero |

Activity numbers are the stable `ESkeletonActivity` values. A stop requested midway through a stride or during a partial start continues procedurally with that exact phase and weight. Pausing preserves the current cache cursor. Imported arbitrary rigs play their matching clips and are not assigned the human motion catalog.

The product baker evaluates at 120 Hz and includes authored route boundaries and actual gait support events, such as the time the controlling leg-reach constraint changes. It tests interpolation at interval midpoints against world-joint position and rotation, refining to at most 480 Hz between events when needed. A product that still exceeds 0.5 mm or 0.1 degree at those checks is rejected; runtime continues using the procedural evaluator. These selected probes do not prove an error bound at every possible playback timestamp. They check numerical agreement with the authored motion, not anatomical or clinical correctness. Revision-bound quality markers retain the exact failing interval and joint errors so unchanged products are not repeatedly evaluated.

Authored live recordings and scripted sequences have a separate sampling policy: every mandatory 120 Hz sample is retained, with adaptive interior timestamps to preserve sharp source curvature. They do not inherit the product cache's 480 Hz refinement ceiling. See [PORTABLE_FORMAT.md](https://github.com/bobbyjayblack/project-open-skeleton/wiki/PORTABLE_FORMAT#instances-animations-and-sampling). During live recording, built-in source poses use the procedural evaluator so cache activation cannot change the recorded reference midway through a clip.

`OpenSkeleton.Build.cs` computes a SHA-256 revision from sorted relative source paths and source bytes. Editor and Game builds from the same sources receive the same revision. Every product stores this revision, its product name, and its exact customization binding. Runtime validates native content and these bindings before accepting a user cache or bundled product. Changing evaluator sources invalidates old motion caches while preserving authored library exports.

Cache reads and decoding occur on a background worker. Until a verified product is available, the current procedural evaluator supplies the pose. The RAM budget includes decoded motion and geometry; cache eviction preserves active entries. The disk policy applies to generated user caches, while shipped content remains read-only. Standard reference products can be reused directly from the package; custom height variants can be generated in the persistent user library.

Run the motion commandlet directly after an Editor build:

```powershell
. .\Scripts\UnrealEnvironment.ps1
$skeletonEngine = Get-UnrealRoot
& (Join-Path $skeletonEngine 'Engine/Binaries/Win64/UnrealEditor-Cmd.exe') "$PWD/OpenSkeleton.uproject" -run=SkeletonMotionBake -unattended -nop4 -nosound -NullRHI
```

`-Output=<directory>` writes an alternate output directory. Completed valid products and quality rejection results are reused on subsequent runs. The final catalog is published after every product has been attempted; quality failures use procedural playback, while corrupt source data or file I/O failures stop packaging.

## Verified bundled result

The 2026-09-05 UTC packaged bake for evaluator `801548714c276ca86c482897ec123f1057f3d9c5d8090c03b7b8265398d60df2` produced 48 accepted products and 88 quality fallbacks for each reference profile. The accepted set contains all 40 static holds, the Walking and Cat & Cow loops, and Bridge, Shoulderstand, and Wheel entries/exits. The remaining four gait loops, all ten standard gait ramps, and the other supported pose routes retain procedural playback. The pipeline implements and evaluates every candidate; the current authored motion does not meet the cache interpolation tolerance for every candidate.

The final package's motion bake completed without source or file I/O errors and generated 47,698,775 bytes including detailed rejection markers. Independent Python validation checked all 96 native products, 12,596 pose samples, and 176 quality markers. After the final adaptive-recording and renderer corrections, decompression and SHA-256 verification of the actual shipped chunks confirmed identical geometry, pose samples, bindings, and quality outcomes. The catalog revision matches both the Editor and Game build definitions. Walking's previously failing knee interval now passes because its actual reach-cap crossover is sampled explicitly. Remaining errors include near-extended knee curvature and elbow mismatches near route endpoints; increasing the permitted cache error would hide those disagreements, so these products remain uncached. See the generated catalog for exact times, joints, and measured errors. Local evidence is recorded in `Saved/PortableFinalPackage.log`, `Saved/BundledMotionVerification.json`, and `Saved/BundledPayloadComparison.json`, which are excluded from Git.

## Versioned library and publication

The tracked [Library snapshot](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LIBRARY) is authored content and contains no derived cache products. Importing it registers the finite supplied content; background baking can then create derived products under the receiving data directory. Neither packaging nor cache eviction updates the Git snapshot. The 256 GiB/8 GiB limits are budgets, not preallocated storage.

See the [documentation index](https://github.com/bobbyjayblack/project-open-skeleton/wiki/Home) for all project guides and the generated GitHub wiki.


---
Source: [Docs/MOTION_CACHE.md](https://github.com/bobbyjayblack/project-open-skeleton/blob/main/Docs/MOTION_CACHE.md). Regenerate with `Scripts/build_wiki.py`; edit the repository source to keep both copies aligned.
