# Versions and maintenance

Load when updating the host/API, refreshing typings or maintaining these guides.

## BW-VER-01 — Record three different versions (MUST)

| Component | Inspected baseline on 2026-12-08 |
|---|---|
| Locally available stable Bitwig installer | 6.1.10, API reference through 25 |
| Newly announced beta | 6.2 Beta 1, API 26 |
| Community TS declarations | `typed-bitwig-api` 25.0.0, commit `392a4f7804fdb4478912ddcc5e2dd89e03e40434` |
| Lykn compiler source | `release/0.6.x`, `82f1b65b92529979afd6c624183912ca31453927` |

Sources: [Bitwig beta notes](https://downloads.bitwig.com/6.2%20Beta%201/Release-Notes-6.2-Beta-1.html),
[TS package source](https://github.com/joslarson/typed-bitwig-api/tree/392a4f7804fdb4478912ddcc5e2dd89e03e40434),
and version-matched official references described in
[sources](00-sources-and-retrieval.md). These are dated observations, not promises
about future latest versions or the user's currently running host.

## BW-VER-02 — Diff semantics as well as symbols (MUST)

API 26 documents 310 types (298 top-level), versus API 25's 290 (278 top-level).
The 20 added types include automation-lane/launcher views, browser search,
timeline tools, quantization, stems, tuner output and a controller icon enum.
No documented type names were removed in this census. It does not count every
new method or establish JavaScript accessibility.

Methods on existing types also change; absence of a new class is not absence of
API growth. Read `new-list.html`, `deprecated-list.html`, source diffs and the
host's release notes. In particular, check note-step offset semantics before
raising an extension's required API to 26. Some APIs remain explicitly beta
gated; the request version alone does not authorize all of them.

## BW-VER-03 — Refresh in layers (SHOULD)

1. Pin the target host and artifact versions; retain hashes/provenance in planning.
2. Rebuild the type census from complete search indexes and compare against the
   previous baseline. Include nested types without treating them as separate
   Java source files. Review method/signature changes separately.
3. Update only affected topic guidance and source links. Preserve the compact
   entrypoint; do not append an entire changelog to it.
4. Recheck wrapper signatures and host witnesses affected by changes. Report
   untested versions and language-bridge assumptions explicitly.

The [API index](12-api-index.md) is a retrieval aid, not text to load on every
task. Topic guides intentionally summarize contracts rather than duplicate all
method descriptions. New unsupported areas should route to official references
until grounded guidance exists.
