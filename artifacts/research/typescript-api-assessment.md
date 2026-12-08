# TypeScript API bootstrap assessment

Checked 2026-12-08. Decision consumer: `project01-foundations` and the first Lykn
controller/wrapper design. This is a bounded source/declaration assessment,
not a full generator rebuild or a proof of every overload's runtime behavior.

## Identity and provenance

The likely remembered project is [joslarson/typed-bitwig-api](https://github.com/joslarson/typed-bitwig-api).
Inspected commit: `392a4f7804fdb4478912ddcc5e2dd89e03e40434`, committed
2025-09-21, package **25.0.0**. The npm latest metadata reports the same version
and `gitHead`; see [npm metadata](typed-bitwig-api-npm-latest.json).
Its BSD-3-Clause license is distinct from Bitwig's API documentation/source
terms. Preserve upstream attribution if reusing generator/declaration material;
this work does not select a redistribution policy for Bitwig source comments.

The README offers ambient `host`/helper globals plus an `API` alias. The related
author's [react-bitwig](https://github.com/joslarson/react-bitwig) is a higher
level framework, not the source-JAR generator itself.

## Actual generation mechanism

At the pinned commit:

1. [`src/main.ts`](https://github.com/joslarson/typed-bitwig-api/blob/392a4f7804fdb4478912ddcc5e2dd89e03e40434/src/main.ts)
   takes the package major as the API number and downloads
   `https://maven.bitwig.com/com/bitwig/extension-api/25/extension-api-25-sources.jar`.
   It extracts Java source, then removes `com/bitwig/flt`.
2. [`src/build.ts`](https://github.com/joslarson/typed-bitwig-api/blob/392a4f7804fdb4478912ddcc5e2dd89e03e40434/src/build.ts)
   walks `.java` files, skipping `*Exception.java`, and parses them with
   `java-parser`. It visits Java CST nodes, renders declarations/comments,
   applies handwritten modifications and bundles namespaces into `bitwig-api.d.ts`.
3. [`src/renderers/util.ts`](https://github.com/joslarson/typed-bitwig-api/blob/392a4f7804fdb4478912ddcc5e2dd89e03e40434/src/renderers/util.ts)
   and type renderers map Java primitives/wrappers and selected Java utilities.
   Callback-suffixed interfaces become callable shapes. The additional template
   supplies Java stand-ins and ambient script globals.
4. The declared build uses Node/ts-node; `npm run check` is a TypeScript
   declaration compilation check. That is not an API coverage or Bitwig runtime
   test. We inspected the existing output and did not install/rebuild its legacy
   dependency stack (including java-parser 0.8.2 and TypeScript 4.1.2).

This is source parsing, not bytecode reflection, binary JAR decompilation or
inference from arbitrary extension implementations.

## Freshness

The local 6.1.10 installer contains an API 25 reference. Upstream's TS major
therefore matches that stable baseline, but version equality does not prove that
its declarations match every subsequently published API 25 source member.

Bitwig published [6.2 Beta 1](https://downloads.bitwig.com/6.2%20Beta%201/Release-Notes-6.2-Beta-1.html)
on the research date; its current Maven metadata advertises API **26** with
`lastUpdated` `20261208200600`. Both 25 and 26 source artifacts were fetched;
26's Javadoc was fetched too. The metadata lists only 26, so it is not a complete
history of artifact availability. TS 25.0.0 is one API major behind the current
beta surface. It would be misleading either to call it fully current or to call
it unusable solely because the beta appeared today.

## Measured type coverage

The complete Javadoc type indexes are the population. `inventory.lykn` parses
them as JSON, excludes the synthetic all-classes entry, and compares package/
outer-class Java paths with TS `// source:` markers. It preserves nested names
in the census but does not mistake them for independent `.java` files.

| Measure | API 25 | API 26 |
|---|---:|---:|
| Documented types including nested | 290 | 310 |
| Documented top-level types | 278 | 298 |
| Documented top-level source paths represented by TS markers | 274 | 274 |
| Documented top-level source paths missing from TS markers | 4 | 24 |

The output has 275 source markers in total; that total has a different population
from documented types. Do not divide it by 290 and call that coverage.
The four API 25 omissions are:

- `TrackBankContentFilter` — the source enum is absent from the declarations,
  while API 25 `TrackBank.setContentFilter` uses it.
- `OscInvalidArgumentTypeException`, `OscIOException`,
  `OscPacketSizeExceededException` — consistent with the generator's explicit
  exception-file exclusion.

API 26 adds 20 documented types and removes no documented type names. All 20
are absent from the TS source-marker inventory. See [full census](api-census.json)
for their names and package populations. Class/source-file representation is
not overload completeness, correct enums, callback conversion or JS accessibility.

## Concrete fidelity limits

| Evidence | Consequence for reuse |
|---|---|
| `mods.ts` replaces `PANEL_LAYOUT_(.+)` with `PANEL_$1_ARRANGE`; output has `PANEL_ARRANGE_ARRANGE`, `PANEL_MIX_ARRANGE`, `PANEL_EDIT_ARRANGE` | These names disagree with API 25 `Application.java`; do not generate wrapper names from this output blindly |
| `mods.ts` searches for a `scheduleTask(callback: () => void, args: object, delay: number)` string; output instead has `callback: object, args: object[]` | The intended generic callback correction does not apply to this output; use official overloads and a real bridge witness |
| Four generated interface declarations carry `@ts-ignore` (`SoloValue`, `RangedValue`, `IntegerValue`, `StringArrayValue`) | Passing the upstream TS check does not establish sound inheritance |
| `renderEnumDeclarations.ts` emits nested enums at namespace scope | Java nested type identity is changed; source-marker coverage cannot detect that loss |
| `FontOptions.getAntialiasMode()` is declared as returning `GraphicsOutput` in TS; Java returns `GraphicsOutput.AntialiasMode` | A concrete nested-type reference loses precision, beyond enum naming alone |
| Java integral/floating types collapse to `number`; ByteBuffer becomes `any`, UUID a string, List an array, Future unknown | Units, integer domains, Java object identity and native-buffer semantics need explicit treatment |
| The generator maps JSObject/Runnable to callbacks and has handwritten NoteInput table fixes | Interop policy already requires semantic overrides; translating syntax is not enough |

These observations are supported by the pinned declaration and the named source
files. They are not claims that every mapped Java utility behaves incorrectly
in Bitwig's JS host. The host bridge still needs direct evidence.

## Recommendation

Use this project as a bootstrap catalogue and a comparison corpus, not as the
canonical schema. Read Java source/Javadoc directly for new bindings; preserve
qualified names, overloads, `@since`, deprecation, callback signatures and units
in any future intermediate representation. Compare its output to TS as a useful
second view. An ergonomic Lykn layer should be designed around a few witnessed
controller operations first, with opaque raw access retained deliberately.

There is no established `.d.ts` → Lykn import facility. A generator port or
schema design remains future work. The initial project should prove the
emission/host boundary before committing to full automatic binding generation.

## Reproduce

Use the cached inputs named in [sources](sources.md), with the source repo as
`BITWIG_ROOT` and the Lykn 0.6 source worktree as `LYKN_ROOT`. Run from Lykn's
configured worktree (the initial source repo has no `project.json`):

```sh
cd "$LYKN_ROOT"
./target/release/lykn run --no-prompt --allow-read="$BITWIG_ROOT" \
  "$BITWIG_ROOT/.worktrees/planning/artifacts/research/inventory.lykn" \
  "$BITWIG_ROOT/target/research/api25-javadoc" \
  "$BITWIG_ROOT/target/research/api26-javadoc" \
  "$BITWIG_ROOT/target/research/typed-bitwig-api-25.d.ts"
```

Append `--index` to emit the source-side API index instead of JSON. Current 0.6
emits unused-binding warnings for several member-access-only references; the
script still completes successfully. No diagnostic suppression was added.
