# Portable skeleton format v1

Project Open Skeleton uses content-addressed anatomy and exact customization recipes. A UUID is an identifier, not compressed geometry: resolving a reference requires the corresponding local library records. A native file or portable code contains the records needed to reconstruct its structures offline.

The standard-library implementation is `Scripts/skeleton_codec.py`; the Unreal implementation is `FSkeletonData`, `FSkeletonIO`, `FSkeletonAnimationReader`, `FSkeletonAnimationWriter`, and `FSkeletonLibrary`. Committed cross-language fixtures are in `Content/Data/PortableFixtures`. Native geometry and animation are independent of Unreal asset serialization.

## Identity

All UUID strings use lowercase hexadecimal with hyphens. Profile identity is UUIDv5 using the standard URL namespace `6ba7b811-9dad-11d1-80b4-00c04fd430c8` and this exact UTF-8 name:

```text
https://github.com/bobbyjayblack/project-open-skeleton/profile/v1/{species_key}/{sex_key}
```

Classification keys contain 1–160 lowercase ASCII letters, digits, `.`, `_`, `:`, or `-`. Built-in humans use `ncbi:9606` with `male` or `female`; missing imported classifications use `unknown`.

| Identity | Derivation |
| --- | --- |
| `profile_uuid` | UUIDv5 of the species/sex name above. |
| Definition digest | SHA-256 of its canonical semantic definition, including geometry, metadata, joint hierarchy, palette, and classification. |
| Rig digest | SHA-256 of the canonical object containing the ordered joint records. |
| `customization_uuid` | UUIDv8 derived from SHA-256 of `{profile_uuid, definition_digest, recipe}`. |
| `instance_uuid` | Independently generated UUIDv4 with explicit RFC version and variant bits. |
| `animation_uuid` | UUIDv8 derived from the canonical animation manifest described below. |

For a content UUIDv8, take the first 16 bytes of the SHA-256 digest, set byte 6's upper nibble to `8`, and set byte 8's upper two bits to `10`. Retain the complete SHA-256 digest alongside the UUID. A UUID with different full content is a conflict and cannot overwrite an authored record.

The v1 customization recipe is exactly `{"uniform_scale": positive_float64}`. A geometry or joint edit produces a new definition. Preserve a loaded recipe exactly; reconstructing it from rounded height text changes identity. Camera, selection, current pose, playback time, pause, and the identification display toggle are outside customization identity.

The built-in human motion flag is included in definition identity. Native imports claiming this flag must match the exact bundled human definition digest. Matching names, bone count, sex, or joint IDs alone never grants procedural human-motion compatibility. Generic species and altered anatomy may use supplied reference poses and matching imported clips.

## Canonical hashing codec

This is a hashing representation of semantic JSON, not the native file layout. All counts and lengths below are unsigned little-endian 64-bit values. String lengths count UTF-8 bytes. Object keys are ordered by their UTF-8 byte sequences; array order remains significant.

| Value | Encoding |
| --- | --- |
| Null | ASCII `n` |
| Boolean | ASCII `t` or `f` |
| Number | ASCII `d`, then IEEE-754 float64 little-endian |
| String | ASCII `s`, uint64 length, then UTF-8 bytes |
| Canonical lowercase UUID string | ASCII `u`, then the 16 UUID bytes in RFC network order |
| Array | ASCII `a`, uint64 count, then the encoded elements |
| Object | ASCII `o`, uint64 count, then each key's uint64 byte length, UTF-8 key bytes, and encoded value |

All JSON numbers use the number encoding regardless of whether their textual spelling contains a decimal point. Negative zero canonicalizes to positive zero. Non-finite numbers are rejected. UUID-shaped lowercase string values are automatically represented by the UUID tag; object keys always retain their string encoding. Nesting is limited to 64 levels.

Generated digests and content UUIDs are excluded from the semantic object they identify. Profile UUIDs and instance UUIDs are meaningful bindings and are included where specified. Compression settings, container offsets, recording UTC start, and container kind do not affect animation identity.

The native JSON reader rejects invalid UTF-8, duplicate fields, and field names that collide under case-insensitive comparison. Avoid metadata keys that differ only in case; Unreal's JSON object storage cannot distinguish them reliably. Bone and joint IDs are also checked for case-insensitive collisions.

