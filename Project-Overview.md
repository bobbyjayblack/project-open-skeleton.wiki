# Project Open Skeleton

An Unreal Engine 5 application for interactive skeletal anatomy, beginning with representative adult male and female humans. The long-term goal is anatomically correct, complete skeletons for multiple species, parameterized by dimensions and animated through locomotion and yoga.

The initial implementation targets **Windows desktop and OpenXR VR**. Its original procedural assets contain the conventional **206 adult bones**, individually named and colored. They are educational approximations with authored proportions, not scan-derived models or independently validated anatomical measurements. See [anatomy provenance and limitations](https://github.com/bobbyjayblack/project-open-skeleton/wiki/ANATOMY).

The application also imports externally authored rigid skeletons of arbitrary species, manages multiple instances, and records synchronized timestamped animation. Expand the scene controls above the anatomy selector to import/export, manage instances, record/replay, and control library precomputation. Generic rigs keep their supplied reference pose and play exact matching imported clips; this increment does not supply new species assets, an anatomy editor, or automatic motion retargeting.

## Portable skeletons and animation

| Format | Use |
| --- | --- |
| `.oskel` | Exact definitions and customization recipes |
| `.osanim` | Timestamped animation, instance bindings, and required structures |
| `.osscene` | Scene instances, placements, display settings, and optional animation |
| `.glb` | Self-contained rigid geometry and supported translation/rotation animation exchange |

Native exports include their dependencies and open offline on a computer with an empty library. Species/sex profiles have stable UUIDv5 identities; exact customizations and animations have content-derived UUIDv8 identities with full SHA-256 digests. Scene copies have independent UUIDv4 identities. A UUID reference needs matching library content; a reversible `osk1:` portable code contains the actual bundle, up to the 1 MiB clipboard limit. Use files for larger payloads.

Recorded animation uses a common 120 Hz clock and int64 microseconds. Every simulation sample is retained; extra timestamps are added independently per track to reduce replay error around sharp source motion. Record locks anatomy, placement, and membership while allowing activity changes and individual pauses. Opened replay is paused at zero; close it to restore the prior live scene paused at its previous articulation. Native recordings stream independent two-second chunks and support interrupted-recording recovery.

User data lives in `%LOCALAPPDATA%/ProjectOpenSkeleton/{Library,Cache,Exports,Settings}`. `-SkeletonDataDir` selects another root. Authored library content is never automatically evicted. Derived defaults are **256 GiB disk and 8 GiB decoded RAM**; engine baseline memory and GPU resources are separate. Baking targets the finite registered library, with procedural fallback for unsupported phase combinations or products that fail motion tolerances. Precomputed geometry and motion reduce repeated work; storing every possible camera image or skeleton variation would grow without a useful bound. GPU initialization and Unreal [PSO precaching](https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine) remain separate concerns.

See [native protocol and Python codec](https://github.com/bobbyjayblack/project-open-skeleton/wiki/PORTABLE_FORMAT), [GLB support and limitations](https://github.com/bobbyjayblack/project-open-skeleton/wiki/GLB_EXCHANGE), [Windows controls, structured jobs, and sequence examples](https://github.com/bobbyjayblack/project-open-skeleton/wiki/PROGRAMMING), and [motion cache products and quality results](https://github.com/bobbyjayblack/project-open-skeleton/wiki/MOTION_CACHE). For UUID-preserving GLB round trips, the embedded native payload and visible GLB payload must both validate. External edits create new content; stale embedded anatomy never overrides them.

![Adult reference skeleton in the running Windows application](https://media.githubusercontent.com/media/bobbyjayblack/project-open-skeleton/main/Docs/Images/standing.png)

## Height and anatomical proportions

Enter a standing height in centimeters, then choose an adult anatomical profile:

| Profile | Inclusive height range | User-specified endpoint references |
| --- | --- | --- |
| Male | **65.24–272 cm** | Afshin Ghaderzadeh; Robert Wadlow |
| Female | **62.8–215.16 cm** | Jyoti Amge; Rumeysa Gelgi |

“Bone bi-sections” in the project brief means **bone dimensions and proportions**. The endpoint names establish the requested input limits; the application does not reconstruct those individuals. Each profile has its own reference dimensions and pelvic/thoracic geometry. Height scales the selected reference skeleton and its rig together. It does not predict individual bone shape, pathology, age, or population-specific proportions. At extreme stature, this remains a scaled representative model rather than a validated estimate.

Articulated bones remain rigid. Joint clearance is modeled by location, with separate treatment for skull sutures and fused structures. The conventional count treats each adult hip bone, sacrum, and coccyx as one bone, and includes the six auditory ossicles and hyoid. Anatomical variation can change an individual's count.

## Interaction and motion

- **Default:** Shavasana, lying on the back.
- **Locomotion:** walking, fast walking, jogging, running, and sprinting. These are distinct procedural, in-place previews with different cadence, stride, arm swing, and flight phases.
- **Yoga catalog:** all 39 entries in the [YogaDownload pose guide](https://www.yogadownload.com/yoga-pose-guide.aspx), plus Shavasana and Star. Search the selector by pose name, and use **View pose demonstration** to open the selected guide entry. The catalog includes standing balances, twists, floor poses, arm balances, backbends, and supported inversions. Cat & Cow repeats a breathing-paced spinal movement.
- **Yoga transitions:** return to Shavasana, then follow staged human movements into the selected pose. Floor-to-standing routes use bent knees, a side roll, supported sitting, hands-and-knees, and half kneeling before standing. Direct whole-body flips or somersaults between poses are not acceptable. During a route, the latest new selection is queued until the current supported route completes.
- **Identification toggle:** switch natural bone shading to stable per-bone colors. Select a bone to see its anatomical name, ID, and RGB value. Export all scene mappings to `%LOCALAPPDATA%/ProjectOpenSkeleton/Exports/bone_palette.json`, keyed by instance UUID and bone ID. Repeated copies may share source RGB colors.
- **Desktop:** right-drag to orbit, wheel to zoom, click a bone to inspect/select its instance; **C** toggles scene colors, **Space** pauses the scene, **R** returns selected to rest, **F** focuses selected, **G** fits the scene, **V** toggles VR when available.
- **VR:** OpenXR head tracking and left/right controller pointers operate the world-space control panel. Controller triggers select UI controls and bone identities. No headset-specific SDK is embedded.

The 39-entry scope follows the linked guide, not every posture or optional variation in yoga. [Reference notes](https://github.com/bobbyjayblack/project-open-skeleton/wiki/YOGA_REFERENCE) map each entry to its original movement cues and source. Motion uses authored support positions and inverse kinematics; continuous balance, contact forces, and anatomical accuracy are not validated. [Motion details](https://github.com/bobbyjayblack/project-open-skeleton/wiki/MOTION) describe the staged routes, contact assumptions, and procedural limitations.

![Supported Headstand in the expanded yoga catalog](https://media.githubusercontent.com/media/bobbyjayblack/project-open-skeleton/main/Docs/Images/yoga-headstand.png)

Stable colors and exported labels assist external LLM and vision pipelines; no recognition service is bundled or guaranteed to identify a bone. Display shading, antialiasing, UI overlays, and occlusion must be considered when using screenshots as training or evaluation data.

Identification mode uses unlit materials, manual exposure, a gamma-only output pass, and disabled antialiasing. The tested SDR capture recovers reference palette values exactly for many visible bones, with one-level channel rounding on others. Match nearby palette colors rather than assuming every captured pixel is a lossless integer label; HDR, resizing, compression, and external captures require separate validation.

![Stable per-bone identification colors](https://media.githubusercontent.com/media/bobbyjayblack/project-open-skeleton/main/Docs/Images/identification.png)

## Open and run

### Requirements

| Use | Requirements |
| --- | --- |
| Run a packaged desktop build | 64-bit Windows 10/11, a DirectX 12-capable GPU/driver for the tested renderer, and the Unreal prerequisite runtime installer supplied with the package. Keep the package's `Engine` and `OpenSkeleton` directories beside the launcher. Unreal Editor, Python, Git and a compiler are not required to run that package. |
| Build/run from this repository | Unreal Engine **5.8**, PowerShell **5.1+**, Git and Git LFS, Visual Studio 2022 Build Tools or IDE with a supported MSVC x64/x86 C++ toolchain, and Windows SDK **10.0.19041.0+**. Tested locally with MSVC 14.44 and SDK 10.0.26100. Unreal supplies the needed Python 3 and .NET build runtime. |
| Asset authoring/setup helper | Blender is used for optional asset authoring and checked by `Setup.ps1`; original procedural generation itself uses Unreal's Python standard library. No additional Python packages are needed. |
| Optional VR | An OpenXR-compatible headset/controllers and the vendor's active OpenXR runtime. Desktop use needs no headset; physical VR verification is pending. |

Hardware minimums have not been established. The measured 64-model workloads used an i9-13900K, RTX 4090 and 64 GiB RAM; see [performance and memory results](https://github.com/bobbyjayblack/project-open-skeleton/wiki/PORTABLE_VALIDATION#measured-64-model-performance). The local Development package is approximately 1.08 GB, and the full build/test workspace was approximately 12.68 GB before this documentation/snapshot update, excluding the separately installed engine. Allow additional space for Unreal, build temporaries and user data. The 256 GiB disk/8 GiB decoded RAM cache settings are upper budgets, not eagerly allocated requirements.

### Build and launch

From a PowerShell terminal at the repository root:

```powershell
git lfs install --local
git lfs pull
.\Scripts\Setup.ps1
.\Scripts\Build.ps1
.\Scripts\GenerateContent.ps1
.\Scripts\Launch.ps1
```

`Build.ps1` builds the editor target. `GenerateContent.ps1` deterministically regenerates anatomy data and creates the Unreal materials/map. The generated source assets are included in the repository; regeneration is useful after changes to the generator or when starting without those assets.

```powershell
# Open the Unreal editor
.\Scripts\Launch.ps1 -Editor

# Launch using an available OpenXR headset
.\Scripts\Launch.ps1 -VR

# Build the game target, or package a standalone Windows application
.\Scripts\Build.ps1 -Target Game
.\Scripts\Package.ps1

# Validate geometry and run Unreal protocol, motion, scene, GLB and cache tests
.\Scripts\Test.ps1

# Standard-library codec checks and a ready-to-run scripted sequence job
. .\Scripts\UnrealEnvironment.ps1
$skeletonPython = Join-Path (Get-UnrealRoot) 'Engine/Binaries/ThirdParty/Python3/Win64/python.exe'
& $skeletonPython .\Scripts\test_skeleton_codec.py -v
& $skeletonPython .\Scripts\create_sequence_example.py .\Saved\ExampleSequence
```

Use `Setup.ps1 -InstallMissing` to install supported missing tools. Engine downloads use Epic's official installation flow. Existing compatible installations are reused. No paid assets, plugins, cloud services, or additional Python packages are required. See [setup and troubleshooting](https://github.com/bobbyjayblack/project-open-skeleton/wiki/SETUP).

## Repository layout

| Path | Purpose |
| --- | --- |
| `AGENTS.md` | Project requirements and instructions for future contributors |
| `Source/OpenSkeleton/` | C++ anatomy rendering, motion, UI, and desktop/VR viewer |
| `Content/Data/` | Male/female triangle meshes, anatomical IDs, colors, rig manifests, and yoga references |
| `Library/` | Versioned 0.98 MB user-library snapshot with exact skeleton and animation records |
| `Content/Materials/`, `Content/Maps/` | Generated Unreal materials and the application map |
| `Scripts/generate_anatomy.py` | Reproducible original geometry generation and structural checks |
| `Scripts/` | Environment checks, generation, builds, launching, and packaging |
| `Docs/` | Anatomy, motion, setup, and validation notes |

Additional species should introduce documented reference geometry, dimensions, rig anatomy, and motion constraints. Human proportions and the 206-bone convention must not be generalized to another species without evidence.

The supplied [Library snapshot](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LIBRARY) contains one human definition, one customization and a short two-instance animation. Import its `.osanim` through the app or the documented JSON job to register the complete snapshot in a receiving library. Runtime user data remains separate; packaging never overwrites it. The snapshot is backed up in Git, while later personal imports and recordings need their own backups.

## Documentation and license

The [documentation index](https://github.com/bobbyjayblack/project-open-skeleton/wiki/Home) and [GitHub wiki](https://github.com/bobbyjayblack/project-open-skeleton/wiki) cover setup, anatomy, motion, portable formats, programming, the Library and validation. The wiki is generated from the repository documents using `Scripts/build_wiki.py`.

[LICENSE.md](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LICENSE) permits anyone to use, modify and share this project's original code and assets for **non-profit, noncommercial purposes**. Commercial use requires separate permission. This is a custom source-available license; Unreal Engine and other third-party materials retain their own terms.

## Accuracy and asset provenance

All current bone meshes are generated specifically for this project. No third-party anatomical meshes or animation clips are bundled. The assets are replaceable so that independently reviewed geometry and anthropometric datasets can improve fidelity without replacing the application controls.

The distinction between joints matters: synovial joints contain an articular cavity, while fibrous and cartilaginous joints connect bones differently. See [OpenStax joint classification](https://openstax.org/books/anatomy-and-physiology/pages/9-1-classification-of-joints). Stature estimation requires documented reference populations and uncertainty; see [NIST SWGANTH stature guidance](https://www.nist.gov/system/files/documents/2018/03/13/swganth_stature_estimation.pdf). These sources inform the requirements; they do not validate the generated meshes.

Portable protocol, scene, GLB, cache and packaged-interface evidence is recorded in [Docs/PORTABLE_VALIDATION.md](https://github.com/bobbyjayblack/project-open-skeleton/wiki/PORTABLE_VALIDATION), including the 26 passing Unreal suites, five Python codec tests, and independent recording comparisons within the 1 mm / 0.1 degree target. Earlier anatomy and yoga evidence remains in [Docs/VALIDATION.md](https://github.com/bobbyjayblack/project-open-skeleton/wiki/VALIDATION). Physical VR testing depends on available hardware and must be reported separately from a desktop build.

The packaged 64-model benchmarks pass the 33.3 ms p95 gate for both repeated templates and distinct anatomy at 1920×1080 on an i9-13900K / RTX 4090. Warm recording p95 is **9.435 ms repeated and 13.729 ms distinct**. This does not mean uninterrupted 60 fps: the distinct-anatomy runs average **48.11–52.80 fps including recording start/save**, with saves blocking for **39.87–52.09 seconds** and occasional recording frames up to **0.896 seconds**. The [measured performance tables](https://github.com/bobbyjayblack/project-open-skeleton/wiki/PORTABLE_VALIDATION#measured-64-model-performance) include loading, memory, all frame-time phases and remaining responsiveness limits.

The current local Windows Development package is at `Builds/Windows/Development/OpenSkeleton.exe`. Keep its sibling `Engine` and `OpenSkeleton` directories alongside it. Packaged builds are ignored by Git; reproduce them with `Package.ps1`. No headset was available during initial implementation, so vendor runtime installation and hardware testing are deferred.


---
Source: [README.md](https://github.com/bobbyjayblack/project-open-skeleton/blob/main/README.md). Regenerate with `Scripts/build_wiki.py`; edit the repository source to keep both copies aligned.
