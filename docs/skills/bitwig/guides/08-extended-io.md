# Extended I/O

Load only for OSC, USB, bitmap output, networking or hardware discovery beyond
basic MIDI. These families are indexed in [12-api-index.md](12-api-index.md).

## BW-IO-01 — Use the host's integration surface (MUST)

`Host.getOscModule()` leads to `OscModule`, `OscAddressSpace`, UDP server and
connection interfaces. Their callbacks, dispatch registration, close/start
behavior and argument conversions are host contracts. An OSC address space is
not a WebSocket/HTTP server. Do not substitute Deno networking into a controller
script merely because the development tools run on Deno.

`ControllerHost` also exposes network/USB-related operations. Inspect the exact
factory and callback types for availability and ownership. Presence in Java's
API or TS declarations does not by itself establish usability from Bitwig's JS
bridge. API 25 TS intentionally omits three documented OSC exception classes.

## BW-IO-02 — Treat discovery as part of deployment (SHOULD)

MIDI discovery pairs, USB matchers and audio-device matchers identify different
hardware resources. Port names may vary by OS and driver. Inspect the actual
device descriptors/protocol before using a matcher. Test absent devices,
reconnection and two identical devices; a lucky first match is insufficient.

Java's `ControllerExtensionDefinition` and hardware-definition classes describe
extension discovery and metadata. The installed JS template uses
`addDeviceNameBasedDiscoveryPair`; do not copy Java-only registration mechanics
into a `.control.js` file.

## BW-IO-03 — Preserve graphics and transfer representations (MUST)

The graphics package includes `Bitmap`, `GraphicsOutput`, `FontFace`,
`FontOptions`, colors and related enums. `Host` provides image/font/bitmap
factories. This is controller display support, not a general Bitwig GUI toolkit.

Check pixel layout, premultiplication, native endianness, dimensions, buffer
ownership and transfer completion. For example, `BitmapFormat.ARGB32` uses
premultiplied alpha. TS's `ByteBuffer = any` erases important constraints.
Nested enum names are flattened by the inspected TS generator, and some nested
Java type references lose precision. Verify the actual Java contract and the
JS bridge before designing a display wrapper.

Related: [MIDI and hardware](04-midi-and-hardware.md),
[validation](10-validation-and-troubleshooting.md).
