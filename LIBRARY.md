# Versioned Library snapshot

The repository's `Library/` directory contains an exact snapshot of the persistent user Library captured on 2026-09-05. Its three original data files total **981,390 bytes (0.98 MB)**, excluding this documentation and the checksum manifest. It contains one 206-bone, 20-joint human definition, one customization, and one two-instance animation. It is a supplied example library, not the complete set of possible skeletons or generated motion caches.

| File | Bytes | Purpose |
| --- | ---: | --- |
| `index.json` | 365 | Exact customization lookup record |
| `Definitions/d027a97d4795c8b8d8d64999aaf31bbdda8ef9c1b95f19d27677803aab60837c.oskel` | 462,911 | Immutable anatomy definition |
| `Animations/fb4e4d96-0a23-81da-b845-0f892a39109a.osanim` | 518,114 | Self-contained two-instance recording |

The profile UUID is `b1674703-5e20-5a2e-a1ca-2aa797f2270f`; the customization UUID is `7eb0bb9d-5f9d-84fc-91fe-0bbc63040309`. The animation lasts **2,333,333 microseconds**, with two tracks and 562 total samples. This is the existing user-library recording, not the later benchmark recording or a newly regenerated adaptive-quality fixture. Its inclusion establishes portability, not physiological or off-grid motion accuracy.

## Open or import the supplied library

Open the `.osanim` above through **Library, import & export** in the running application. It carries the exact customization and all required geometry, opens paused at time zero, and can be played without the originating library. The definition-only `.oskel` is an immutable library object and intentionally has no customization; use the animation to import this snapshot's complete dependency closure.

For programmatic registration, build/package first, then run from the repository root:

```powershell
New-Item -ItemType Directory -Force .\Saved\LibraryImport | Out-Null
$skeletonAnimation = (Resolve-Path .\Library\Animations\fb4e4d96-0a23-81da-b845-0f892a39109a.osanim).Path
$skeletonJob = @{version=1; operation='import'; input=$skeletonAnimation} | ConvertTo-Json
[IO.File]::WriteAllText((Join-Path (Get-Location) 'Saved/LibraryImport/import.json'), $skeletonJob)
.\Scripts\RunSkeletonTask.ps1 -Task .\Saved\LibraryImport\import.json
```

This registers exact records in `%LOCALAPPDATA%/ProjectOpenSkeleton/Library`; conflicting content is rejected. Add `-DataDirectory .\Saved\LibraryImport\Data` to use an isolated receiving library. Do not replace an existing user's `index.json` by copying the snapshot over it.

The runtime continues to write under `%LOCALAPPDATA%/ProjectOpenSkeleton`, or an explicit `-SkeletonDataDir`. It does not write into the repository snapshot or automatically install that snapshot during packaging. Import the supplied recording when needed. This avoids replacing user content on updates.

## Validation, backups and regeneration

`Library/manifest.json` lists byte counts and SHA-256 file checksums for the three original files. Native validation additionally verifies canonical content digests, hierarchy and animation bindings:

```powershell
. .\Scripts\UnrealEnvironment.ps1
$skeletonPython = Join-Path (Get-UnrealRoot) 'Engine/Binaries/ThirdParty/Python3/Win64/python.exe'
& $skeletonPython .\Scripts\skeleton_codec.py validate .\Library\Animations\fb4e4d96-0a23-81da-b845-0f892a39109a.osanim
```

Git preserves this exact snapshot. New imports, customizations, live recordings and exports require separate backups or an intentional reviewed snapshot update. Code regeneration cannot reproduce an arbitrary recording's original instance UUIDs or input timing. Derived `Cache` content can be rebuilt and is excluded from this snapshot; the authored Library is never automatically evicted. See [cache policy](https://github.com/bobbyjayblack/project-open-skeleton/wiki/MOTION_CACHE) and [portable data contracts](https://github.com/bobbyjayblack/project-open-skeleton/wiki/PORTABLE_FORMAT).

The project's original snapshot content is covered by [LICENSE.md](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LICENSE). Check ownership and redistribution rights before adding future third-party imports.


---
Source: [Docs/LIBRARY.md](https://github.com/bobbyjayblack/project-open-skeleton/blob/main/Docs/LIBRARY.md). Regenerate with `Scripts/build_wiki.py`; edit the repository source to keep both copies aligned.
