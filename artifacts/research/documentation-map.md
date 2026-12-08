# Documentation map and LLM context design

Checked 2026-12-08. Consumer: the assistant's own Bitwig working skill, and
future controller/wrapper implementation. The source-side delivery is
`docs/skills/bitwig/SKILL.md` plus `guides/*.md` on
`codex/bitwig-foundations`. These are usable reference candidates, not evidence
that a controller backend exists.

## Complete API reference and complementary sources

The mounted 6.1.10 macOS installer contains the full API 25 Javadoc tree at
`Bitwig Studio.app/Contents/Resources/Documentation/control-surface/api/`.
It includes overview, package and type pages, member detail, inheritance,
complete search indexes, new/deprecated lists and navigation metadata.
We copied this tree into ignored `target/research/api25-javadoc/` in the source
repo so it survives installer unmounting. API 26's complete official Javadoc
archive and both Java source archives were also downloaded/cached.
See [sources and hashes](sources.md).

The Javadoc overview explicitly recommends starting at `Host` and reading the
separate Control Surface Scripting Guide. Bitwig's [official repository](https://github.com/bitwig/bitwig-extensions)
and [support page](https://www.bitwig.com/support/technical_support/can-i-access-the-open-controller-api-in-the-demo-14/)
locate developer resources in Dashboard → Help → Documentation. The separate
scripting-guide document was not present as a readable standalone file in the
inspected installer and its full contents were not recovered. This is an access
gap for that complementary narrative, not an absence of the complete API
reference. It remains a named follow-up when the running app is inspected.

The installed `DriverTemplates/javascript-controller/Extension.control.js.ftl`
provides concrete registration/lifecycle structure. The official extension
repository supplies substantial Java examples and confirms the Developer
Resources route; its build currently selects API 25 and Java 21. Examples show
usage, not completeness or JavaScript bridge equivalence.

For everyday DAW tasks, the [user manual](https://www.bitwig.com/userguide/latest/)
is a separate source. Its chapter on MIDI controllers explains mappings and
controller configuration; it is not the complete API specification. The
[6.2 Beta 1 release notes](https://downloads.bitwig.com/6.2%20Beta%201/Release-Notes-6.2-Beta-1.html)
also disclose lag in the main manual overhaul and point to version supplements.
The working skill routes practical questions accordingly.

## Population and content grouping

The complete API 26 type index has 310 documented entries, including 12 nested
types, across these eight packages:

| Package | Types incl. nested | Content/usefulness | Assistant route |
|---|---:|---|---|
| `com.bitwig.extension` | 2 | Base extension/definition metadata | Host/lifecycle |
| `com.bitwig.extension.api` | 4 | Host services/platform/memory | Sources, host, extended I/O |
| `com.bitwig.extension.api.graphics` | 21 | Bitmaps, drawing, fonts and nested enums | Extended I/O, only when needed |
| `com.bitwig.extension.api.opensoundcontrol` | 13 | OSC dispatch/messages/connections/exceptions | Extended I/O |
| `com.bitwig.extension.api.util.midi` | 2 | MIDI utilities | MIDI/hardware, exact reference |
| `com.bitwig.extension.callback` | 28 | Callback contracts and payload shapes | Relevant topic + exact callback page |
| `com.bitwig.extension.controller` | 12 | Extension definitions, hardware matching and discovery | Host/lifecycle, extended I/O |
| `com.bitwig.extension.controller.api` | 228 | DAW object model and hardware bindings | Split by operation, below |

The 228-entry core package is too broad to be a useful context unit. It mixes
host lifecycle, values and subscriptions, bank/cursor proxies, MIDI, hardware
matchers/bindings, transport/mixer, device navigation, browser/settings,
Launcher/clips/notes, editor tools and new API 26 surfaces. Topic guides cut
across package boundaries so a MIDI task loads its callback and lifecycle rules
without loading graphics or browser prose.

## Retrieval layers

| Layer | Contents | How to use |
|---|---|---|
| `SKILL.md` | Task router, version baseline and load-bearing invariants | Load when helping with Bitwig |
| Guides 00–11 | Topic rules with stable IDs, strength, sources, concrete counterexamples and cross-links | Load only applicable topic(s) |
| Guide 12 | All 310 documented type names grouped by package, with exact local HTML targets and API26 additions | Search first; retrieve matching entry |
| Official type/member/source pages | Full overloads, inheritance, units, constraints, deprecations and version availability | Read exact selected contract |
| Planning research | Provenance, generator defects, counts, design implications and unresolved evidence | Read for development decisions/updates |

This takes useful structure from `knowledge/rust/guides/README.md` and its
API-design guide: task selection, focused chapters, stable pattern identifiers,
strength labels, rationale and source pointers. It does not copy the entire Rust
guide format or its hundreds of patterns. The Bitwig skill is an assistant aid,
not a tutorial written to Duncan or a manual-length context preload.

## Usefulness and limits of the raw corpus for LLMs

- **High value:** exact methods and overloads, inheritance, `@since`, deprecation
  alternatives, callback payloads, factory constraints, ranges and units. Source
  comments often state operational restrictions absent from a signature.
- **Retrieval noise:** HTML navigation, duplicated inherited-member lists,
  script/assets and a very large alphabetical index. The cached reference trees
  occupy roughly 13 MB (25) and 15 MB (26), including non-text assets. These byte
  sizes are not token counts and should not be fed wholesale into context.
- **Missing inference:** a Java declaration alone cannot establish JS bridging,
  Lykn contracts or practical controller protocol behavior. Some factories have
  one-time/init constraints; some types are beta gated. Selection and callbacks
  are stateful. A type-name inventory cannot replace those semantics.
- **Documentation gaps:** device DSP/GUI workflows are outside the controller
  API; the separate scripting-guide contents remain unread; no actual host
  behavior or full overload equivalence has been tested here.

Completeness means every documented type has a retrieval route, not that the
guides paraphrase every method. The census compares full inputs rather than a
sample; topic prose is intentionally selective and source-directed. Future
guide additions should follow demonstrated needs rather than expanding the
always-loaded entrypoint.

Measured context sizes: the entrypoint is 497 words / 3,649 bytes; individual
topic guides are 290–499 words / roughly 2.2–4.0 KB. The generated index is
39,093 bytes, dominated by qualified link targets, so its modest word count is
not a good proxy for token cost. Search it rather than preloading it. Exact
token counts depend on the consuming model/tokenizer and were not measured.

## Maintenance and review

The census script can regenerate the index from the pinned reference roots.
Recheck source links, exact contracts and the relevant host witness after a
version change. Review the full population when claiming a refreshed index;
use method-level diffs for changed contracts. All initial outputs are self-
checked/attested and await independent review and Duncan's project decisions.
