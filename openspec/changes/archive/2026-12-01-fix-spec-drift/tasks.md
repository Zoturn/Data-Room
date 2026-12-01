## 1. Specification

- [x] 1.1 Remove the `Google OAuth sign-in` requirement with a `**Reason**` naming commit `12a4e6c` and a `**Migration**` recording that no account ever held a `googleId`
- [x] 1.2 Modify `User identity`, copying the whole requirement, to drop the Google clause and its linking scenario
- [x] 1.3 Add a trimming scenario to `User identity`, so the normalisation rule keeps coverage the removed scenario was carrying
- [x] 1.4 Modify `Login with email and password`, copying the whole requirement and every surviving scenario, to drop the Google-only scenario

## 2. README

- [x] 2.1 Correct the throttling cut: the public share surface is throttled at 60 requests per minute by `public-shares.controller.ts`
- [x] 2.2 Correct the role reference: only `Share.role` exists, not `ShareGrant.role`
- [x] 2.3 Re-read the surrounding claims in both sections and confirm each is still true of the deployed system

## 3. Close out

- [x] 3.1 Run `openspec validate fix-spec-drift --strict`
- [ ] 3.2 Run `pnpm typecheck && pnpm lint && pnpm test` and confirm nothing regressed
- [ ] 3.3 Archive the change, then run `openspec show` on the `authentication` capability and confirm every surviving requirement and scenario is intact
- [ ] 3.4 Act on everything the docs-sync hook reports
