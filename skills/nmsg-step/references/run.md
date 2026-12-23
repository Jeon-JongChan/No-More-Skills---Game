# Shared execution rules

## External skills first, built-ins only as fallback

Phase checklists set scope, order and completion checks. They never replace the procedure of a fitting external skill.

1. Read the current stage's `.tools/skills/NN-alias/INDEX.md`, whatever `skills_mode` says.
2. List the domains the task covers. For each, pick the best fit by `When to Use`, then `Conflicts With`, then lower `Chars` on ties. Add a second skill to a domain only for a part the first does not cover. Skip unrelated skills.
3. For a domain without a fit, check `shared/INDEX.md`, the other stage indexes, manual skills, then host skills. Exclude `_inbox/`, `_quarantine/` and unapproved warnings or omissions.
4. When a domain starts, announce its pick in one line, load the actual `SKILL.md` and follow it in the same turn, within the task scope, required user approvals and the limits below.
5. Use built-ins only for domains where step 3 found no fit.

Never:
- Count reading an `INDEX.md` as using a skill.
- Skip a fitting skill because the checklist seems enough, to save tokens, or because the task is simple or doable unaided.
- Treat a load failure as absence. Try another fitting skill. If none loads, hold that domain, continue the others and ask the user before using built-ins.
- Load a skill and then not follow it.

## Execution

- Skip checks irrelevant to the project profile.
- Follow slice `## References`. Read linked `file.md#heading` sections or relevant excerpts only. Consult `.tools/design/CONTEXT.md` only to locate missing links. Reuse unchanged context.
- Run solo by default. Keep stages 1-3 and initial scaffolding sequential. For requested parallelism or large independent work, use up to three host-permitted workers with disjoint writes, scoped inputs and no further delegation. Each worker loads the skills picked for its domains.
- Only the coordinator merges and checkpoints once. Sync the slice index and `.tools/nmsg-state.md` (`Stages`, `current_step`, `Checkpoint`). Record failures and resume points without claiming completion.
- Report results, blockers and next command briefly, plus:
  - work done with built-ins and which indexes showed no fit
  - skills that failed to load and why
  - final line: `Skills used: <active nmsg skill>, <exact names of external skills loaded and applied>` (omit external names if none)
