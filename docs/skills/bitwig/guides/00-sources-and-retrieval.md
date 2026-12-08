# Sources and retrieval

Load for exact API contracts, source discovery or conflicting examples.

## BW-SRC-01 — Use the reference matching the host (MUST)

Start in Bitwig's Dashboard → Help → Documentation → Developer Resources.
Bitwig identifies this as the home of its scripting guide and API reference:
[official extension repository](https://github.com/bitwig/bitwig-extensions),
[official controller manual](https://www.bitwig.com/userguide/latest/midi_controllers/).

The inspected macOS installer has the complete API reference at
`Bitwig Studio.app/Contents/Resources/Documentation/control-surface/api/index.html`.
We cached it locally at [API 25 index](../../../../target/research/api25-javadoc/index.html).
An unmounted installer therefore does not remove this local research copy.
The cache is ignored and is not shipped by Git.

Official machine-readable source comes from Bitwig's Maven repository:

- [Version metadata](https://maven.bitwig.com/com/bitwig/extension-api/maven-metadata.xml)
- [API 25 Java sources](https://maven.bitwig.com/com/bitwig/extension-api/25/extension-api-25-sources.jar)
- [API 26 Java sources](https://maven.bitwig.com/com/bitwig/extension-api/26/extension-api-26-sources.jar)
- [API 26 complete Javadoc](https://maven.bitwig.com/com/bitwig/extension-api/26/extension-api-26-javadoc.jar)
- [Local API 26 index](../../../../target/research/api26-javadoc/index.html)

The API 25 Javadoc artifact returned HTTP 404 during this investigation; use
the installed reference for that baseline. Maven metadata currently lists only
26 even though the API 25 source artifact remains available. Do not infer all
historical availability from that metadata's `versions` list.

## BW-SRC-02 — Retrieve a contract, not a whole manual (SHOULD)

1. Search [12-api-index.md](12-api-index.md) for the type. Its package and link
   locate the exact HTML page. The index includes all 310 documented API 26
   types, with new types distinguished from the API 25 baseline.
2. Read the type description, the selected member detail and its parent
   interface if the member is inherited. Search `@since`, `@deprecated`, units,
   initialization constraints and callbacks in the corresponding `.java` file.
3. Consult `new-list.html` and `deprecated-list.html` when changing versions.
   `type-search-index.js` and `member-search-index.js` are search data, not
   executable documentation to evaluate. Parse their JSON payload as data.
4. Open an official example only for the relevant usage pattern. The official
   examples are mostly Java; preserve the contract while checking JS bridging.

With `API_DOCS` and `API_SOURCES` set to the selected local roots:

```sh
rg -n 'scheduleTask|@since|@deprecated' "$API_SOURCES/com/bitwig/extension/controller/api/ControllerHost.java"
rg -n 'scheduleTask' "$API_DOCS/com/bitwig/extension/controller/api/ControllerHost.html"
```

Source archives are cached in `target/research/api25-source/` and
`target/research/api26-source/`. Restore a missing cache by fetching the pinned
archive and unpacking it; identify its version rather than silently choosing
latest. Research hashes and the reproducible census live on `planning` at
`artifacts/research/`. That orphan branch is not merged into source.

## BW-SRC-03 — Keep evidence levels separate (MUST)

Authority order: version-matched Bitwig reference/source → official templates
and examples → community declarations/examples → inference. Source comments
can themselves be stale; report a reproducible host contradiction rather than
silently rewriting the contract. API declaration coverage is not runtime
coverage. No Bitwig host execution was performed when this collection was made.

The separate Controller Scripting Guide was located through Bitwig's documented
Dashboard route, but its full contents were not recovered from this installer.
Do not claim to have synthesized that guide. This collection is grounded in the
complete API reference/source plus selected templates and official user docs.
