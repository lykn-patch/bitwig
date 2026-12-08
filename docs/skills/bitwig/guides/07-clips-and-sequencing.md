# Clips and sequencing

Load for Launcher operations, note-grid editing, expression or automation work.
Sources: `Clip`, `NoteStep`, `ClipLauncherSlot`, `ClipLauncherSlotBank`,
`SceneBank`, `Scene`, `CursorClip`, `PlayingNote`, `NoteOccurrence`,
`PianoKeyboard`, `DetailEditor` and their value/observer interfaces.

## BW-CLIP-01 — Distinguish the clip and its viewing window (MUST)

Determine whether the task controls Launcher slots, scenes, an Arranger clip or
a cursor clip's note grid. A slot can be empty; observe existence/content state.
Bank dimensions and scrolling determine what a pad or grid coordinate addresses.
Launching, recording, selecting, editing and stopping have different effects;
check exact methods, quantization and alternate-launch behavior.

For feedback, observe the host's queued/playing/recording state instead of
turning a pad LED on merely because it was pressed. Test mouse-triggered changes
and scene operations too.

## BW-CLIP-02 — Carry note units through the wrapper (MUST)

Step size, duration in beats, key/channel, velocity and expression ranges are
independent pieces of a note edit. Read `Clip.setStep`, `NoteStep` and the selected
observer's units. Do not use a single unqualified numeric type as documentation
for all of them. A view-grid step is not an absolute musical time coordinate.

Use `NoteStep`'s documented state to distinguish empty steps, note starts and
continuations. Check whether edits affect one start or an overlapping sustained
note. A generative sequencer's musical logic should be separate from host
selection, view scrolling and transport synchronization.

## BW-CLIP-03 — API requests can alter semantics (MUST)

API 26 changes step ownership for notes near grid boundaries. A note is assigned
to its nearest grid position for an extension requiring 26; the new offset is
in `[-0.5, 0.5)`. Older extensions see the step in which the note starts.
This is a compatibility change, not just new method availability.
Source: API 26 `NoteStep.offset()` and `setOffset()`.

Keep API 26 automation-lane/launcher-column APIs, note offset/modulation
operations and related new tools out of the stable API 25 path until explicitly
adopting them. See [versions](11-versions-and-maintenance.md).
