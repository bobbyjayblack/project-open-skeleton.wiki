# Motion and pose implementation

The catalog contains all 39 entries in the [YogaDownload pose guide](https://www.yogadownload.com/yoga-pose-guide.aspx),
plus Shavasana (the default supine rest) and Star. The five gait activities remain
available, giving 46 selectable activities. Existing IDs 0–15 are preserved; new
guide entries occupy 16–45. The selector sorts yoga names alphabetically and
filters by text without changing those stable activity IDs. Each guide entry links
to its demonstration. See [the reference manifest](https://github.com/bobbyjayblack/project-open-skeleton/wiki/YOGA_REFERENCE) for pose-specific
cues and exactly which videos were visually sampled.

## Supported transition routes

Transitions must resemble human movement between poses. Direct interpolation of
the entire body from lying to standing, or between incompatible floor orientations,
can produce flips and somersaults; that behavior is explicitly prohibited by the
user's requirement.

`FSkeletonMotion::BuildRoute` supplies named intermediate positions. A rise from
Shavasana bends the knees and brings the arms above the chest before a side roll.
It then uses supported side sitting, raises the hips with hand support, and brings
the knees underneath one at a time before settling onto hands-and-knees. A leading
foot steps forward for half kneeling before the trunk rises into Mountain. Returns
to the floor use the supported route in reverse. Floor yoga poses branch through
suitable grounded positions instead of rotating the whole skeleton directly into
the destination; Chair first reaches the arms forward. Each newly initiated yoga
route includes Shavasana before its target pose.

`InterpolateSupported` interpolates the pelvis in world coordinates, then computes
the root translation around that pelvis position. It re-solves limbs with inverse
kinematics, carries their bend planes, and retains shared wrist/ankle targets.
Changing support targets use a short lifted movement; kneeling support also
constrains the pelvis relative to an anchored knee. Forearm support similarly keeps
an elbow anchored. When a supported knee or elbow stays fixed, its ankle or wrist
target follows the fixed-length shin or forearm radius, rather than cutting across
that radius along a straight chord. The torso is corrected against the supported
upper segment's reach before the limbs are solved. Quaternion interpolation remains
an internal operation between nearby staged positions, not the definition of a
whole floor-to-standing transition.

Headstand first settles onto the forearms, lifts and turns the hands clear of the
mat to form the cradle, walks the feet inward separately, and raises both bent
knees before extending the legs. Its return reverses that supported tuck.
Shoulderstand instead curls up from supine support, keeps the back of the head
down, and places the hands against the lower back. Wheel starts supine with bent
knees, plants the palms beside the ears, passes through a brief crown-supported
preparation, and then lifts the head clear. Crow and Side Crow transfer the feet
onto their arm-supported balance one at a time.

Bow lowers to prone support, replants each palm beside the ribs, and bends the
knees before reaching each hand through free space to its ankle. The feet and
hands then rise together while the chest and thighs lift around the low abdominal
region. On return, that lift lowers first; each grip releases and its hand returns
to the mat before the legs extend. This ordering avoids dragging a bent elbow
through the floor during the reach.

Once a route starts, new input replaces the queued next selection. The active route
finishes at its stable endpoint before the next route begins; the UI shows the
current phase and queued target. Pause freezes progress. Height changes rebuild the
deterministic route at the new scale while preserving its stage index and elapsed
stage time. Gaits ramp up after Mountain and ramp down to Mountain before entering
a floor route. Cat & Cow runs an eight-second breathing cycle. A new selection
waits for the neutral cycle boundary before beginning the return route; pause and
height changes preserve its current articulation.

Cat & Cow keeps its hands beneath the shoulders and its knees fixed while the
pelvis, lumbar region, chest and neck articulate through Cow and Cat. Pigeon uses
the demonstrated forward-folding Half Pigeon with both forearms supported; it
does not select the overhead rear-foot-grip variation. Child uses forward-reaching
arms and a lowered seat; the knee flexion cap leaves some space above the heels.
The catalog implements one representative version of each guide entry, rather
than every demonstrated modification, prop setup or side.

The five gait presets animate in place, like a treadmill preview:

| Selection | Steps/minute | Stance fraction per leg | Maximum swing-foot lift / height |
| --- | ---: | ---: | ---: |
| Walking | 100 | 0.64 | 0.025 |
| Fast walking | 126 | 0.60 | 0.032 |
| Jogging | 150 | 0.46 | 0.070 |
| Running | 176 | 0.39 | 0.105 |
| Sprinting | 204 | 0.32 | 0.145 |

These are authored visual presets, not measurements of particular people. Faster
presets increase stride, forward lean, elbow flexion and arm swing. The running
presets include phases where both feet are in the air. Arms oppose the leg on the
same side. A stance foot travels backward in place; the scene does not translate
the skeleton through the room.

## Rig contract

`FSkeletonMotion::Evaluate(Activity, Time, HeightCm, &StandingJointsCm)` accepts
absolute reference joint locations in centimeters after template/height scaling.
Provide the loaded male or female joint map for template-specific segment lengths.
The optional fallback is the authored 175 cm male reference scaled to the supplied
height. The reference stands at ground Z=0 with arms down; X is forward, Y is right,
and Z is up. Left joint names have negative reference Y.

Hierarchy:

```
root -> pelvis -> lumbar -> chest -> neck -> head
                              -> left/right_shoulder -> left/right_elbow -> left/right_wrist
         -> left/right_hip -> left/right_knee -> left/right_ankle -> left/right_toes
```

Joint rotations are local deltas. Reference local translations are the difference
between a joint's absolute reference position and its parent's position. The root
frame is a world delta about the original origin, not an extra pelvis-local
rotation. Its translation is `targetPelvis - rootRotation.RotateVector(restPelvis)`.
In Unreal transform multiplication, apply each local joint transform to its parent
with `Local * ParentWorld`.

## Contact and anatomical scope

Analytic two-segment inverse kinematics place limbs toward authored ankle and wrist
targets. Reference bone lengths stay fixed. Targets outside a chain's reach are
clamped; elbow and knee flexion are capped at 145 and 150 degrees respectively,
with no limb hyperextension. End-joint orientations support flat feet, supine feet,
floor-facing palms and the raised foot in Tree. Pelvis, lumbar, thoracic and neck
rotations position the torso; they do not simulate individual intervertebral joints.
Ankle, heel, lower-back and prayer-hand contacts use the rigid hand group's
placement and orientation. Individual fingers do not close around the contact,
and the system does not calculate grip forces. Supine and prone support use
body-ground proximity; the skeleton has no abdominal or other soft-tissue surface.

The renderer corrects negative minimum mesh Z after forward kinematics so the mesh
stays above the floor. That clearance correction is not a physical contact solver
and can affect apparent support. The staged routes and contact targets improve the
motion path, but do not establish continuous friction, accurate pressure transfer,
balance, or collision-free movement. Near reach limits, inverse kinematics may
adjust requested targets; the compact rigid hand and torso rig also limits realism.

These are authored procedural movements, not motion-captured or independently
validated biomechanics. Full-body collision, loaded-joint forces, segment-specific
soft-tissue contact, balance dynamics and injury-specific limits are not modeled.
The simulation is not an exercise instructor or a clinical range-of-motion reference.

`Blend` remains a low-level pose helper: it clamps alpha and treats omitted joint
rotations as identity. It must not replace the staged route or support-aware
interpolation for runtime floor transitions. Verification must sample intermediate
frames for support changes, pelvis trajectory, limb twist, and route continuity;
valid endpoints and normalized rotations alone cannot establish natural movement.

## Review a rendered route

From the repository root in PowerShell, capture the rise to Mountain and its return
to Shavasana:

```powershell
.\Scripts\ReviewTransitions.ps1 -Activity 6 -ReturnToRest
```

Use `-Female` and `-Height` to review another profile or stature. `-Activity` accepts
the activity index from `GetActivityNames()` (1–45). The script saves timed
`Transition_*.png` captures in `Saved/Screenshots/WindowsEditor`; phase labels and
capture times appear in `Saved/Logs/OpenSkeleton.log`. Review the whole sequence,
including support changes, rather than only the final pose.
Cat & Cow (activity 19) records one complete eight-second cycle before returning.

For endpoint comparison across the entire source guide:

```powershell
.\Scripts\ReviewYogaCatalog.ps1 -Yaw 70
.\Scripts\ReviewYogaCatalog.ps1 -Female -Height 62.8 -Yaw 150
```

This diagnostic mode accelerates route traversal, then captures each held pose as
`YogaCatalog_<activity>_<yaw>.png`. It is an endpoint review tool; use the normal-speed
transition captures above to assess movement. Catalog mode does not change normal
interactive playback speed.

## Versioned library and publication

The [Library snapshot](https://github.com/bobbyjayblack/project-open-skeleton/wiki/LIBRARY) includes a short existing two-instance recording. It is historical recorded content, not a replacement for the current motion evaluator or the later adaptive recording validation. Regenerating code or assets cannot reproduce its original live input timing and instance identities.

See the [documentation index](https://github.com/bobbyjayblack/project-open-skeleton/wiki/Home) for all project guides and the generated GitHub wiki.


---
Source: [Docs/MOTION.md](https://github.com/bobbyjayblack/project-open-skeleton/blob/main/Docs/MOTION.md). Regenerate with `Scripts/build_wiki.py`; edit the repository source to keep both copies aligned.
