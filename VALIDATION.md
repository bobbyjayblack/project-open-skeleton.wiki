# Validation record

**Current portable-library increment:** see [PORTABLE_VALIDATION.md](https://github.com/bobbyjayblack/project-open-skeleton/wiki/PORTABLE_VALIDATION) for the 20-suite protocol/scene/GLB/cache verification, packaged application exercise, and 64-model performance measurements. The remainder of this page preserves the earlier YogaDownload baseline and its historical interaction limitations; it is not the current portable-interface validation status.

The **39-entry YogaDownload implementation** passed its final Windows editor build on **Unreal Engine 5.8.0** and automation run: **7 suites succeeded, 0 failed, 0 warnings**, recorded in `Saved/Automation/index.json` at `2026.09.05-00.08.54`. The Windows Development package also built and launched successfully. These results include the Prayer Twist intermediate hand-target adjustment. All 39 guide entries are selectable alongside Shavasana, Star, and the five gaits, for **46 activities** total.

The final package's default scene and controls were visually inspected, the fresh Prayer Twist capture was reviewed, and a native packaged smoke run verified rendering, identification colors, and palette export. **Packaged clicking and typing remain unverified:** the Windows Computer Use helper returned `failed to activate captured window` twice after refresh and retry. The smoke run drives the model directly; it does not establish that clicking or typing was tested. This interaction gap is a tool limitation, not a request for user action or evidence that the controls failed.

This establishes a working educational prototype. It does not establish scientifically accurate anatomy, physical balance, or exact reconstruction of the reference demonstrations.

## Automated verification

The completed final run uses the `OpenSkeleton.Motion` prefix:

| Suite | Verified scope |
| --- | --- |
| `ProfilesAndJointLimits` | Both profiles at minimum, reference, and maximum height; all 46 activities; 24 samples per gait or repeating cycle; finite normalized transforms, fixed segment lengths, and authored elbow/knee limits. |
| `RestingAndGaitBehavior` | Shavasana and Mountain orientation, gait support/flight behavior, finite interpolation, and exact blend endpoints. |
| `ContinuousSupportedTransitions` | **540 routes:** all 45 non-rest activities in both directions at six profile/height combinations; intermediate orientation, support placement, pelvis/head movement, floor clearance, and endpoint continuity. |
| `PelvisAnchorInterpolation` | World-pelvis interpolation stays on its intended path while the root rotates. |
| `AnimatedGaitRampContinuity` | **210 ramp cases**, including three stop offsets and two starting weights; moving-source comparisons and continuity at toe-off/landing. |
| `PlaybackRequests` | Queued selections, pause, height changes during articulation, gait-to-rest playback, and Cat & Cow finishing its current cycle at neutral before departing. |
| `YogaGuideCatalog` | All 39 source entries map to unique selectable activities and source IDs; linked entry cues; distinct endpoint shapes across profiles/heights; inversion and arm-balance geometry; Wheel's arch; Cat & Cow's opposing spinal phases, retained supports, and continuous cycle boundary. |

The transition suite samples joint transforms at **30 Hz** and probes actual mesh vertices for floor clearance approximately **twice per second and at each stage endpoint**, before the renderer applies its floor lift. Its checks include source-to-first-interpolated-frame continuity as well as per-frame limits. These are geometric regression thresholds, not physiological tolerances.

The **600 trajectory JSON files** under `Saved/TransitionDiagnostics` comprise **540 route traces and 60 full gait ramp traces**. They contain paths, exact rotations, support targets, and metrics. Metrics for all 210 ramp cases are in `Saved/TransitionDiagnostics/Metrics/gait_ramps.json`. Gait ramps are compared with their moving source gait, since sprinting legitimately moves farther per frame than a slow supported floor transition. Separate small-time probes check the source at toe-off and landing.

Automation uses `NullRHI`; it does not render images or establish visual fidelity. The final report includes the adjusted Prayer Twist route.

## Reference and render coverage

All 39 source pages' written instructions and video availability were checked. **35 have representative video frames reviewed; Eagle, Chair, Mountain, and Tree exposed no player and use reviewed still images.** Timestamps, occluded contacts, props, instructor assistance, and differences between sampled footage and the selected application variant are recorded in [the reference record](https://github.com/bobbyjayblack/project-open-skeleton/wiki/YOGA_REFERENCE) and `Content/Data/yoga_reference.json`. These are sampled observations, not full continuous video reviews.

Two full catalog endpoint captures completed:

| Profile and requested height | View | Coverage |
| --- | --- | --- |
| Male, 175 cm | Yaw 150 degrees | All 39 guide endpoints. |
| Female, 215.16 cm | Yaw 70 degrees | All 39 guide endpoints; capture completed at 00:05:22. The full `YogaCatalog_33_070.png` image confirms Adult female and displayed height 215.16; the log records `-SkeletonHeight=215.16`. |

Catalog captures accelerate transitions to inspect endpoints. They cannot validate normal-speed movement. Files are `Saved/Screenshots/WindowsEditor/YogaCatalog_<activity>_150.png` and `YogaCatalog_<activity>_070.png`.

Separate normal-speed captures, including return to Shavasana, cover:

| Profile and height | Activity | Captured frames | Review status |
| --- | --- | ---: | --- |
| Male, 175 cm | Headstand (29) | 81 | All captured frames reviewed; no observed flips. |
| Female, 62.8 cm | Cat & Cow (19) | 69 | All captured frames reviewed; no observed flips. |
| Male, 175 cm | Bow (17) | 108 | All captured frames reviewed; no observed flips. |
| Male, 272 cm | Shoulderstand (37) | 26 | All captured frames reviewed; no observed flips. |
| Male, 175 cm | Prayer Twist (33) | 79 | Fresh frames 000–078 reviewed, including an enlarged frame 034; correct sternum preparation, retained elbow brace, and no observed flips or support loss. |

The motion requirement remains **no somersaults or direct whole-body lying-to-standing blends**. Routes use staged support transfers; intentional inversions establish their head, forearm, shoulder, or hand support before raising the legs. Numerical and visual checks complement one another. Discrete captures do not establish every intervening frame, force balance, or every possible stature and interaction. See [the motion contract](https://github.com/bobbyjayblack/project-open-skeleton/wiki/MOTION).

## Final build, packaging, and interaction status

| Check | Current status |
| --- | --- |
| Final editor build | Succeeded, including the Prayer Twist intermediate adjustment. |
| Final seven-suite report | **7 succeeded, 0 failed, 0 warnings** at `2026.09.05-00.08.54`. |
| Final Prayer Twist normal-speed review | Fresh 79-frame sequence reviewed; no observed flips or support loss. |
| Female maximum-height display | Adult female and **215.16 cm** confirmed in the full captured UI; exact command-line height also confirmed in the log. |
| Windows Development package | `Saved/YogaPackaging.log` records `BUILD SUCCESSFUL`, exit code 0, in **44.97 seconds**. |
| Packaged launch and initial UI | Launched and visually inspected: default Shavasana, 39-guide-entry count, search field, and source button correctly disabled at rest. |
| Packaged reference metadata | Packaged `yoga_reference.json` SHA-256 matches the source file. |
| Packaged interactive controls | Clicking and typing not verified; window activation failed twice after refresh/retry. Search, hotkeys, profile/height edits, pause, source-link activation, and bone inspection are not claimed as final-package interaction successes. |
| Packaged native smoke run | Passed with a clean exit at `2026.09.05-00.12.49` in `Saved/YogaPackagedSmoke.log`; produced three renders and the verified palette export. |

The packaged smoke run produced three **1600 × 1000** images under `Builds/Windows/Development/OpenSkeleton/Saved/Screenshots/Windows`: `Skeleton_Resting.png` at 00:12:21, `Skeleton_Standing.png` at 00:12:42, and `Skeleton_Identification.png` at 00:12:45. The standing and identification outputs were visually reviewed; README screenshots were refreshed from these actual packaged renders.

The export at `Builds/Windows/Development/OpenSkeleton/Saved/Exports/bone_palette.json`, written at 00:12:45, contains `adult_male`, height **175 cm**, **Mountain**, **206 entries**, **206 unique bone IDs**, and **206 unique RGB triples**. This verifies the model-driven rendering/color/export path, separately from the unverified packaged click/typing path.

No additional software installations were needed during implementation; compatible development tools were already installed.

## Retained anatomy and identification checks

The following checks were completed earlier, on **2026-09-04**, and are retained as evidence for the unchanged assets and identification pipeline. They are not new final-build UI or packaging results.

- The generator's read-only `--check` reproduced both stored anatomy profiles. Each has **206 bones, 20 rig joints, 78,352 triangles, and 442 constituent closed pieces**. Checks covered unique IDs/colors, rig references, finite vertices, valid indices, nondegenerate faces, standing bounds, and consistent constituent winding.
- Source triangles use conventional outward winding; Unreal's import path reverses the second and third indices to match its normal-generation convention. Closed constituent pieces do not imply a collision-free union of all bones.
- Real resting, standing, and identification renders were inspected; camera framing, panel fit, winding, and movable lighting were corrected. Earlier evidence remains at `Saved/Screenshots/WindowsEditor/Skeleton_Resting.png`, `Skeleton_Standing.png`, and `Skeleton_Identification.png`.
- Earlier packaged UI checks changed male to female, entered **62.8 cm**, selected Downward dog, inspected the Right parietal bone, and toggled colors with **C**. The export contained **206 entries, 206 unique IDs, and 206 unique RGB triples**, with the selected profile, height, and activity. Final-build interaction and native smoke coverage are recorded separately above.

Identification mode uses unlit materials, gamma-only output, antialiasing disabled, and manual exposure. The earlier identification capture contained **4,233 exact palette-matching pixels representing 79 visible bone IDs**; some other sampled channels differed by one 8-bit value due to rounding.

This is not a lossless semantic mask. Occlusion, silhouettes, UI, display transforms, and image processing affect interpretation. The JSON palette supplies stable identities and source colors. No external LLM or vision recognition system was validated.

## Reproduce the checks

Run from the repository root in PowerShell:

```powershell
.\Scripts\Setup.ps1
.\Scripts\Build.ps1
.\Scripts\GenerateContent.ps1
.\Scripts\Test.ps1
.\Scripts\Package.ps1 -Configuration Development
& '.\Builds\Windows\Development\OpenSkeleton.exe'
```

`Test.ps1` includes the generator's read-only `--check` and exports the automation report to `Saved/Automation`.

To reproduce the verified native packaged smoke run:

```powershell
& '.\Builds\Windows\Development\OpenSkeleton.exe' -SkeletonSmoke -NoHMD -windowed -ResX=1600 -ResY=1000
```

The run captures resting, standing, and identification states, exports the palette, and exits. It drives the model directly without clicking the controls.

For both catalog views:

```powershell
.\Scripts\ReviewYogaCatalog.ps1 -Height 175 -Yaw 150
.\Scripts\ReviewYogaCatalog.ps1 -Female -Height 215.16 -Yaw 70
```

For normal-speed motion and return-to-rest review:

```powershell
.\Scripts\ReviewTransitions.ps1 -Activity 29 -Height 175 -ReturnToRest
.\Scripts\ReviewTransitions.ps1 -Activity 19 -Female -Height 62.8 -ReturnToRest
.\Scripts\ReviewTransitions.ps1 -Activity 17 -Height 175 -ReturnToRest
.\Scripts\ReviewTransitions.ps1 -Activity 37 -Height 272 -ReturnToRest
.\Scripts\ReviewTransitions.ps1 -Activity 33 -Height 175 -ReturnToRest
```

Timed `Transition_*.png` frames appear in `Saved/Screenshots/WindowsEditor`, with phase labels in `Saved/Logs/OpenSkeleton.log`. Review the entire captured sequence, including support changes and return to rest. For interactive checks, use the panel to change profile/height, search and select poses, pause, open the source demonstration, inspect a bone, press **C**, and export the palette. Editor exports use `Saved/Exports`; packaged runs use `Builds/Windows/Development/OpenSkeleton/Saved/Exports`. The inspector displays the full local export path.

Logs, screenshots, reports, exports, and packaged binaries are generated local artifacts excluded from Git. Rerun the commands to recreate them.

## Remaining limits

- Bone surfaces are original procedural educational shapes. Height uniformly scales each authored profile; proportions and joint spaces are not validated anthropometry, especially at extreme stature. The models do not reconstruct the named endpoint individuals.
- The compact rig simplifies fingers, scapular movement, individual vertebrae, and other joint relationships. Rigid bone identities do not imply independent articulation of all 206 bones. Gathered hands approximate a clasp without individually interlaced fingers.
- Movement is procedurally authored, not motion-captured or an exact reconstruction of the videos. Whole-body self-collision, physiological forces, balance, and accurate continuous hand/foot contact are not modeled. Props and instructor assistance in some references are not simulated.
- The user has no headset available. OpenXR support is prepared for later use, but no runtime was installed and no physical headset, tracking, controller interaction, or VR performance validation was performed.

See [anatomy scope](https://github.com/bobbyjayblack/project-open-skeleton/wiki/ANATOMY), [motion assumptions](https://github.com/bobbyjayblack/project-open-skeleton/wiki/MOTION), and [setup](https://github.com/bobbyjayblack/project-open-skeleton/wiki/SETUP) for implementation details and prerequisites.

## Versioned library and publication

This document retains the earlier anatomy/yoga observations. Current portable-format and measured 64-model evidence is in [PORTABLE_VALIDATION.md](https://github.com/bobbyjayblack/project-open-skeleton/wiki/PORTABLE_VALIDATION). The separately versioned [Library snapshot](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LIBRARY) was checked for native integrity and exact source bytes; that does not extend these anatomical validation claims.

See the [documentation index](https://github.com/bobbyjayblack/project-open-skeleton/wiki/Home) for all project guides and the generated GitHub wiki.


---
Source: [Docs/VALIDATION.md](https://github.com/bobbyjayblack/project-open-skeleton/blob/main/Docs/VALIDATION.md). Regenerate with `Scripts/build_wiki.py`; edit the repository source to keep both copies aligned.
