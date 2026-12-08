---
name: bitwig
description: Help Duncan use, build, modify and troubleshoot Bitwig Studio projects and controller integrations. Use for Bitwig workflows, MIDI mappings, controller API work and Lykn controller development; route to the task's guide and version-matched official reference.
---

# Bitwig working reference

This is guidance for the assistant working with Duncan, not a user tutorial.
Start from the musical or practical result he wants. Load one relevant guide,
then the exact official reference needed for the operation. Do not read the
whole collection by default.

Evidence checked **2026-12-08**: the local 6.1.10 installer documents **API 25**.
**API 26** is available with **6.2 Beta 1**, announced that day. Establish the
running version before giving version-sensitive instructions. Java's Javadoc
generator version is not the controller API version. Lykn evidence is pinned
to `release/0.6.x`, not `main`; a working Bitwig backend is still unproven.

| Task | Read |
|---|---|
| Find authoritative docs, choose a version, resolve a signature | [Sources and retrieval](guides/00-sources-and-retrieval.md) |
| Help use Bitwig; choose mapping, native feature or extension | [Working in Bitwig](guides/01-working-in-bitwig.md) |
| Register a controller, lifecycle, script vs Java extension | [Host and lifecycle](guides/02-host-and-lifecycle.md) |
| Read host values, observers, banks, cursor proxies | [Values and object model](guides/03-values-and-object-model.md) |
| MIDI input, notes, SysEx, encoders, LEDs, hardware bindings | [MIDI and hardware](guides/04-midi-and-hardware.md) |
| Transport, mixer, tracks, sends and navigation | [Transport and tracks](guides/05-transport-and-tracks.md) |
| Device parameters, remote pages, browsing and settings | [Devices and browsing](guides/06-devices-and-browsing.md) |
| Launcher, clips, note steps, expressions and automation | [Clips and sequencing](guides/07-clips-and-sequencing.md) |
| OSC, USB, graphics and less common integration surfaces | [Extended I/O](guides/08-extended-io.md) |
| Lykn interop, types, packaging and host limitations | [Lykn boundary](guides/09-lykn-boundary.md) |
| Fix a controller or prove it works | [Validation and troubleshooting](guides/10-validation-and-troubleshooting.md) |
| Adopt newer API features or refresh this collection | [Versions and maintenance](guides/11-versions-and-maintenance.md) |
| Locate any documented API type by name/package | Search [API index](guides/12-api-index.md); read just the matching entry |

## Invariants that change decisions

- Controller scripts run in Bitwig's JavaScript host. Do not assume Deno, Node,
  browser APIs, an ESM loader or a bundler's global exposure behavior.
- Java interfaces and TypeScript declarations describe the host API. They do
  not prove Java-to-JavaScript conversion or a Lykn wrapper's behavior.
- Register scripts at global scope; create the object graph during `init`.
  Mark values of interest, or add observers, before reading cached values.
- Host objects are live proxies. An allocated bank slot may have no target;
  check its `exists()` value and distinguish cursor movement from object identity.
- Prefer stable host functionality for the current task. New/beta capability
  needs its own version and host evidence, not just an entry in a declaration.
- These guides are selective synthesis. Exact overloads, units, availability,
  deprecated replacements and edge cases remain in the official API reference.

For everyday DAW work, follow guide 01 and the user manual. Controller APIs do
not describe all DAW capabilities, device DSP or The Grid's patch semantics.
