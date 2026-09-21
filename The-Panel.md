# The Panel

The panel is where you **set a drop up**. It is not an instrument — once guidance is armed
you fly [the HUD](The-HUD) and the panel can stay shut.

Open it with your ACE **Interact** key from inside the aircraft → **TLB CARP**, or with the
*Open TLB CARP* keybind.

<p align="center">
  <img src="https://raw.githubusercontent.com/TLB-MilSim/TLB-CARP/main/docs/images/screenshots/panel.png" alt="The CARP panel" width="820">
</p>

> **Everything on this panel is crew intent.** Every field and button below is shared with
> everyone aboard carrying a CARP Computer — change it in the left seat and it appears in
> the right. See [Crew and Multiplayer](Crew-and-Multiplayer).

## DROP ZONE

| Control | What it does |
| --- | --- |
| The list | Every map marker in the mission whose name starts with `DZ_`. The marker's text is the label. |
| **SET ON MAP** | Click any point on the map. Works in any mission, marker or no marker. |
| **CLEAR** | Wipes the drop zone. |

## MISSION

| Control | What it does |
| --- | --- |
| **MODE — TOUCHDOWN ON DZ** | The load lands on your point. What you want for cargo. |
| **MODE — CHUTE ON DZ** | Canopy *opening* happens over the point instead. |
| **MODE — HALO JUMP** | Switches to a [jump run](Jump-Run). |
| **AIRCRAFT** | Leave on AUTO DETECT unless you are deliberately forcing a profile. |
| **TARGET AGL** | Height above the DZ you intend to run in at. |
| **TARGET GS** | Ground speed you intend to run in at. |
| **APPLY** | Commits the two fields above. |

Target height and speed are a **plan, not a constraint**. Arrive higher or faster and the
release point moves to match. They are what the autopilot flies to, not limits on the
maths, and there is no gate on either.

## ENVIRONMENT

Manual wind, for missions whose weather CARP cannot read, committed with **APPLY WIND**.

Most of the time leave it alone — CARP reads the engine wind directly.

## CARGO

| Control | What it does |
| --- | --- |
| **CARGO** | How many loads this pass drops. See [Cargo → Sticks](Cargo#sticks). |
| **SMOKE** | Marks each released load with a smoke shell on the way down. One shell per load, however many players are watching. |
| **JPADS** | [Guided cargo](Guided-Cargo) — each canopy steers itself onto the drop zone. |

SMOKE and JPADS are **buttons here, not Addon Options**, on purpose: they change from drop
to drop, the whole crew shares them, and Addon Options are not reachable in flight.

## JUMP RUN

Shown in HALO JUMP mode. Both fields are on the panel rather than in options because they
change every serial.

| Control | What it does |
| --- | --- |
| **STICK** | How many are jumping. `0` counts everyone aboard except the pilot when the run is armed. |
| **OPEN m** | Height above the DZ they plan to open at. |
| **ARM JUMP RUN** | Arms the exit cue: computed exit point, countdown, jumplight. |

The aircraft's own run altitude is **not** a separate field — that is TARGET AGL, above.

Both fields resolve in the order **panel → Addon Option → count the cabin**, so `0` means
"fall back to the option".

> These are `RscEdit` fields and they commit when they **lose focus**, not on every
> keystroke, because committing publishes the value to the crew. Click away, or press the
> next control, and the value lands.

## The buttons along the bottom

| Button | What it does |
| --- | --- |
| **RUN-IN** | Locks your current **ground track** as the required final drop heading. |
| **GUIDANCE** | Starts solving and drawing the release point, and lights the HUD. |
| **AP** | Arms the autopilot to fly the locked run-in. Driver only. |
| **AUTO DROP** | Releases automatically at the computed release point. Red off, green armed. |

### RUN-IN deserves a second look

It takes the direction you are **actually travelling at the instant you press it**. Not
your nose heading, not a bearing to the DZ, not anything derived from wind or from the DZ.
Your ground track, right then.

Roll out, let the aircraft settle, *then* lock.

## CREW

The crew line shows who is sharing this drop and the record's **revision number**. Two
panels showing the same REV are in sync.

CARP also names a crew member running a different version of the mod, and warns once if the
server is not running it.

## Diagnostics

Turning on *Diagnostics Enabled* in [Settings → Advanced](Settings#advanced) adds the debug
and calibration controls plus a detailed telemetry block.

They are hidden by default deliberately. The panel is a setup surface; anything a pilot
needs in flight is on the HUD.
