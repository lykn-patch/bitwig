# Source manifest

Retrieved/inspected on 2026-12-08. Downloaded vendor sources/references are local
ignored caches in the Bitwig source checkout, not redistributed in this branch.
The initial task did not authorize publication or an upstream issue.

| Source | Revision/location | Purpose |
|---|---|---|
| Bitwig stable installer | `/Volumes/Bitwig Studio 6.1.10/Bitwig Studio.app` | Complete API25 docs and JS controller template |
| Official API25 Java source | [Maven sources JAR](https://maven.bitwig.com/com/bitwig/extension-api/25/extension-api-25-sources.jar) | Canonical baseline signatures/comments |
| Official API26 Java source | [Maven sources JAR](https://maven.bitwig.com/com/bitwig/extension-api/26/extension-api-26-sources.jar) | New API contracts and semantic diffs |
| Official API26 Javadoc | [Maven Javadoc JAR](https://maven.bitwig.com/com/bitwig/extension-api/26/extension-api-26-javadoc.jar) | Complete current-beta reference and type index |
| Official Maven metadata | [Live metadata](https://maven.bitwig.com/com/bitwig/extension-api/maven-metadata.xml); saved `bitwig-maven-metadata.xml` | Latest API observation; not historical completeness |
| TS generator and declarations | [Pinned tree](https://github.com/joslarson/typed-bitwig-api/tree/392a4f7804fdb4478912ddcc5e2dd89e03e40434) | Generation mechanism, conversion policy, output assessment |
| npm latest metadata | [Registry metadata](https://registry.npmjs.org/typed-bitwig-api/latest); saved `typed-bitwig-api-npm-latest.json` | Published latest/gitHead comparison |
| Official extension examples | [Pinned tree](https://github.com/bitwig/bitwig-extensions/tree/35a3bc35f6e69da01137d1923f4c9f3636b21336) | README developer-resource route and build API25/Java21 baseline |
| 6.2 Beta 1 notes | [Official release notes](https://downloads.bitwig.com/6.2%20Beta%201/Release-Notes-6.2-Beta-1.html) | New beta/API26 timing and compatibility context |
| User-facing controller docs | [Official manual](https://www.bitwig.com/userguide/latest/midi_controllers/) | Distinguish mappings/configuration from controller API |
| Lykn | [Pinned 0.6 source](https://github.com/lykn-lang/lykn/tree/82f1b65b92529979afd6c624183912ca31453927) | Language/compiler baseline specified by Duncan |
| Guide design inspiration | `/Users/oubiwann/lab/billosys/ai-engineering/knowledge/rust/guides/README.md` and `02-api-design.md` | Task routing, stable rule IDs, strength and rationale/source patterns |

## SHA-256

```text
9ccc0485ed9de371baa78304ca4c578e82893c461fa0656a489d150097688d0f  extension-api-25-sources.jar
ad5854d4b7eb1cd65cc9ab09af7d3c72bcb3d07edcdb3c0075f431aa3bfe2e2f  extension-api-26-sources.jar
e72c0beccaccc5a340afe5511cdb2d1303070c053b0c1529b35e7d1cab366e4a  extension-api-26-javadoc.jar
7d44957646ec6213dccb6d54e18273ab7dd86862c83bcc78e861d53773845c41  typed-bitwig-api/bitwig-api.d.ts
```

## Cache and reproduction

From the source repository root:

| Cache | Contents |
|---|---|
| `target/research/api25-source/` | Unpacked API25 Java source |
| `target/research/api26-source/` | Unpacked API26 Java source |
| `target/research/api25-javadoc/` | Full copy of installer Javadoc |
| `target/research/api26-javadoc/` | Unpacked API26 Javadoc archive |
| `target/research/typed-bitwig-api-25.d.ts` | Pinned TS declaration comparison input |

Restore vendor archives with the exact URLs above and `unzip`; restore the
API25 docs from the installed/mounted 6.1.10 reference. The attempted API25
Javadoc archive URL returned HTTP 404. Do not silently swap API26 for a missing
API25 reference. The separate scripting-guide contents remain uninspected;
retrieve them through the running app's Developer Resources when that work begins.

The complete type census is [api-census.json](api-census.json), produced by
[inventory.lykn](inventory.lykn). Its invocation is in the
[TS assessment](typescript-api-assessment.md#reproduce). It can also generate
the source-side type index. No npm install, generator rebuild, Python processing
or Bitwig host execution was performed.
