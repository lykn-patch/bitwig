---
project: project01-foundations
status: paused
version: '1.1'
depends-on:
  - 'external: Lykn third-party CLI subcommand infrastructure (project identifier not yet linked)'
blocks: []
related:
  - https://github.com/lykn-lang/lykn/tree/release/0.6.x
  - https://github.com/joslarson/typed-bitwig-api
  - https://github.com/bitwig/bitwig-extensions
planned-release: unassigned
---

# Project 01 — Foundations

Enable Duncan to develop a small, useful Bitwig controller in surface Lykn,
with a repeatable development loop and an assistant reference that supports
both controller work and practical work in Bitwig.

## Authorization and current status

**Paused by Duncan on 2026-12-08.** This replaces the initial active status.
Hold further Bitwig project work until Lykn-proper's third-party CLI subcommand
infrastructure is in place and Duncan resumes this project. Existing research,
guides, open acceptance rows and unverified host questions remain preserved.
This amendment records the decision; it does not start another investigation.

Duncan requested the framework planning substrate, this project, research into
the TypeScript API generator, and an LLM-oriented Bitwig skill/guide collection
on 2026-12-08. He specified Lykn's 0.6.x branch and clarified that the skill is
for the assistant's own use while collaborating with him in Bitwig.
This authorization covers the initial planning/research/documentation delivery;
the roadmap below proposes subsequent implementation, not an accepted backend
design or authority to modify Lykn's compiler.

The source repository began clean at `79052fa` on `main`. Initial documentation
is authored on `codex/bitwig-foundations` in the root checkout. Planning is an
orphan branch `planning` at `.worktrees/planning` and does not inherit source.
Research uses `artifacts/research/` at the planning root, per Duncan's suggested
home: an explicit override for this initial project research. Future slice
artifacts default to the slice's own `artifacts/` unless recorded otherwise.

Initial outputs are present for review: generator assessment, documentation map,
complete type census, Lykn boundary assessment, and source-side
`docs/skills/bitwig/SKILL.md` with focused guides. Checks are doer-attested.
No implementation arc or slice is opened or accepted, and no live host witness
has occurred. Do not backfill synthetic CC handoffs for this preparatory work.

## Upstream tooling dependency and resumption

Duncan is discussing language/CLI/tooling support for third parties adding
arbitrary Lykn CLI commands and subcommands in Lykn-proper, drawing on Cargo,
Git and rebar3 as precedents. Those precedents do not select an extension
mechanism. This project will build its Bitwig development workflow through its
own third-party Lykn subcommands using the resulting upstream infrastructure.
This supersedes any reading of the initial roadmap as permission to build a
standalone Bitwig command runner or select our own CLI extension mechanism now.

The upstream project/arc identifier and accepted extension contract have not
been linked here. No claim is made that the capability is already implemented.
Do not start a parallel infrastructure implementation or monitor the other
project unasked. The next-action owner is Duncan: resume when the upstream
tooling is available. Then inspect its actual command discovery/dispatch,
argument handling, configuration and packaging contract before detailing the
Bitwig commands. Exact command names and nesting remain undecided.

At resumption, verify which Lykn version contains that infrastructure. The
existing research remains pinned to 0.6.x; any change to the implementation
baseline must be explicit. Revalidate relevant host/API/source drift before
reusing the earlier evidence.

## Definition of done

1. The generator's provenance, freshness, coverage, conversion limits and reuse
   value are documented against version-pinned official inputs.
2. The assistant can retrieve exact version-matched API contracts through a
   small entrypoint and task-focused guides, with a complete symbol index and
   explicit coverage limits.
3. A Lykn 0.6-authored controller loads in the selected stable Bitwig host and
   demonstrates lifecycle, one control action and observed state/feedback.
4. A minimal surface Lykn wrapper covers the demonstrated transport, MIDI and
   value/observer path, with representative bridge behavior and failure cases
   checked. It remains clear which functionality is raw host access.
5. Compile, deploy, reload, diagnose and validate instructions are repeatable
   through a source-first Lykn workflow. An end-to-end witness demonstrates the
   integrated result, with independent review and Duncan's acceptance.

