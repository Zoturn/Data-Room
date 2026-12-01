## Why

Three documents describe a system that does not exist.

The `authentication` capability still requires Google OAuth sign-in, with three scenarios covering account creation, unverified addresses and state tampering. The feature was removed in commit `12a4e6c` — the provider, the callback, the `googleId` column and its unique index are all gone — but the requirement outlived the code. A specification that describes a feature nobody can use is worse than one that omits it: it is a promise a reader will check.

The README has two factual errors in the opposite direction. It lists share-token throttling among the things deliberately not built, when `public-shares.controller.ts` throttles the public surface at 60 requests per minute and the `sharing` capability requires it. And it names a `ShareGrant.role` column that the schema does not have — only `Share.role` exists.

Specs cannot be edited by hand; `spec-guard.sh` refuses it, because `openspec/specs/` is generated from archived deltas. Correcting the record therefore has to be a change, which is the point of the mechanism rather than an obstacle to it.

## What Changes

- Remove the `Google OAuth sign-in` requirement from the `authentication` capability, with a recorded reason and migration note rather than a silent deletion.
- Remove the Google clause from the `User identity` requirement, so identity is described as the single credential path the system actually has.
- Remove the `Google-only account attempts password login` scenario from `Login with email and password`. The requirement it supported — one indistinguishable failure — is unchanged and keeps its other scenarios.
- Correct the README's claim that share-token throttling is unimplemented.
- Correct the README's reference to a `ShareGrant.role` column.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `authentication`: loses the Google OAuth requirement entirely, and loses the Google clause and scenario from two requirements that otherwise keep their behaviour.

## Impact

- No code changes. No migration. The deltas describe what the code already does.
- `openspec/specs/authentication/spec.md` is rewritten by the archive step, which is the only sanctioned way to change it.
- A reviewer reading the specs and the README will find them describing the deployed system, which is the entire value of keeping either.