## Native container and schema

`.oskel`, `.osanim`, and `.osscene` use the same container and select the manifest kind `skeleton`, `animation`, or `scene`. File extensions do not alter decoding. Native exports include every referenced definition and customization, deduplicated by full digest/UUID within the document. They need no network or originating library.

The fixed 28-byte header is:

| Offset | Field |
| --- | --- |
| 0 | Eight ASCII bytes `OSKBNDL1` |
| 8 | uint32 version, currently `1` |
| 12 | uint32 flags, currently `0` |
| 16 | uint64 UTF-8 manifest byte length |
| 24 | uint32 chunk count |
| 28 | Manifest JSON, followed immediately by the chunk payloads |

The manifest contains `format`, `version`, `kind`, `duration_us`, `start_utc`, `identification`, `metadata`, `definitions`, `customizations`, `instances`, `tracks`, and `chunks`. Animation manifests also contain `animation_digest` and `animation_uuid`.

Every chunk descriptor contains `id`, `encoding: "zlib"`, `sha256`, `compressed_length`, `uncompressed_length`, and `offset`. Lengths and offsets are canonical nonnegative decimal strings, preserving int64 precision across JSON implementations. Offsets are relative to the first payload byte. Descriptors must describe contiguous payloads in order, with unique IDs, no gaps, overlaps, truncation, or trailing file bytes. SHA-256 identifies the uncompressed payload. Each chunk is a separate complete zlib stream.

Limits are 64 MiB for the manifest, 256 MiB decoded per chunk, one million chunks, 1,024 definitions, 4,096 customizations, 1,024 instances, and 1,024 tracks. A definition is limited to 4,096 joints, 16,384 bones, 10 million vertices, and 30 million indices. Coordinates must be finite and bounded to ±1 billion cm. Reference height must be finite and positive. In-memory encode/decode is limited to just under 2 GiB and 20 million decoded animation samples; native streaming readers and recording finalization use 64-bit file offsets and do not load the entire animation.

### Definitions and geometry

A definition entry contains `digest`, `rig_digest`, `data`, and `geometry_chunk`. The semantic data includes:

- `species_key`, `sex_key`, `profile_uuid`, `reference_height_cm`, `builtin_human`, and preserved `metadata`.
- Ordered `joints`, each with `id`, integer `parent` index (`-1` for the single root), parent-local `translation: [x,y,z]`, `rotation: [x,y,z,w]`, and `metadata`.
- Ordered `bones`, each with `id`, `label`, integer `joint` index, RGBA byte `color`, and `metadata`.

Native geometry remains in centimeters with X forward, Y right, and Z up. Bone vertices are local to their owning joint. Native triangle winding remains the source's conventional outward winding; render-buffer conversion is separate.

The geometry chunk contains a uint32 bone count. For each bone, it contains uint32 vertex count, uint32 index count, then three float64 coordinates per vertex and uint32 triangle indices. It has no internal padding. The semantic definition used for hashing inserts `vertices` and `triangles` arrays into each bone record before canonical encoding; storage layout does not change identity.

The hierarchy must have exactly one root and no cycles. Parents need not precede their children. Separate substructures can attach to an explicit virtual root. Reference and animated transforms require unit-scale rigid translations/quaternions. External import adapters normalize quaternions and choose a deterministic sign once; native reading preserves already-canonical values.

Anatomy-v1 migration converts absolute rest positions to parent-local translations and identity reference rotations. All additional document/joint/bone fields are preserved as metadata. Original anatomy-v1 source files remain supported. The 206-bone requirement and male/female height limits apply to the bundled human profiles, not arbitrary rigs.

### Instances, animations, and sampling

Each instance stores `instance_uuid`, `customization_uuid`, `label`, and a rigid `placement`. Track metadata stores `instance_uuid`, `customization_uuid`, `rig_digest`, and ordered chunk references. Each chunk reference contains `chunk`, `sha256`, `start_us`, and `end_us`.

Each animation chunk contains uint32 sample count, uint32 joint count, then samples with this layout:

