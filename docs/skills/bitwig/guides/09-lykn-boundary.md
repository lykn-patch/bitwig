# Lykn boundary

Load for Lykn source, wrappers, declaration reuse and build/deployment choices.
Baseline: `release/0.6.x`, commit
`82f1b65b92529979afd6c624183912ca31453927` in the sibling Lykn repository.
Read that branch's `skills/lykn/SKILL.md`, `docs/philosophy.md`,
`docs/host-contract.md` and the topic guide before writing Lykn.

## BW-LYKN-01 — Prove the host route before promising a wrapper (MUST)

Lykn's current documented user target is Deno with ESM. Bitwig controller scripts
use a different JavaScript host and host-discovered lifecycle callbacks.
Runtime-free JavaScript emission alone proves neither host syntax compatibility
nor callback visibility. The 0.6 CLI's `build --browser` builds the compiler's
browser distribution; it is not a general Bitwig target or controller bundler.

The first implementation should compile one minimal Lykn controller candidate,
inspect its emitted code, and witness its lifecycle in the actual stable host.
Check global registration, callback exposure, syntax floor, module loading,
standard library availability, exceptions and callback bridging. Choose the
packaging strategy from those observations. Do not prescribe a particular
bundler or JavaScript engine before inspecting the host.

`docs/host-contract.md` describes compiler-owned protected builtins and fallback
inline data-module imports when certain global roots are shadowed. That fallback
requires an ESM/data-module loader. Inspect the actual generated candidate; it
must not acquire an unsupported import when deployed to Bitwig. Avoiding the
trigger in one example does not prove general compatibility.

## BW-LYKN-02 — Preserve native host objects at the boundary (SHOULD)

Use Lykn's documented colon member-call syntax to retain the receiver. Select
opaque-host type annotations from observed bridge behavior; do not assume every
Java object passes a plain-object predicate. Check primitive/boxed values,
arrays, enums, overloaded methods and function callbacks at representative
boundaries. Treat Java-host objects as opaque capabilities, not records to copy
or serialize.

Lykn maps lisp-case identifiers to JavaScript names; inspect emitted member
names when matching an external API. Read current identifier/interop guidance
rather than assuming names are preserved byte-for-byte.

## BW-LYKN-03 — Use TS as evidence, not as an imported type system (MUST)

`typed-bitwig-api` 25.0.0 supplies ambient `host`, helper globals and an `API`
namespace. Its generator downloads Java source and emits `.d.ts` files; it does
not supply runtime implementations. There is no established `.d.ts` import path
into Lykn's current type/contract machinery.

Reusable inputs: class/member inventory, callback shapes, documentation text,
overload candidates and conversion rules. Revalidate all of these against the
official API. Known counterexamples include `Application` constant renaming,
missing `TrackBankContentFilter`, callback overload imprecision and Java utility
stand-ins. Design a thin raw boundary first, then useful surface Lykn operations
for transport, MIDI and observed values. A full generated ergonomic API is a
later design, not a prerequisite for the first useful controller.

## BW-LYKN-04 — Keep the developer workflow in Lykn (MUST)

Use `lykn` for normal project operations. Verify the chosen binary is 0.6.x:
the PATH binary was 0.5.2 during this investigation; the sibling release
worktree's `target/release/lykn` reported 0.6.0. Do not silently use `main` or
another release. Keep emitted files and caches under ignored `target/`.
Research helpers are Lykn, with scoped Deno permissions passed through its CLI.
The third-party generator's Node-based toolchain is upstream evidence, not our
project's selected toolchain.