**v1.1 addition to item 5:** Our Bitwig development commands are third-party
Lykn subcommands built on the accepted upstream extension infrastructure.
Exact command syntax and the division between commands are settled after that
contract is available, without replacing the original end-to-end obligations.

Boundaries: no exhaustive ergonomic wrapper, Java backend, plug-in/DSP API,
Grid code generator, generic TS-to-Lykn importer, publishing or hardware-wide
certification in this first project. Those require separate scope decisions.
The guide can route everyday Bitwig questions to authoritative user docs without
claiming to encode the entire DAW manual.

## Research conclusions informing the roadmap

- The likely project is `joslarson/typed-bitwig-api`, currently 25.0.0. It
  parses the Java sources JAR, not compiled bytecode. It is useful as a bootstrap
  inventory and comparison input, with real conversion defects and omissions.
- Stable local evidence is Bitwig 6.1.10/API 25. API 26 appeared with 6.2 Beta 1
  on 2026-12-08; beta work should not silently replace that stable baseline.
- Complete API docs/source are available; the separate scripting-guide contents
  remain unrecovered beyond the official Dashboard access route.
- Lykn `release/0.6.x` at `82f1b65b92529979afd6c624183912ca31453927` emits
  plausible plain script functions for a minimal probe. Bitwig execution,
  module/bundle policy and JS/Java bridging remain unproven.

See [TS assessment](../artifacts/research/typescript-api-assessment.md),
[documentation map](../artifacts/research/documentation-map.md) and
[Lykn boundary](../artifacts/research/lykn-0.6-boundary.md).

## Arc roadmap

| Arc | Usable capability and destination | Prerequisite | Status |
|---|---|---|---|
| arc01-first-controller | One Lykn-authored controller loads, performs a transport action and reports state; source example plus development instructions in this repository | Upstream third-party CLI infrastructure and Duncan's resumption; then choose running stable host/version and a host exposure/deployment recipe from actual evidence | Held; first usable increment remains planned |
| arc02-controller-foundation | Thin surface Lykn transport/MIDI/value wrapper and a bidirectional example; package-root sources, docs and relevant checks in this repository | Accepted arc01 host/lifecycle route and representative conversion witnesses | Proposed; detail after arc01 findings |
| arc03-development-loop | Repeatable source-first build/deploy/reload/diagnosis loop through our third-party Lykn subcommands and integrated acceptance example, with refreshed skill guidance | Accepted upstream CLI extension contract, minimal wrapper and delivery route; actual hardware/protocol selection for feedback witness | Held/proposed; consolidate with earlier arcs if their delivery already supplies this capability |

All roadmap arcs are subject to the project-wide hold, including arc02.
Plan detail late. After resumption and before issuing the first implementation assignment, inspect
the chosen running host and current source, settle packaging/exposure choices,
then write the active arc plan/ledger and first slice's full open set. Do not
issue a generic readiness prompt that leaves those design choices to CC.

## Workflow and gates

Default subsequent implementation: Two-Contributor Workflow (CDC + CC).
This chat is the planning/research author; no separate CC or reviewer is assigned.
An implementation author cannot independently accept their own result.
Use `cdc-verification.md` for actual future slice review; higher-scale composition
and Duncan's project acceptance remain explicit. No Autonomous or Expedited Mode
was requested. No push, publication, source/planning merge or compiler change is
authorized by this plan alone.

The initial investigation's bounds are the two questions Duncan named and the
Lykn 0.6 source inspection necessary to make their results useful. Stop at an
evidence-backed assessment and a guide candidate. Do not extend into a full
generator rebuild, full method-equivalence proof, alternate-engine comparison or
backend implementation. Re-entry to any of those requires a concrete decision
and agreed scope. No separate time/cost budget was supplied or inferred.

## Version history

- **v1.1 — 2026-12-08:** Direct Operator decision, not a child bubble-up:
  Duncan paused the project pending Lykn-proper's third-party CLI infrastructure
  and selected that infrastructure for our own Bitwig subcommands. Added the
  external dependency, resumption conditions and command-delivery obligation;
  preserved the research baseline and existing acceptance requirements.
- **v1.0 — 2026-12-08:** Initial plan from Duncan's request and the preparatory
  research. Preserve the stable API 25 baseline alongside newly released API 26;
  record the assistant-use clarification and 0.6.x source requirement.