```text
int64 time_us
float64 root_translation[3], root_quaternion_xyzw[4]
for each joint:
    float64 parent_local_translation[3], parent_local_quaternion_xyzw[4]
```

Samples are grouped by `floor(time_us / 2,000,000)`, so each chunk belongs to one two-second bucket. Timestamps are strictly increasing and begin at zero for every track. Joint transforms are absolute parent-local poses, not deltas. Missing source channels are expanded to explicit reference constants by an external import adapter. Native track chunks contain all joints.

The semantic animation object consists of `duration_us`, ordered `instances`, and ordered `tracks`, including each chunk's uncompressed hash and timestamp interval. Recording start UTC is descriptive metadata, separate from the monotonic int64 animation clock. Recompression and streaming versus in-memory writing produce the same animation identity for identical samples and bindings.

Playback linearly interpolates translation and uses shortest-arc quaternion SLERP between adjacent samples, including across chunk boundaries. A shorter track holds its final pose. A track binds to an exact customization and rig digest; there is no name-based retargeting.

Live recording and scripted `bake-sequence` preserve every mandatory 120 Hz simulation sample verbatim. Each track adds its own interior timestamps when its source curve needs them; a sharp movement on one instance does not multiply samples on the other instances. Tracks remain synchronized by their common microsecond clock and shared mandatory boundaries, even when their additional timestamps differ. `FSkeletonRecordingSampler` compares the interpolated hierarchy against immutable source snapshots at integer-microsecond quarter, midpoint, and three-quarter times, refining failing intervals dyadically down to adjacent microseconds. Its acceptance margins are 0.5 mm and 0.025 degree in world-joint transforms, with a playback target of 1 mm and 0.1 degree checked separately at independent probes. This is sampled numerical validation of the source motion, not an all-times bound for arbitrary functions or evidence of physiological accuracy. Additional timestamps do not advance the simulation or move command boundaries. Explicit scripted cuts preserve the new boundary sample and refine the preceding interval down to the integer clock's resolution.

Recording metadata contains a `recording_sampling` object with `policy: "adaptive-rigid-v1"`, `simulation_hz: 120`, `position_tolerance_cm: 0.05`, `rotation_tolerance_degrees: 0.025`, and `supplemental_timestamps: "per-track"`. Recordings can therefore contain more than 121 samples per second including endpoints; readers must use stored timestamps rather than infer indices from frame rate. Live simulation advances by exactly 1/120 second with rounded microsecond labels; scripted sequences retain their existing source-clock increments between those integer labels. Resource-limit, evaluation, or cancellation failures leave an unfinished recoverable journal rather than silently dropping required refinement.

Transform composition is instance placement, animated root, the parent-local joint hierarchy, and local bone vertices. Recorded parent-local translations already contain customization scale; scale the definition's geometry separately once. Built-in floor correction belongs in the animated root exactly once. Imported playback must not add a second automatic floor lift.

`FSkeletonAnimationReader::Open` validates referenced content and every independent animation chunk before returning its compact header. `SampleAt` retains only nearby decoded chunks. Returned poses follow the header's track order, which may differ from instance order; bind by each track's `InstanceUuid`.

`RequiredDecodedBytes(time_us)` bounds the needed chunk working set using actual Unreal pose/transform allocations rather than serialized float64 byte counts. `SetDecodedBudgetBytes` must receive the budget available from the shared baker/geometry pool. Insufficient replay cache space rejects the sample before allocating new chunks or replacing the caller's poses. Old chunks are released before a new seek working set loads. Chunk references are indexed and timestamp selection uses binary search.

## Library, recording, and tools

Persistent directories are `%LOCALAPPDATA%/ProjectOpenSkeleton/{Library,Cache,Exports,Settings}`. `-SkeletonDataDir=<directory>` selects an isolated root for tests or another library. Packaging does not replace these directories.

The authored library stores one definition object per SHA-256 digest and an atomically published customization index. Repeated customizations reuse definition geometry. Authored animation files are stored by animation UUID and never automatically evicted. A matching UUID with a different full digest is an error. Derived cache eviction does not delete authored data.

