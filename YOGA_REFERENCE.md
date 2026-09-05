# YogaDownload pose references

The requested [YogaDownload pose guide](https://www.yogadownload.com/yoga-pose-guide.aspx) contains **39 catalog entries**, checked on **2026-09-04**. This file and [the reference metadata](https://media.githubusercontent.com/media/bobbyjayblack/project-open-skeleton/main/Content/Data/yoga_reference.json) map every entry to its exact source page and application activity. Shavasana, the five gaits, and the retained Star pose are separate application activities; they are not extra entries in this guide.

## Evidence and interpretation

All 39 pages' written instructions and video availability were checked. **35 poses have sampled video evidence; Eagle, Chair, Mountain, and Tree have reviewed still images and exposed no video player on their checked pages.** The JSON records concise original entry, support, shape, and exit cues in `entry_cues`, `support_cues`, `shape_cues`, and `exit_cues`. These are animation references, not a reproduction of the site, a clinical reference, or an exercise lesson. Benefits and health claims from the pages have not been adopted.

`exit_source: "written"` means the source gives an exit direction. `"inferred"` marks a proposed return route where the page does not supply one; it must not be represented as an observed demonstration. Connections to and from Shavasana are application-authored support routes unless separately verified in footage.

`video_viewed` is true only where an actual browser demonstration was visually inspected. Its scope is **representative frames, not a complete continuous viewing**. Timestamps and observations are recorded per pose. A null `video_available` means playback has not been checked; the presence of a player or written instructions alone does not establish usable footage. `still_image_viewed` and its observations independently record visible pose photographs. Pages checked without a player are marked `video_available: false`; their images and written sequences provide the available reference. No videos have been downloaded or bundled.

## Exact catalog

| Guide order | Source page | Activity enum and ID | Review evidence |
| ---: | --- | --- | --- |
| 1 | [Big Toe Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=36) | `BigToe` (16) | Sampled video frames |
| 2 | [Bow Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=34) | `Bow` (17) | Sampled video frames |
| 3 | [Bridge](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=22) | `Bridge` (15) | Sampled video frames |
| 4 | [Camel Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=20) | `Camel` (18) | Sampled video frames |
| 5 | [Cat & Cow Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=46) | `CatCow` (19) | Sampled video frames |
| 6 | [Chair Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=29) | `Chair` (8) | Text + still image |
| 7 | [Child's Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=35) | `Child` (12) | Sampled video frames |
| 8 | [Cobra Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=5) | `Cobra` (11) | Sampled video frames |
| 9 | [Crescent Lunge (High Lunge)](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=8) | `CrescentLunge` (20) | Sampled video frames |
| 10 | [Crow Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=6) | `Crow` (21) | Sampled video frames |
| 11 | [Dancers Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=16) | `Dancer` (22) | Sampled video frames |
| 12 | [Dolphin Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=42) | `Dolphin` (23) | Sampled video frames |
| 13 | [Downward Facing Dog](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=1) | `DownwardDog` (10) | Sampled video frames |
| 14 | [Eagle Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=26) | `Eagle` (24) | Text + still image |
| 15 | [Extended Side Angle](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=14) | `ExtendedSideAngle` (25) | Sampled video frames |
| 16 | [Four-Limbed Staff Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=2) | `FourLimbedStaff` (26) | Sampled video frames |
| 17 | [Half Moon Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=19) | `HalfMoon` (27) | Sampled video frames |
| 18 | [Halfway Lift](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=11) | `HalfwayLift` (28) | Sampled video frames |
| 19 | [Headstand](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=24) | `Headstand` (29) | Sampled video frames |
| 20 | [Low Lunge](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=37) | `LowLunge` (30) | Sampled video frames |
| 21 | [Mountain Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=12) | `Mountain` (6) | Text + still image |
| 22 | [Pigeon Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=27) | `Pigeon` (31) | Sampled video frames |
| 23 | [Plank Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=13) | `Plank` (32) | Sampled video frames |
| 24 | [Prayer Twist](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=30) | `PrayerTwist` (33) | Sampled video frames |
| 25 | [Reverse Warrior](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=28) | `ReverseWarrior` (34) | Sampled video frames |
| 26 | [Revolved Triangle Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=18) | `RevolvedTriangle` (35) | Sampled video frames |
| 27 | [Seated Spinal Twist](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=40) | `SeatedSpinalTwist` (36) | Sampled video frames |
| 28 | [Shoulderstand](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=25) | `Shoulderstand` (37) | Sampled video frames |
| 29 | [Side Crow](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=39) | `SideCrow` (38) | Sampled video frames |
| 30 | [Sphinx Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=41) | `Sphinx` (39) | Sampled video frames |
| 31 | [Standing Forward Bend](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=4) | `ForwardFold` (9) | Sampled video frames |
| 32 | [Standing Split](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=23) | `StandingSplit` (40) | Sampled video frames |
| 33 | [Tree Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=15) | `Tree` (14) | Text + still image |
| 34 | [Upward Facing Dog](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=3) | `UpwardDog` (41) | Sampled video frames |
| 35 | [Warrior 1](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=9) | `WarriorI` (42) | Sampled video frames |
| 36 | [Warrior II](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=43) | `WarriorII` (13) | Sampled video frames |
| 37 | [Warrior III](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=45) | `WarriorIII` (43) | Sampled video frames |
| 38 | [Wheel Pose](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=47) | `Wheel` (44) | Sampled video frames |
| 39 | [Wide Legged Forward Fold](https://www.yogadownload.com/Poses/PoseDisplay.aspx?PoseID=38) | `WideLeggedFold` (45) | Sampled video frames |

## Distinctions that affect animation

- **Big Toe Pose** is the guide's extended one-leg balance, with the raised leg first forward and then out to the side. The sampled video keeps the free hand on the hip; the source still and application use the free arm extended sideways. It is distinct from Standing Forward Bend.
- **Cat & Cow** is one catalog entry containing a repeating spinal movement, with its four limb supports retained.
- **Pigeon** has both a forward-folding Half Pigeon and a deep backbending King Pigeon variant on the same page. The application follows the sampled forearm-supported forward-folding Half Pigeon.
- **Cobra, Upward Facing Dog, and Sphinx** differ in elbow configuration and lower-body support. The sampled Cobra demonstration shows a modest chest lift with bent elbows.
- **Headstand and Shoulderstand** require different support regions and entry routes. A vertical silhouette alone is insufficient.
- **Crow and Side Crow** transfer weight to the hands before the feet leave the ground; their thigh-to-arm relationships differ.
- **Wheel** includes a crown-supported preparation in the written sequence and sampled demonstration. The observed instructor assistance is not simulated.

The source images also expose legitimate variants: Extended Side Angle's main photograph uses a forearm on the thigh, while its instructions include a floor hand; Standing Split's main photo reaches nearly vertical with both hands near the standing ankle. The JSON preserves such differences instead of treating them as identical demonstrations.

Several application poses follow a written or photographed variant that differs from sampled footage. Crescent uses the high lunge, while the sampled arms-overhead video position lowers the rear knee. Half Moon uses floor support instead of the demonstrated block. Warrior III uses arms reaching forward instead of the sampled block-supported variations. Halfway Lift follows the written long-spine posture; some sampled tutorial frames show a deeper fold. These distinctions, occluded contacts, and unobserved exits are recorded per pose rather than inferred from the presence of a video.

The reference mapping is not proof of implementation fidelity. Match silhouettes, contact changes, side choices, and entry/exit order against the specific observations, then validate actual rendered transitions. The current compact procedural rig does not model soft tissue, joint loading, balance, or instructor assistance.

## Versioned library and publication

The [Library snapshot](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LIBRARY) contains project-authored rigid structure and animation data, not the linked site's videos or photographs. The [project license](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LICENSE) covers original project material only; external demonstration rights remain with their owners.

See the [documentation index](https://github.com/bobbyjayblack/project-open-skeleton/wiki/Home) for all project guides and the generated GitHub wiki.


---
Source: [Docs/YOGA_REFERENCE.md](https://github.com/bobbyjayblack/project-open-skeleton/blob/main/Docs/YOGA_REFERENCE.md). Regenerate with `Scripts/build_wiki.py`; edit the repository source to keep both copies aligned.
