## Context

Three statements in the documentation are false. Two of them flatter the system and one of them understates it, which is the more interesting half of the problem: drift is not a single direction of error, and a reader who finds one wrong claim stops trusting the ones that are right.

This change corrects the record only. There is no behaviour to add, remove or alter — the code already does what the corrected documents will say it does.

## Goals / Non-Goals

**Goals:**

- Make the `authentication` capability describe the sign-in the system actually has.
- Correct two README claims that contradict the code.
- Leave an explicit record of why the Google requirement went, rather than deleting it quietly.

**Non-Goals:**

- Removing Google sign-in. It was already removed in commit `12a4e6c`; this change catches the specification up.
- Re-adding Google sign-in, which the README names as a deliberate cut with its own reasoning.
- Rewriting archived change documents. They record decisions as they were made.

## Decisions

### Correct the record through a change, not by editing the spec

`openspec/specs/` is generated from archived deltas and `.claude/hooks/spec-guard.sh` refuses hand edits to it. The spec could have been corrected in seconds with an editor, and the hook exists precisely to make that impossible: a spec edited by hand has no proposal explaining it, no reason recorded, and nothing linking it to the commit that changed the code.
_Alternative:_ disable the hook for one commit — faster, and it destroys the property that every line in a spec can be traced to a change that argued for it.

### Remove the requirement rather than rewrite it as "not supported"

A specification describes what the system does. A requirement saying Google sign-in is unsupported is not a requirement; it is a note about history, and it belongs in the README's cuts table, which already carries it.
_Alternative:_ keep the requirement with its scenarios inverted — leaves a reader unsure whether the feature is absent or broken, and invites a future contributor to "fix" it.

### Modify two requirements by copying their blocks whole

`User identity` and `Login with email and password` each carry one Google-specific clause or scenario, and otherwise keep their behaviour exactly. The workflow rule requires copying the entire requirement — heading, text and every scenario — into a `## MODIFIED` block before editing it, because a partial copy silently loses the rest at archive time. Both are copied in full here.
_Alternative:_ list only the changed sentence — shorter, and it would delete the surviving scenarios without any error being raised.

### Replace the removed identity scenario rather than leaving one behind

`User identity` loses its "Google sign-in links to the existing account" scenario, which was its only coverage of the normalisation rule beyond case folding. A requirement whose scenarios all pass trivially is an untested requirement, so the trimming rule gains a scenario of its own.
_Alternative:_ leave the requirement with a single case-folding scenario — permitted by the validator, and it drops real coverage of a rule the code implements.

## Risks / Trade-offs

- **Archiving rewrites `openspec/specs/authentication/spec.md`, and a partial `MODIFIED` block would silently truncate it.** → Both modified requirements are copied whole from the current spec, and `openspec show` is run after archiving to confirm every surviving scenario is still present and still parses.
- **A removal leaves no trace if the reason is thin.** → The `**Reason**` names the commit that removed the code, and the `**Migration**` records that no account ever held a `googleId`, so the cost of reversing the decision is stated rather than guessed at.
- **Correcting the throttling claim makes the README less modest, and an inaccurate boast is worse than an inaccurate confession.** → The claim is verifiable in one place: `@Throttle({ default: { limit: 60, ttl: 60_000 } })` on `public-shares.controller.ts`, backed by the `sharing` capability's "Public access is rate limited" requirement.

## Migration Plan

None. No schema change, no data movement, no API change. Archiving folds the delta into `openspec/specs/authentication/spec.md`; the README edits apply directly, as the README is not generated.

## Open Questions

- Should the README's cuts table keep naming Google sign-in once the specification no longer mentions it? Leaning yes — the cuts table exists to record decisions a reader would otherwise wonder about, and "why is there no Google button" is exactly that question.
