# Testing Rationale

`tests/routes/version-rollout-route.test.ts` — `rejects a non-admin caller from changing rollout policy`
- This matters because rollout configuration changes live traffic behavior immediately. If this endpoint loses its admin-only guard, an external client could expand or shut down version access for everyone else.
- **Correction (verified in this pass).** This test does **not** guard the role check in `ApiVersionService.updateRollout()`, although it is described that way. Two facts in the test file prevent it. First, the whole container is mocked (`tests/routes/version-rollout-route.test.ts:8-16`), so `updateRollout` is `mockUpdateRollout`, a `vi.fn()`, and the real `assertRole(session, ["ADMIN"])` at `src/services/api-version-service.ts:96` never runs. Second, the caller's `x-client-id` is `legacy-mobile-app` (line 49), whose rollout bucket is 72, and the mocked v2 definition has `percentage: 40` with an allowlist of only `beta-client` (lines 33-36). So `assertVersionAccess` throws at `src/lib/versioning/version-rollout.ts:33` from inside `buildApiContext` (`src/lib/http/api-context.ts:54`), before the body is even parsed. The assertions (`status 403`, `code FORBIDDEN`, mock not called, lines 63-67) are equally satisfied by that rollout rejection.
- What it **does** guard: the route rejects a CLIENT outside the rollout without calling `updateRollout`. That is still worth having. But deleting `assertRole(session, ["ADMIN"])` from the service would leave this test green.
- How to make it test what it claims: use an allowlisted client (`x-client-id: beta-client`), so the request gets past the rollout gate. Then either (a) keep the real `ApiVersionService` wired to the in-memory fakes from `tests/fakes/fake-repositories.ts` instead of mocking it, or (b) add a service-level test: `new ApiVersionService(new InMemoryVersionCatalogRepository(), new InMemoryUsageMetricRepository(), new InMemoryAuditLogRepository()).updateRollout(clientSession, "v2", {...})` rejects with `FORBIDDEN`. Also assert on the error **message** (`/Role CLIENT cannot/` vs `/not rolled out/`), so the two 403 sources can be told apart.
- A more thorough production suite would add audit-log assertions, malformed payload cases, and coverage for internal roles like `SUPPORT` and `ANALYST`.

`tests/validation/customer-profile-schemas.test.ts` — `rejects a malformed v2 payload before it reaches the service layer`
- This matters because version migration work often introduces partial client payloads during rollout. The API needs to fail fast at the boundary instead of letting half-shaped objects hit the domain layer.
- The test guards against a regression where `getCreateProfileSchema("v2")` becomes too permissive and accepts a missing `familyName`.
- A stronger suite would add explicit unknown-key checks, bad enum values, and cross-version tests proving that `v1` and `v2` reject each other’s shapes.

`tests/services/customer-profile-service.test.ts` — `blocks invalid lifecycle transitions from ARCHIVED back to ACTIVE`
- This matters because archived records often represent final or immutable states in downstream systems. If that invariant slips, reactivation can corrupt reporting, audit expectations, or external syncs.
- The test guards against someone moving the transition rule out of `CustomerProfileService` or weakening it during a future feature change.
- A more complete suite would exercise every allowed and disallowed lifecycle transition, plus concurrent update scenarios if the project later adds optimistic locking.

`tests/services/customer-profile-service.test.ts` — `does not return another client's profile to a regular client session`
- This matters because ownership scoping bugs are the fastest way to create a real security incident in CRUD systems.
- The test guards against a regression where `findByIdForSession()` or the service call path stops honoring owner-based visibility.
- A more complete suite would add list-query isolation, admin/support visibility checks, and repository-level integration tests against a real database.

## Test inventory (counted)

| File | `it(...)` cases | Real code exercised | Mocked or faked |
| --- | --- | --- | --- |
| `tests/routes/version-rollout-route.test.ts` | 1 | route, `buildApiContext`, `requireSession`, `assertVersionAccess`, `toErrorResponse`, `jsonWithVersionHeaders` | entire `services` container (`vi.mock`, lines 8-16) |
| `tests/services/customer-profile-service.test.ts` | 2 | `CustomerProfileService`, `permissions.ts`, `api-errors.ts` | repositories via in-memory fakes |
| `tests/validation/customer-profile-schemas.test.ts` | 1 | `createProfileV2Schema` | nothing |
| **Total** | **4** | | |

`tests/fakes/fake-repositories.ts` (138 lines) implements all four repository interfaces, but only `InMemoryCustomerProfileRepository` and `InMemoryAuditLogRepository` are used by any test. `InMemoryUsageMetricRepository` and `InMemoryVersionCatalogRepository` are unused, so `ApiVersionService` has **no** direct test. Nothing covers `customer-profile-contracts.ts` (the core of the project), `getRequestedVersion`, `jsonWithVersionHeaders` headers, or `recordVersionUsage`.

