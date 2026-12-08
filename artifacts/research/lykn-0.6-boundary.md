# Lykn 0.6 and the Bitwig host boundary

Source baseline: `release/0.6.x`, commit
`82f1b65b92529979afd6c624183912ca31453927`, worktree
`/Users/oubiwann/lab/lykn/lang/.worktrees/0.6.x`. The checkout was clean when
inspected. No Lykn source was modified. `main` was not used as language evidence.

## What was inspected

- `skills/lykn/SKILL.md`: surface syntax, colon member access, name mapping,
  type boundaries, source-first CLI workflow and Deno/ESM target conventions.
- `docs/host-contract.md`: protected host contract v2, compiler-owned intrinsic
  references and conditional data-module imports when protected roots are shadowed.
- `docs/guides/15-lykn-cli.md`, CLI help and `crates/lykn-cli/src/main.rs`:
  compile/build/run command surface. `build --browser` refers to building Lykn's
  browser bundle, not arbitrary user controller-script packaging.
- The official Bitwig JavaScript controller template and API25
  `ControllerHost`, `Value`, `Subscribable`, `ControllerExtension` contracts.

Use the branch-qualified [Lykn source](https://github.com/lykn-lang/lykn/tree/82f1b65b92529979afd6c624183912ca31453927)
for these paths; a planning worktree is not a copy of that source.

## Bounded emission observation

The PATH `lykn` reported **0.5.2**. The release worktree's
`target/release/lykn` reported **0.6.0**, and was used for all probes/helpers.
The following input was compiled, not loaded in Bitwig:

```lykn
(loadAPI 25)
(host:setShouldFailOnDeprecatedUse true)
(func init :args () :body (host:createTransport))
(func flush :args () :body null)
(func exit :args () :body null)
```

The output retained `loadAPI(25)` and
`host.setShouldFailOnDeprecatedUse(true)`, followed by plain named `init`,
`flush`, `exit` function declarations. `init` returned
`host.createTransport()`. This candidate had **no imports or exports**. Compiler
warnings called the three externally-discovered callbacks unused; these were
reported, not suppressed. The source/output are local ignored probes at
`target/research/emission-probe.lykn` and `.js` in the Bitwig source checkout.

This is encouraging evidence that a minimal direct compilation route may
suffice. It is not a controller: it lacks registration metadata/ports and a
control interaction, and no host loaded it. It does not establish compatibility
for arbitrary generated code, imports, contracts, macros or package builds.

## Decisions the first controller must settle

| Boundary | Evidence still needed | Why it changes the design |
|---|---|---|
| Host script syntax and globals | Load emitted registration/lifecycle in the actual stable host | Determines whether direct compilation is sufficient |
| Lifecycle visibility | Witness actual `init`/`flush`/`exit` invocation across load/reload | ESM exports or bundle-local functions may not be discovered |
| Java bridge | Primitive values, opaque objects, enums, arrays, overloads and callbacks | Determines viable Lykn boundary types and adapter shapes |
| Generated intrinsics/imports | Inspect meaningful typed/module examples, including relevant host-contract paths | Conditional data imports need a compatible loader or a scoped design response |
| Deployment/reload | Actual configured controller script location, reload behavior and error reporting | Determines the repeatable development loop |
| Musical control and feedback | One action plus observed host state, then chosen MIDI hardware/protocol | Demonstrates useful end-to-end behavior instead of just loading |

Do not default to a bundler merely because Lykn normally uses ESM; direct
single-file output is a live option. Conversely, do not call Bitwig a supported
Lykn target on the strength of this tiny compilation. Inspect before selecting
an adapter, and route any required compiler change through a separately agreed
Lykn assignment.

## Tooling observation

The first `lykn run` from this new Bitwig checkout failed because it tried to
read a nonexistent `project.json`. Running the helper from the existing
configured Lykn 0.6 worktree, with absolute script/input paths and scoped
`--allow-read`, succeeded. That is the documented research reproduction route;
we did not invent a Bitwig project configuration to hide the failure.

The type census helper also emits current 0.6 unused-binding warnings for several
member-access-only references. Generated code was inspected, and the helper ran
successfully. These diagnostics are not evidence of a host failure, nor were
they treated as a reason to broaden this task into compiler maintenance.
