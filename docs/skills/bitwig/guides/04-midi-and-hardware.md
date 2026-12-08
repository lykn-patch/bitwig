# MIDI and hardware

Load for MIDI port handling, playable input and controller controls/feedback.
Sources: `MidiIn`, `MidiOut`, `NoteInput`, `HardwareSurface`, the hardware
control/action/value-matcher families and `HardwareOutputElement`.

## BW-MIDI-01 — Separate control messages from playable notes (MUST)

`MidiIn.setMidiCallback` receives short messages as status/data1/data2;
`setSysexCallback` receives a string. `createNoteInput` creates a playable input
in the track input choosers and must be called during `init`. Its hexadecimal
masks select note-related messages. The note input's consumption policy affects
whether script handlers also see matching events. Inspect
`NoteInput.setShouldConsumeEvents` when controls unexpectedly disappear or act
twice. Multiple matching note inputs can also change consumption behavior.

Derive message interpretation from the controller's MIDI specification. Check
channel numbering conventions, note-on with zero velocity, encoder format,
button press/release pairs and SysEx framing. A relative encoder can use several
encodings; guessing one causes reversed or discontinuous movement.

## BW-MIDI-02 — Prefer the hardware model when it matches the controller (SHOULD)

Create a `HardwareSurface`; describe its knobs, sliders, buttons and outputs;
attach MIDI matchers and bind controls to host targets. `MidiIn` offers CC and
relative-encoder matcher factories. The matcher expression strings are Bitwig's
own expression language, not Lykn or JavaScript code.

Distinguish absolute and relative binding families. Inspect each binding's
range/sensitivity and takeover semantics rather than copying a similarly named
method. Keep stable hardware IDs for control identity. Call
`surface.updateHardware()` in `flush` to dispatch changed output callbacks.
Raw MIDI callbacks remain useful for protocols the model does not describe.

## BW-MIDI-03 — Close the feedback loop (MUST for bidirectional controls)

Input success alone does not prove a controller works. Observe the DAW target
and update LEDs/displays when the mouse, another controller or automation
changes it. Send short output with `MidiOut.sendMidi`; use the documented
SysEx API and byte/string conventions for that controller. Deduplicate display
and LED writes where appropriate; do not continuously resend an unchanged frame.

For note translation, `NoteInput` has key/velocity tables and expression
configuration. Check table length, sentinel values and expression units in the
official method details. TS `number[]` is insufficient to establish those
constraints. Test held-note release behavior when changing modes or translation.

Related: [values](03-values-and-object-model.md),
[validation](10-validation-and-troubleshooting.md).
