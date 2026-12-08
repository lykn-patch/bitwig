# Host and lifecycle

Load for registration, startup, script loading and packaging. Sources:
`ControllerHost`, `ControllerExtension`, `ControllerExtensionDefinition`,
`ExtensionDefinition`, `Host`, and the installed JavaScript controller template.

## BW-HOST-01 — Choose the correct extension form (MUST)

JavaScript controller scripts use a `.control.js` entrypoint and host-visible
`init`, `flush`, `exit` functions. Java extensions subclass
`ControllerExtension`, supply a definition/service registration and are packaged
as `.bwextension` archives. The two routes share much of the object model;
they have different loading, lifecycle registration and language capabilities.
Lykn currently emits JavaScript; the initial route under investigation is the
JavaScript script route. A Java extension wrapper is a separate design choice.

## BW-HOST-02 — Preserve initialization phases (MUST)

The `ControllerHost` introduction divides operations into global registration,
object factories and host interactions. Bitwig's installed template puts
`loadAPI`, deprecation policy, controller definition and port definition before
`init`. Its `init` creates the transport and MIDI callbacks. Java's
`ControllerExtension.init()` likewise establishes the host object graph.

This structural example reflects that template; it is JavaScript to illustrate
the host boundary, not a tested Lykn deployment recipe:

```javascript
loadAPI(25);
host.setShouldFailOnDeprecatedUse(true);
host.defineController("Custom", "Example", "0.1", "<unique UUID>", "Duncan");
host.defineMidiPorts(1, 1);
let transport;
function init() { transport = host.createTransport(); }
function flush() { /* emit pending controller feedback */ }
function exit() { /* release resources and leave hardware in a known state */ }
```

Use a real unique UUID. Do not use template placeholders in a deployed script.
Keep deprecation errors enabled during development unless diagnosing a known
legacy dependency. Match the API request to the oldest API the implementation
actually requires. A new feature's `@since` is a compatibility constraint.

## BW-HOST-03 — Use host scheduling and output phases deliberately (SHOULD)

`ControllerHost.scheduleTask` provides delayed callbacks; inspect both overloads
and their units in the source. Its contract is not an audio-rate scheduler or a
sample-accurate sequencer. `requestFlush()` asks the host to call `flush`.
Coalesce feedback and send changed state there. With the hardware model,
`HardwareSurface.updateHardware()` dispatches changed outputs, normally in
`flush`.

Create and retain the intended object graph instead of creating banks and
cursors on every incoming MIDI event. Respect each factory's own constraints;
do not turn a general initialization pattern into an invented universal rule.

`host` is supplied by Bitwig. An exported ESM function is not automatically a
host-visible lifecycle callback; see [Lykn boundary](09-lykn-boundary.md).
