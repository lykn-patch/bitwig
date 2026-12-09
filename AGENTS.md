# Bitwig and Lykn

Planning lives on the orphan `planning` branch at `.worktrees/planning`, with
`project01-foundations/project-plan.md` as the initial plan of record. Never merge
planning into source. Duncan requested this framework layout on 2026-12-08.
Research for the initial project lives at `.worktrees/planning/artifacts/research/`
(an explicit project-wide artifact-home override); future slice evidence defaults
to its owning slice's `artifacts/` unless its plan records otherwise.

The assistant-facing Bitwig reference is `docs/skills/bitwig/SKILL.md`; load its
selected topic guides when helping use, build, modify or troubleshoot Bitwig.
It is a repository-local skill, not an automatically installed global skill.

Use Lykn `release/0.6.x` at `../lang/.worktrees/0.6.x`, not `../lang/main`, for
language and compiler evidence. Read that branch's `skills/lykn/SKILL.md` before
writing Lykn. The installed PATH binary may be older; verify the binary version.
Research helpers are authored in Lykn; keep generated output and downloaded
references in ignored `target/`. Do not introduce Node as our development runtime.

Keep source/user guides separate from planning records. Pin API versions and
source revisions; distinguish compile checks from actual Bitwig host witnesses.
Self-checks are attested, not independent acceptance. Do not claim a wrapper,
deployment route or compiler feature exists merely because it is planned.

Use explicit file lists for commits. Do not push or publish without authorization.

## Commit attribution

Operator instruction (2026-10-18), matching Wolong's commit footer convention:
every future assistant-authored commit, on implementation or planning branches,
must include both of these trailers, separated from the message body by a blank
line:

```text
Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Billo AI <ai-engineering@billo.systems>
```
