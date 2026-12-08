# Transport and tracks

Load for transport controls, a mixer surface, track navigation or application
commands. Sources: `Transport`, `Application`, `Action`, `Track`, `Channel`,
`TrackBank`, `CursorTrack`, `SendBank`, `MasterTrack`, `Groove` and `Arranger`.

## BW-TRK-01 — Decide what the controller follows (MUST)

Choose a bank of visible tracks, the selected cursor track, a master/effect
track or a specifically addressed track. Factories on `ControllerHost` select
different track populations and dimensions. Size sends and scene windows for
the actual controller. Follow/pin policies and track grouping change what a
slot represents; do not expose bank position as a stable project identity.

Read `Channel` parents for common mixer operations and `Track` for track-specific
ones. Observe names, colors, existence, mute/solo/arm and selected state needed
by feedback. Mark interest only for state the implementation uses.

## BW-TRK-02 — Keep transport commands and state distinct (SHOULD)

`Transport` supplies playback/recording commands and value objects for state.
Use state observers to display what Bitwig actually did. Tempo, musical
position, time signature and loop controls have different units and overloads;
check the method's contract. `Transport` is not an audio processing callback.

For general application commands, inspect `Application` and its categorized
`Action` discovery. Prefer a documented operation to hard-coded guesses about
action IDs, selection or keyboard shortcuts. A command may depend on the active
panel or selection even when invoked programmatically.

## BW-TRK-03 — Verify bank filtering against the selected API (MUST)

API 25 source includes `TrackBank.setContentFilter(TrackBankContentFilter)`;
the inspected TypeScript package lacks that enum altogether. Other track-bank
options govern device-chain channels and visibility. These policies are part
of behavior, not just rendering preferences. Check the source when implementing
group navigation rather than assuming TS declarations are exhaustive.

API 26 adds further launcher/automation-lane views. Keep those separate from the
stable API 25 track-bank design; see [versions](11-versions-and-maintenance.md).
