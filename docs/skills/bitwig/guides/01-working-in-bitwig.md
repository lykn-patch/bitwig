# Working in Bitwig

Load when Duncan asks to do, build, create, modify or fix something in the DAW.
This guide chooses an approach; detailed musical workflows should use the
relevant current manual chapter and the actual project/device state.

## BW-WORK-01 — Start with the musical operation (SHOULD)

Identify the target: notes/audio, track routing, a device chain, modulation,
arrangement, launcher performance or hardware control. Establish the running
Bitwig version and relevant selection. Choose native editing and devices when
they deliver the desired result directly. Use a controller extension for
repeated interaction with the exposed controller object model.

For controller assignments, Bitwig offers three distinct scopes:

| Desired behavior | Mechanism |
|---|---|
| One project's fixed hardware-to-parameter assignment | Mappings Browser Panel |
| A command shortcut available across projects | Dashboard → Settings → Shortcuts |
| Contextual device/track navigation, modes and hardware feedback | Controller extension/script |

These distinctions are documented in [Bitwig's mapping support article](https://www.bitwig.com/support/technical_support/how-can-i-map-my-midi-controller-in-bitwig-studio-21/).
Check the configured controller's ports and takeover behavior before deciding
that code is necessary. A jumpy knob may be an assignment/takeover problem.
See [controller options](https://www.bitwig.com/userguide/latest/default_controller_documentation/)
and [mapping priority](https://www.bitwig.com/userguide/latest/the_mappings_browser_panel/).

## BW-WORK-02 — Distinguish DAW concepts before offering steps (MUST)

Arranger clips and Launcher slots are different editing/performance surfaces.
A selected device, its remote controls and a plug-in's complete parameter list
are different targets. Modulation and automation are different control
mechanisms. Establish which one the task uses before choosing API objects or
describing a gesture. Do not infer current selection from a previous session.

For sound design, consult the [official user guide](https://www.bitwig.com/userguide/latest/)
and in-app device/module help. Use its topic navigation for The Grid, modulation,
device containers, recording and routing. This API-focused collection does not
enumerate every device or promise programmatic access to every GUI operation.

## BW-WORK-03 — Account for manual/version lag (MUST)

The [6.2 Beta 1 notes](https://downloads.bitwig.com/6.2%20Beta%201/Release-Notes-6.2-Beta-1.html)
say the main manual overhaul is still underway and direct readers to 6.0/6.1
supplemental documentation for newer behavior. A `/latest/` manual URL does not
guarantee that every chapter covers the running release. Check the relevant
release's quick guide/release notes when an interface or feature differs.

For UI troubleshooting, panel focus and customized shortcuts affect commands;
see [User Interfacing](https://www.bitwig.com/userguide/latest/user_interfacing/).
If state cannot be inspected through available tools, ask for the narrow fact
that changes the next instruction. Do not pretend a suggested edit was applied.
