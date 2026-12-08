# Validation and troubleshooting

Load for broken scripts, stale feedback or claims that a controller works.

## BW-TEST-01 — Match the check to the claim (MUST)

| Check | Establishes | Does not establish |
|---|---|---|
| Lykn syntax/compile check | Compiler accepts source and emits a candidate | Bitwig loads it |
| Inspect emitted JS | Registration/callback structure and visible dependencies | Host semantics |
| Unit test with a host double | Wrapper logic against the modeled contract | Java bridge conversions |
| Version-matched source/reference review | Declared overloads and constraints | Every implementation detail |
| Actual Bitwig witness | Observed behavior in that version/setup | Other OSes, hardware or releases |

For an end-to-end controller witness, record host version/API request, Lykn
revision/binary, candidate revision, hardware/ports, actions and observed state.
Exercise startup, callbacks, host-to-controller feedback and shutdown. Include
selection changes, absent targets and reload where relevant. Keep failures and
subsequent fixes distinguishable. A mock host passing is useful but incomplete.

## BW-TEST-02 — Diagnose by boundary (SHOULD)

| Symptom | First checks |
|---|---|
| Controller not listed | Filename/deployment location, registration, UUID, load errors |
| Startup fails | API request, global visibility, syntax/imports, deprecation errors |
| No input | Port assignments, message/channel, note-input masks/consumption |
| Control changes twice | Note/control routing, overlapping scripts/mappings, press/release handling |
| Value read fails or is stale | Interest registration, subscriptions, proxy existence, observer updates |
| Wrong track/device | Bank position, cursor following/pinning, target existence |
| Jumpy/reversed control | Absolute vs relative encoding, range/resolution, takeover |
| LEDs don't track mouse edits | Missing observers, output deduplication, `flush`/`updateHardware` |
| Java method ambiguity/type error | Exact overload and actual JS-to-Java conversion |
| Works on one version only | `@since`, deprecated replacements, release-note semantic changes |

Use host diagnostics such as `println`/`errorln` at the boundary being tested.
Capture the concrete message and failing operation before changing unrelated
parts of the wrapper. Do not disable deprecation failures or strip contracts as
the default response to an unexplained error.

## BW-TEST-03 — Make validation available without live hardware (SHOULD)

Keep protocol decoding and musical transformations testable separately from host
objects. A scripted sequence of incoming events can test button/encoder logic;
a fake value can test observer-driven feedback. Retain a small real-host witness
for bridging and lifecycle. Simulation is not an independent acceptance claim.

No live host or hardware tests were run for this initial guide collection.