The vitest suite was **not run** for these docs (no `node_modules`; `npm test` = `vitest run`, `package.json:10`).

### Fidelity of the in-memory fake

`InMemoryCustomerProfileRepository` mirrors `buildVisibilityWhere` in its own `applyVisibility` (`fake-repositories.ts:21-30`). That is a second copy of the rule, and it is the one the service tests actually exercise. If someone changes the Prisma rule (`customer-profile-repository.ts:41-49`), the tests stay green. Two smaller divergences: the fake's `update` (lines 73-84) spreads `undefined` values over the record (`{ ...current, ...input }`), whereas Prisma treats `undefined` as "leave unchanged". And the fake never enforces unique `email`/`externalReference`. So the fake can disagree with Prisma on exactly the cases where `toCanonicalUpdateInput` emits `undefined` keys, which it always does (finding F7).

## Checks run for these docs (node:test, no dependencies)

Method: the dependency-free modules (`domain.ts`, `api-errors.ts`, `permissions.ts`, `version-registry.ts`, `version-rollout.ts`, `customer-profile-contracts.ts`, `customer-profile-service.ts`, `fake-repositories.ts`) were copied to a scratch folder outside the repo. `@/` imports were rewritten to relative `.ts` paths, and nothing else was changed. Command: `node --experimental-transform-types --test checks.test.ts` on Node 22.16. Result: **17 tests, 17 pass, 0 fail.**

`--experimental-strip-types` alone is not enough. It fails at load with `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX: TypeScript parameter property is not supported in strip-only mode`, because `ApiError` (`api-errors.ts:13-18`) and both services use constructor parameter properties.

| # | Case | Proves |
| --- | --- | --- |
| 1 | route-test CLIENT rejected by rollout gate at 40% | finding F1 |
| 2 | `legacy-mobile-app` denied at 72%, admitted at 73% | bucket = 72 |
| 3 | anagram `ppa-elibom-ycagel` behaves identically | F11 |
| 4 | ADMIN passes at 0% | internal bypass (`version-rollout.ts:20`) |
| 5 | default is v1; v2 baseline 40% | registry values |
| 6 | `getVersionDefinition("toString")` is a function; `"constructor"`, `"__proto__"` truthy; `"v3"` undefined | F3 |
| 7 | v1 create splits whitespace, forces `marketingOptIn: false`, maps `inactive → SUSPENDED` | mapper |
| 8 | `fullName: "Ada"` → `familyName: "Unknown"` | data-loss on PATCH |
| 9 | v1 update emits 4 keys, v2 emits 5, values `undefined` | F7 root cause |
| 10 | TRIAL reads `active`, writes back `ACTIVE` | F6 |
| 11 | (ported vitest) ARCHIVED → ACTIVE is 409 | committed test logic passes |
| 12 | (ported vitest) foreign profile is 404 | committed test logic passes |
| 13 | v1 echo of archived `inactive` → 409 | F6 |
| 14 | email change on ARCHIVED succeeds | F8 |
| 15 | audit `changedFields` lists undefined keys | F7 |
| 16 | ANALYST and non-owner CLIENT cannot mutate | `permissions.ts:39-50` |
| 17 | ANALYST cannot create | `customer-profile-service.ts:67` |

Cases 11 and 12 re-express the two committed vitest service tests with `node:assert`. Their passing shows that the service logic and fakes behave as the vitest file expects. It does not prove that the vitest file itself runs.

## Exercises

- **Goal (junior):** count the tests yourself. **Check:** `grep -c "it(" tests/*/*.test.ts` prints 1, 2 and 1 for the three files, 4 in total. This was run.
- **Goal (mid):** write the service-level ADMIN-only rollout test described above, using the unused fakes. **Check:** temporarily delete `assertRole(session, ["ADMIN"]);` at `api-version-service.ts:96`. Your new test must fail and the existing route test must still pass. That demonstrates the gap. The vitest version was not run: it needs deps. A node:test version **was run** with the scratch-copy method above, plus `api-version-service.ts`. Its value imports (`permissions.ts`, `version-registry.ts`) are dependency-free, and the repository imports are `import type`. It has two cases: (1) a `CLIENT` calling `updateRollout` with the allowlisted `beta-client` ID is rejected with `/Role CLIENT cannot/` and nothing is audited; (2) an ADMIN update to 75% returns `lifecycle: "CURRENT"` from the registry, writes `api_version.rollout_updated`, and `getEffectiveVersionDefinition("v2")` then reports 75%. Result: **2 pass, 0 fail.** The deletion experiment was not performed, because that would mean editing source.
- **Goal (senior):** add contract tests for `toVersionedCustomerProfile(toCanonicalCreateInput(...))` round-trips for every lifecycle state × version. **Check:** the TRIAL and ARCHIVED rows must fail for v1 until you decide on a policy (see `docs/architecture/domain-model.md`). Make the test document that policy explicitly instead of hiding it.
