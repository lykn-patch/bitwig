# Devices, browsing and settings

Load for remote controls, plug-in navigation, device insertion, preset browsing
or persistent controller settings. Sources: `Device`, `CursorDevice`,
`PinnableCursorDevice`, `DeviceBank`, `RemoteControlsPage`, `ParameterBank`,
`Parameter`, `PopupBrowser`, browser column/item families, `Preferences`,
`DocumentState`, `Settings` and `Signal`.

## BW-DEV-01 — Distinguish remotes from the full parameter bank (MUST)

Remote controls express a curated performance surface; a plug-in parameter bank
exposes another ordering with potentially many parameters. Select which surface
the hardware should control before choosing factories. Observe page/parameter
names and values, then bind controls with the appropriate range and automation
touch semantics. Do not derive durable parameter identity from display labels.

Cursor following, pinning, nested device chains, layers and drum pads are
separate navigation dimensions. A target can stop existing or change its
device type; refresh availability and feedback as well as the displayed name.
Use `SpecificBitwigDevice` only for features it actually exposes. The existence
of a Bitwig device in the UI does not imply a dedicated controller API method.

## BW-DEV-02 — Model browsing as a host interaction (SHOULD)

`PopupBrowser` and its filter/result columns describe the browser's current
session. Observe its state and the result/item interfaces before committing a
choice. Insertion points describe destinations; they are not arbitrary filesystem
loaders. A filter or result can be absent, and opening a browser changes UI state.
Check whether a task means browsing presets, inserting a device or replacing a
resource before choosing the API.

API 26 adds a broader `BrowserSearch` family including `BrowserPanel`.
`BrowserPanel` results update only when the panel is visible, and its host factory
can be called only once. Do not transpose those APIs into an API 25 script.
Some new browser surfaces remain beta-gated; read the exact source and current
release notes rather than inferring support from the class name.

## BW-DEV-03 — Choose persistence scope explicitly (MUST)

Preferences are controller configuration; document state is project-related
state. Select the scope the user expects, use stable setting identifiers and
validate selections before using them as addresses, indices or modes. Settings
value callbacks should update the relevant bindings/subscriptions consistently.
Do not mix saved musical project data with host-specific hardware configuration.

Related: [values](03-values-and-object-model.md),
[transport and tracks](05-transport-and-tracks.md).
