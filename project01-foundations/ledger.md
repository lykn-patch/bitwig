# Project ledger

All rows remain open until the required review/acceptance occurs. Present
preparatory outputs are attested candidates, not independently accepted results.

Project work is paused by Duncan's 2026-12-08 decision, pending upstream
third-party CLI subcommand infrastructure. Pausing does not discharge any row.
P-08 and the explicit command-delivery requirement in P-05 were added by that
decision; earlier criteria and evidence remain in force.

| ID | Criterion | Verify | Significance | Origin | Status | Evidence | Notes |
|---|---|---|---|---|---|---|---|
| P-01 | TS project, mechanism, dated freshness, coverage and reuse limits are supported by pinned primary inputs | Re-run `inventory.lykn` using the documented inputs; inspect named generator/source examples and metadata | correctness-grade | Duncan priority 1 | open | Attested: `../artifacts/research/typescript-api-assessment.md`, `api-census.json` in that research directory | Independent review pending; source-marker coverage is not method equivalence |
| P-02 | Complete official API reference is located and assistant guide routes to exact contracts without loading the whole corpus | Inspect all source-side skill routes and API type index; verify links against the cached references and documentation-map caveats | correctness-grade | Duncan priority 2 and assistant-use clarification | open | Attested: `../artifacts/research/documentation-map.md`; source `docs/skills/bitwig/` | Separate scripting-guide content not recovered; full manual synthesis not claimed |
| P-03 | Arc01 delivers a runnable Lykn 0.6 controller with lifecycle/control/observed-state witness | Actual Bitwig witness with pinned host/API/compiler and candidate revision; accepted child records | serious | Project DoD 3 | open | | First usable increment; compiler output alone is insufficient |
| P-04 | Arc02 delivers the demonstrated thin wrapper and bidirectional example with bridge/failure checks | Child acceptance plus real-host representative transport/MIDI/value/callback observations | correctness-grade | Project DoD 4 | open | | Scope and hardware/protocol choices remain to be settled |
| P-05 | The development workflow and guide compose with the controller into a repeatable user experience through our third-party Lykn subcommands | Reproduce source → compile → deploy → reload → control → feedback → shutdown from documented commands using the accepted CLI extension mechanism | serious | Project DoD 5 / arc03 composition; expanded by Duncan 2026-12-08 | open | | Original composition requirement retained; command syntax awaits upstream contract |
| P-06 | Findings, omissions and upstream/compiler dependencies have explicit dispositions | Final scope-vs-delivery walk; all child bubble-ups and project findings assigned, fixed or explicitly deferred | correctness-grade | Framework | open | | Preserve raw/ergonomic distinction and API25/API26 boundary |
| P-07 | Independent review and Duncan's acceptance cover the final integrated result | Attributed review and Operator acceptance on the same candidate | serious | Framework / Project DoD 5 | open | | This author's self-check is not independent verification |
| P-08 | Upstream third-party CLI infrastructure is available and its actual contract is recorded before Bitwig implementation resumes | At resumption, link the owning upstream work and inspect the accepted implementation/docs and a working external-command invocation on the agreed Lykn baseline | correctness-grade | Duncan's dependency/hold decision, 2026-12-08 | open | Asserted: Duncan reports discussion in Lykn-proper; implementation availability not verified | Duncan owns resumption; do not infer completion or invent an upstream project ID |