The disk policy covers only `Cache/Motion` and `Cache/Geometry`. It estimates missing geometry and motion products from their actual geometry dimensions, metadata size, motion duration, and a conservative 480 Hz upper bound. Current batch products stay pinned while older derived files are evicted by recorded recency. Impossible reservations and insufficient physical free space pause before futile eviction. Recording journals are excluded. Both interactive and headless library bakes load the persistent settings; defaults remain 256 GiB disk and 8 GiB shared decoded RAM. Active replay chunks participate in the same decoded budget as motion and prepared geometry.

`RegisterAnimationFile` validates and copies a native animation using streaming reads, and returns a header with empty sample arrays. `ResolveAnimationPath` returns an exact validated authored file. `ListCustomizations` and `ListAnimations` enumerate available identities. Unresolved references report the missing exact content rather than substituting another revision.

`FSkeletonAnimationWriter::Append` accepts one pose per instance at a shared mandatory timestamp. `AppendRefinedTrack` accepts an additional pose for one track inside the pending interval. Each track remains strictly increasing, while supplemental calls for different tracks need not be globally ordered. The writer persists completed two-second chunks into a recording journal and atomically finalizes the export by copying compressed chunks. It never reconstructs every frame in memory at finish. `RecoverJournal` verifies a journal and recovers its last complete checkpoint to a new portable animation. An unexpected interruption may lose the currently uncheckpointed portion of up to two seconds. Cancellation explicitly checkpoints available samples and retains the journal. Recovery leaves source journals intact.

Portable reference syntax:

```text
oskref1:{profile_uuid}:{customization_uuid}
```

Portable code syntax is `osk1:` followed by unpadded base64url of a complete native container. The encoded UTF-8 payload is limited to 1 MiB for clipboard use; larger content should be exported as a file.

Python CLI examples from the repository root in PowerShell, using Unreal's bundled Python. The codec also works with another Python 3 installation:

```powershell
. .\Scripts\UnrealEnvironment.ps1
$skeletonPython = Join-Path (Get-UnrealRoot) 'Engine/Binaries/ThirdParty/Python3/Win64/python.exe'
& $skeletonPython Scripts/skeleton_codec.py inspect model.oskel
& $skeletonPython Scripts/skeleton_codec.py validate animation.osanim
& $skeletonPython Scripts/skeleton_codec.py unpack scene.osscene scene.json
& $skeletonPython Scripts/skeleton_codec.py pack scene.json scene.osscene
& $skeletonPython Scripts/skeleton_codec.py encode model.oskel portable-code.txt
& $skeletonPython Scripts/skeleton_codec.py decode portable-code.txt restored.oskel
& $skeletonPython Scripts/skeleton_codec.py migrate external-anatomy-v1.json converted.oskel
& $skeletonPython Scripts/test_skeleton_codec.py -v
```

The module also exposes `read`, `write`, `encode`, `decode`, `encode_token`, `decode_token`, `canonical_encode`, `canonical_decode`, `profile_uuid`, `customization`, `content_uuid`, and the random-access `BundleReader`. CLI validation returns JSON and exits nonzero on failure. The unpacked JSON representation has sample `time_us` strings, `root` transforms, and ordered `local_joints` transforms.

GLB exchange is an adapter around these definitions. Native content is the exact interchange authority; float32 GLB geometry/times alone do not reproduce native float64 content identity. See the GLB exchange documentation for supported rigid geometry, embedded native payload checks, and external-edit behavior.

## Versioned library and publication

The versioned [Library snapshot](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LIBRARY) supplies real v1 files and file SHA-256 checksums. Its `Definitions/*.oskel` is a definition-only library object; the accompanying `.osanim` supplies the exact customization and full dependency closure. File checksums in `Library/manifest.json` are separate from semantic content digests and UUIDs.

See the [documentation index](https://github.com/bobbyjayblack/project-open-skeleton/wiki/Home) for all project guides and the generated GitHub wiki.


---
Source: [Docs/PORTABLE_FORMAT.md](https://github.com/bobbyjayblack/project-open-skeleton/blob/main/Docs/PORTABLE_FORMAT.md). Regenerate with `Scripts/build_wiki.py`; edit the repository source to keep both copies aligned.
