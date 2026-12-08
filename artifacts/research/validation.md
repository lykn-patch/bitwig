# Initial delivery self-check

Performed 2026-12-08 by the authoring context. Evidence strength: **attested**.
This is not independent review and does not close the project ledger.

## TypeScript/API census

`inventory.lykn` ran with the 0.6.0 binary from Lykn `release/0.6.x`, the
complete cached API25/API26 Javadoc indexes and pinned TS declaration input.
A later rerun produced byte-identical JSON (`cmp` exit 0) against
`api-census.json`. It reports 290/310 documented types and 278/298 top-level
types, with four/24 top-level source-path omissions from the TS output.
The index mode produced all 310 type-reference links. Several current compiler
unused-binding warnings are retained as a tooling caveat; execution passed.

## Skill and links

The entrypoint's frontmatter has the required `name` and `description`, routes
to all 13 guides, and states both intended assistant use and coverage limits.
Guide 12 is a search index; guides 00–11 are focused reading. The local-link
check in `check-links.lykn` successfully resolved all tested links, including
all generated API destinations in the ignored caches. Its latest counts are
recorded in `link-check.json`. It checks filesystem destinations, not URL
availability, fragment anchors or semantic adequacy.

Manual source checks confirmed the cited TS constant names, scheduleTask
overload mismatch, missing TrackBankContentFilter and FontOptions nested-type
imprecision. The source/Javadoc API26 additions and note-step offset semantics
were read directly. This is representative contract review, not exhaustive
method/overload equivalence.

## Lykn emission

The minimal probe described in `lykn-0.6-boundary.md` compiled successfully with
plain host calls/functions and no imports/exports. The external lifecycle
functions were reported unused by the compiler. No registration, live host or
hardware behavior is claimed from that probe.

## Failures and corrections

- Public network fetches initially failed in the restricted sandbox; authorized
  escalated reads succeeded. The worktree move likewise needed native write
  permission outside the initial source root and then succeeded.
- The API25 Javadoc archive URL returned 404; the complete installed reference
  was copied instead. API26 source/Javadoc downloads succeeded.
- The first helper run from the new source repo failed on missing `project.json`;
  running from the configured Lykn 0.6 worktree succeeded.
- An early link-helper draft used an unavailable `when` form and failed; it was
  corrected to supported `if`/`do`, then rerun successfully. No compiler fix or
  diagnostic suppression was attempted.
- During source inspection, a malformed attempted chained sort in the index
  generator was corrected after inspecting generated output; the final generator
  explicitly sorts its package-name array. No released output depends on it.
- The first source commit check found an extra blank line at the generated
  index's EOF. The generator now trims trailing whitespace before emitting its
  final newline; the index was regenerated and the whitespace check rerun.

## Remaining evidence

Separate scripting-guide contents, running-host version/JS environment,
deployment/reload behavior and Lykn/Java bridge witnesses remain for the first
implementation work. No test suite for a wrapper was run because no wrapper was
implemented. Lykn's source checkout remains unchanged. Both Bitwig branches are
local; no push or publication is part of this delivery.
