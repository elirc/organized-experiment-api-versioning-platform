# Auth And Permissions

Authentication flow:
- Session extraction happens in `src/lib/auth/session.ts` inside `requireSession()`. The check is at the top of the file and throws `UNAUTHORIZED` before routes proceed if `x-user-id`, `x-user-role`, or `x-client-id` are missing.
- Request setup happens in `src/lib/http/api-context.ts` inside `buildApiContext()`. The middle of that file calls `requireSession()`, resolves the requested version, merges rollout overrides through `services.apiVersions.getEffectiveVersionDefinition()`, and then applies `assertVersionAccess()`.

Authorization flow:
- Role checks are centralized in `src/lib/auth/permissions.ts`. `assertRole()` is the generic guard used by `CustomerProfileService.listProfiles()`, `CustomerProfileService.getProfile()`, `CustomerProfileService.createProfile()`, and `ApiVersionService.updateRollout()`. `updateProfile()` reaches it indirectly through `getProfile()` (`customer-profile-service.ts:90`).
- Ownership checks are also centralized in `src/lib/auth/permissions.ts`. `assertCanMutateProfile()` enforces that only `ADMIN`, `SUPPORT`, or the owning `CLIENT` can modify a profile.
- Read isolation is enforced lower in the stack in `src/repositories/customer-profile-repository.ts`. `buildVisibilityWhere()` scopes client reads by `ownerUserId`, so `findByIdForSession()` and `listForSession()` never fetch another client's rows in the first place.

Role matrix in this codebase:
- `ADMIN`
  Can list profiles, read any profile, create profiles, update profiles, and change rollout state through `ApiVersionService.updateRollout()` in `src/services/api-version-service.ts`.
- `SUPPORT`
  Can list profiles, read any profile, create profiles, and update profiles through `src/services/customer-profile-service.ts`, but cannot change rollout because `ApiVersionService.updateRollout()` only accepts `ADMIN`.
- `ANALYST`
  Can list and read profiles through `CustomerProfileService.listProfiles()` and `CustomerProfileService.getProfile()`, but cannot mutate profiles or rollout.
- `CLIENT`
  Can list and read only owned profiles because `src/repositories/customer-profile-repository.ts` scopes queries by `ownerUserId`.
  Can update only owned profiles because `assertCanMutateProfile()` checks `profile.ownerUserId === session.userId`.
  Cannot change rollout because `assertRole(session, ["ADMIN"])` rejects inside `ApiVersionService.updateRollout()`.

Version access:
- `src/lib/versioning/version-rollout.ts` contains `assertVersionAccess()`. This runs before validation or service logic and gates `CLIENT` access by percentage rollout and allowlist.
- Internal roles bypass rollout checks in that file so support and admin tooling can inspect versions that are not fully rolled out yet.

Audit and operational safety:
- `src/services/customer-profile-service.ts` writes audit records through `PrismaAuditLogRepository.record()` after create and update.
- `src/services/api-version-service.ts` writes an audit record after rollout changes so operational changes are traceable.

Multi-tenancy status:
- Multi-tenancy is not included. The realistic boundary in this project is user ownership rather than tenant membership.
- To add multi-tenancy later, `tenantId` would need to be added to `User`, `CustomerProfile`, `ApiUsageLog`, and `AuditLog` in `prisma/schema.prisma`.
- `buildVisibilityWhere()` in `src/repositories/customer-profile-repository.ts` would need to scope every query by `tenantId`, not just `ownerUserId`.
- `SessionContext` in `src/types/domain.ts` and `requireSession()` in `src/lib/auth/session.ts` would need to carry `tenantId`.
- `assertCanMutateProfile()` in `src/lib/auth/permissions.ts` would need a separate tenant-level rule so platform roles and org roles stay distinct.

## Role matrix with line anchors

Every cell below was checked against the code by reading. The service-level cells for `updateProfile`, `getProfile` and `createProfile` were also run through `node:test` (see the verification log in `docs/architecture/README.md`).

| Operation | ADMIN | SUPPORT | ANALYST | CLIENT | Enforced at |
| --- | --- | --- | --- | --- | --- |
| Any profile or rollout route | needs headers | needs headers | needs headers | needs headers | `session.ts:25` (401) |
| Use a version not rolled out to it | yes (bypass) | yes (bypass) | yes (bypass) | only if allowlisted or bucket < % | `version-rollout.ts:20-31` |
| List profiles | all | all | all | own only | `customer-profile-service.ts:47`, `customer-profile-repository.ts:41-49` |
| Read one profile | all | all | all | own only, else **404** | `customer-profile-service.ts:52-58` |
| Create profile | yes | yes | **no (403)** | yes (owner = self) | `customer-profile-service.ts:67` |
| Update profile | yes | yes | **no (403)** | own only | `permissions.ts:39-50` |
| Read version catalog (`GET /versions`) | yes | yes | yes | **yes** | `versions/route.ts:22` (session only) |
| Change rollout | yes | no (403) | no (403) | no (403) | `api-version-service.ts:96` |

Two cells deserve a closer look.

**404, not 403, for other clients' profiles.** The repository's `findFirst` includes the ownership filter:

```ts
    const record = await prisma.customerProfile.findFirst({
      where: {
        id: profileId,
        ...buildVisibilityWhere(session)
      }
    });
```

(`src/repositories/customer-profile-repository.ts:100-105`.) A client asking for someone else's profile gets `null` and then `notFound("Customer profile was not found for this session.")` (`customer-profile-service.ts:56-58`). This hides whether the ID exists. The ported vitest case "does not return another client's profile" checks exactly this, and it passed under node:test.

**An ANALYST updating a profile gets 403, not 404.** `updateProfile` first calls `getProfile`, which succeeds for ANALYST (all-visible), and then `assertCanMutateProfile` rejects it at `permissions.ts:49`.

## The order checks run in

For `PATCH /api/platform/customer-profiles/[profileId]` (`[profileId]/route.ts:66-115`):

1. `requireSession` (`api-context.ts:49`): 401
2. version lookup (`api-context.ts:50`, `36-40`): 400
3. rollout gate (`api-context.ts:54`): 403 "not rolled out"
4. body schema (`route.ts:75-76`): 400 `VALIDATION_ERROR`
5. `getProfile`: role list (`customer-profile-service.ts:52`) and visibility (404)
6. `assertCanMutateProfile` (`customer-profile-service.ts:92`): 403
7. `assertValidLifecycleTransition` (`customer-profile-service.ts:93`): 409

So a CLIENT sending a malformed body for someone else's profile gets 400, not 404. Validation runs before the existence check. That is intentional at the edge, but it means 400-vs-404 reveals nothing about existence. Good.

## Rollout gate in detail (`src/lib/versioning/version-rollout.ts`)

```ts
function stableBucket(clientId: string): number {
  return [...clientId].reduce((sum, character) => sum + character.charCodeAt(0), 0) % 100;
}
```

- The bucket depends only on `clientId`, never on the user or the request, so one client always gets the same decision for a given percentage. That is the "stable" property the header comment asks for (line 9: avoid `Math.random()` per request).
- The comparison is `stableBucket(...) < version.rollout.percentage` (line 29). 0% admits no one by bucket and 100% admits everyone.
- Weakness (finding F11): a character-code sum puts anagrams in the same bucket, and similar IDs cluster. Measured values: `legacy-mobile-app` → 72, `beta-client` → 96, `internal-admin` → 27, `ppa-elibom-ycagel` → 72. A hash such as SHA-256 of `versionId + clientId` mod 100 would spread clients better and would stop the same clients from always being first in every rollout. Including the version ID matters for that second point.
- The demo client `legacy-mobile-app` (`demo-session.ts:4`) is outside v2's default 40% rollout (`version-registry.ts:44-47`) and is not in its allowlist. That is why the dashboard's v2 panel shows an error until an admin presses "Roll v2 out to 75%" (`version-dashboard.tsx:106-112`). That button also adds `legacy-mobile-app` to the allowlist.

## Verified gaps (senior review)

1. **Version catalog leaks rollout plans to clients (F9).** `src/app/api/platform/versions/route.ts:22` calls `requireSession(request)` and discards the result, so any authenticated `CLIENT` can list every version's `allowlistClientIds`. That includes other customers' client IDs. The file's own header (line 9) warns about leaking rollout plans to unauthenticated callers, but authenticated non-staff callers can still see them. Fix: `assertRole(session, ["ADMIN", "SUPPORT", "ANALYST"])`, or strip `rollout.allowlistClientIds` for `CLIENT`. Verified by reading.
2. **`repository.update` is unscoped.** `customer-profile-repository.ts:118-127` updates `where: { id: profileId }` with no visibility filter. Today this is safe only because `updateProfile` always calls `getProfile` first (`customer-profile-service.ts:90`). A future caller that skips that step gets no protection from the repository. That contradicts the stated principle in `buildVisibilityWhere`'s comment (lines 46-47). Fix: `updateMany({ where: { id, ...buildVisibilityWhere(session) } })` and check `count`, or pass the session in.
3. **Read-then-write race.** The ownership/lifecycle check (`customer-profile-service.ts:90-93`) and the write (line 95) are separate statements with no transaction or version column. Two concurrent PATCHes can each pass `assertValidLifecycleTransition` against a stale `existing`. For example, one archives the profile while the other reactivates it, and the last write wins. Verified by reading. There is no `updatedAt` precondition in `update()`.
4. **Dead helper (F12).** `assertCanViewProfile` (`permissions.ts:30-37`) is exported but never called (grep finds only its definition). `canViewProfile` duplicates the role list in `buildVisibilityWhere`, so the two can drift apart. Either delete it or make the repository's rule the single source.
5. **Header identity.** Covered by the senior note at `session.ts:31`. Mentioned here only because the role matrix above is meaningless while roles come from request headers.

## Exercises

- **Goal (junior):** list every place a 403 can come from. **Check:** you should find exactly four `forbidden(` call sites: `permissions.ts:17`, `permissions.ts:35` (dead), `permissions.ts:49`, and `version-rollout.ts:33`. Run `grep -rn "forbidden(" src`.
- **Goal (mid):** make `GET /api/platform/versions` staff-only without breaking the dashboard. **Check:** the dashboard uses `demoAdminHeaders` (`use-api-versions.ts:50`), so it keeps working, and a request with `demoClientHeaders` should now return 403. Not run: needs deps. Add a vitest route test that mocks the container the way `tests/routes/version-rollout-route.test.ts:8-16` does.
- **Goal (senior):** move the ownership filter into `update()` so the service's pre-read is no longer load-bearing. **Check:** the in-memory fake (`tests/fakes/fake-repositories.ts:73-84`) must change as well, or the fake and Prisma will disagree. Make `updateProfile` with a foreign `profileId` still return 404 and never touch the row.
