# Guided Reading Path

## Step 1 — src/lib/versioning/version-registry.ts
**Why read this:** It is the source of truth for supported versions, deprecation state, docs paths, and default-version behavior.
**What to look for:** How `versionRegistry`, `listVersions()`, and `getDefaultVersion()` keep version metadata centralized.
**What to trace:** Read next into `src/services/api-version-service.ts` and `src/lib/http/api-context.ts`, which consume this registry.
**What a junior would likely miss:** The registry is not just documentation; it is runtime policy.

## Step 2 — src/lib/http/api-context.ts
**Why read this:** Three of the four route files pass through this file before validation or business logic. The exception is `src/app/api/platform/versions/route.ts`, which calls `requireSession()` directly (line 22) and skips the version and rollout steps.
**What to look for:** `buildApiContext()` composes auth, version negotiation, rollout checks, and runtime overrides.
**What to trace:** It calls `src/lib/auth/session.ts`, `src/services/api-version-service.ts`, and `src/lib/versioning/version-rollout.ts`; routes under `src/app/api/platform/**` call it.
**What a junior would likely miss:** Runtime rollout overrides have to be applied before access checks.

## Step 3 — src/lib/auth/session.ts
**Why read this:** It is the authentication boundary for the demo API.
**What to look for:** The exact headers required by `requireSession()`.
**What to trace:** `src/lib/http/api-context.ts` calls it; failures become `401` through `src/lib/http/api-errors.ts`.
**What a junior would likely miss:** Reading auth directly in routes leads to inconsistent protection.

## Step 4 — src/lib/auth/permissions.ts
**Why read this:** This file defines the reusable authorization rules the services rely on.
**What to look for:** `assertRole()` versus `assertCanMutateProfile()`, and why they are separate.
**What to trace:** `src/services/customer-profile-service.ts` and `src/services/api-version-service.ts` both call into it.
**What a junior would likely miss:** Ownership checks must target the exact record, not just the surrounding screen.

## Step 5 — src/lib/validation/customer-profile-schemas.ts
**Why read this:** It shows where the API contract is enforced before the service layer.
**What to look for:** `getCreateProfileSchema()` and `getUpdateProfileSchema()` returning different schemas per version.
**What to trace:** `src/app/api/platform/customer-profiles/route.ts`, `src/app/api/platform/customer-profiles/[profileId]/route.ts`, and `src/app/api/platform/versions/[version]/rollout/route.ts`.
**What a junior would likely miss:** Strict schemas are crucial when two versions coexist.

## Step 6 — src/lib/versioning/customer-profile-contracts.ts
**Why read this:** This is the migration layer between public contracts and canonical storage.
**What to look for:** `toCanonicalCreateInput()`, `toCanonicalUpdateInput()`, and `toVersionedCustomerProfile()`.
**What to trace:** The profile routes call it before and after `src/services/customer-profile-service.ts`.
**What a junior would likely miss:** Lossy backwards mappings should stay isolated here instead of leaking into services.

## Step 7 — src/services/customer-profile-service.ts
**Why read this:** It is the core business-logic owner for profile flows.
**What to look for:** `createProfile()`, `getProfile()`, `listProfiles()`, and `updateProfile()`, especially `assertValidLifecycleTransition()`.
**What to trace:** It is called by both profile route files and calls `src/repositories/customer-profile-repository.ts` plus `src/repositories/audit-log-repository.ts`.
**What a junior would likely miss:** State-transition rules belong here, not in the route.

## Step 8 — src/repositories/customer-profile-repository.ts
**Why read this:** It shows the real data boundary and the ownership isolation query.
**What to look for:** `buildVisibilityWhere()`, `listForSession()`, and `findByIdForSession()`.
**What to trace:** Called only by `src/services/customer-profile-service.ts`; it calls `src/lib/db/prisma.ts`.
**What a junior would likely miss:** Filtering after fetching is too late for security.

## Step 9 — src/services/api-version-service.ts
**Why read this:** It owns the operational side of versioning: rollout updates, usage summaries, and runtime definition resolution.
**What to look for:** `listVersionSummaries()`, `getEffectiveVersionDefinition()`, `updateRollout()`, and `recordUsage()`.
**What to trace:** Routes under `src/app/api/platform/versions/**` call it, and `src/lib/http/api-context.ts` depends on it during every request.
**What a junior would likely miss:** Version rollout is operational state, not just static metadata.

## Step 10 — src/repositories/version-catalog-repository.ts
**Why read this:** It persists the mutable rollout data that the registry alone cannot express.
**What to look for:** `getRuntimeState()` and `updateRollout()`.
**What to trace:** Only `src/services/api-version-service.ts` calls it; it calls `src/lib/db/prisma.ts`.
**What a junior would likely miss:** Mutable runtime state should not require a code redeploy.

## Step 11 — src/app/api/platform/customer-profiles/route.ts
**Why read this:** It demonstrates the intended route-handler shape for versioned REST endpoints.
**What to look for:** Thin orchestration: `buildApiContext()`, schema parse, contract migration, service call, response mapping, telemetry.
**What to trace:** It calls `src/lib/http/api-context.ts`, `src/lib/validation/customer-profile-schemas.ts`, `src/lib/versioning/customer-profile-contracts.ts`, `src/services/customer-profile-service.ts`, and `src/lib/http/route-utils.ts`.
**What a junior would likely miss:** Routes should orchestrate boundaries, not own business rules.

## Step 12 — src/app/api/platform/versions/[version]/rollout/route.ts
**Why read this:** It is the clearest example of an operational endpoint with strong permissions.
**What to look for:** How version parsing, auth, validation, admin-only service logic, and telemetry fit together.
**What to trace:** It calls `src/lib/http/api-context.ts`, `src/lib/validation/customer-profile-schemas.ts`, `src/services/api-version-service.ts`, and `src/lib/http/route-utils.ts`.
**What a junior would likely miss:** Operational endpoints often deserve stricter review than CRUD because they change live traffic behavior.

## Step 13 — tests/routes/version-rollout-route.test.ts
**Why read this:** It shows the API boundary being tested where auth mistakes actually matter.
**What to look for:** A route-level permission rejection without booting the full app.
**What to trace:** The test hits `src/app/api/platform/versions/[version]/rollout/route.ts`, which in turn exercises `src/lib/http/api-context.ts` and `src/lib/versioning/version-rollout.ts`. `src/services/api-version-service.ts` is **not** exercised: the test replaces the whole container with `vi.fn()` mocks (lines 8-16), and the 403 actually comes from the rollout gate. See `docs/learning/testing-rationale.md`.
**What a junior would likely miss:** Good tests isolate the failure mode instead of trying to stand up everything. Isolation has a cost, though: mock too much and the test can pass for a reason you did not intend. That is exactly what happens here.

## Reading-time budget

The server path (Steps 1-12) is about 1,100 lines. Measured with `wc -l`: registry 69, api-context 68, session 38, permissions 50, schemas 58, contracts 163, profile service 109, profile repository 128, version service 118, catalog repository 92, profiles route 119, rollout route 69. Plan on one sitting for Steps 1-6 and one for Steps 7-13.

## Exercise ladder (junior → senior)

Each exercise has a **Goal** and a **Check**. A Check is something you can verify mechanically. Where a check was actually run for these docs, the result is stated. "Not run: needs deps" means it requires `node_modules` (vitest, zod, next, prisma), which this checkout does not have.

### How to run the dependency-free checks without installing anything

Several modules import only types plus each other: `src/types/domain.ts`, `src/lib/http/api-errors.ts`, `src/lib/auth/permissions.ts`, `src/lib/versioning/version-registry.ts`, `src/lib/versioning/version-rollout.ts`, `src/lib/versioning/customer-profile-contracts.ts`, and both services. Copy them to a scratch folder **outside the repo**, rewrite each `from "@/x/y"` to a relative `from "../x/y.ts"`, then run:

```
node --experimental-transform-types --test your-checks.test.ts
```

Use `--experimental-transform-types`, not `--experimental-strip-types`. The latter rejects the constructor parameter properties in `ApiError` and the services (`ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX`). This was run on Node 22.16 for these docs: 17 + 2 cases, all passing.

### Level 1 (junior): read and predict

1. **Goal:** predict the version used by a request with `?version=v2` and header `x-api-version: v1`. **Check:** `api-context.ts:30-34`. The header is read first, so the answer is `v1`.
2. **Goal:** say what v1 returns for a profile stored as `{ givenName: "Grace", familyName: "Hopper", lifecycleState: "TRIAL" }`. **Check:** `toVersionedCustomerProfile` (`customer-profile-contracts.ts:140-148`) gives `fullName: "Grace Hopper"`, `status: "active"`. Run: case 10 confirms that TRIAL → `active`.
3. **Goal:** list the response headers on a v2 response. **Check:** `api-response.ts:24-37`. Only `x-api-version: v2` and `x-api-lifecycle: CURRENT` are set.
4. **Goal:** compute `stableBucket("beta-client")` by hand or in a REPL. **Check:** run `node -e 'console.log([..."beta-client"].reduce((s,c)=>s+c.charCodeAt(0),0)%100)'`, which prints `96`. This was run. So beta-client gets into v2 **only** because it is allowlisted (`version-registry.ts:46`).

### Level 2 (junior+): trace and explain

5. **Goal:** explain why a CLIENT asking for another client's profile gets 404 and not 403. **Check:** `customer-profile-repository.ts:100-105` (filter in the query) plus `customer-profile-service.ts:56-58`. Run: ported case 12 passes.
6. **Goal:** find which fields v1 PATCH accepts but silently drops. **Check:** compare `updateProfileV1Schema` (`customer-profile-schemas.ts:25`) with `toCanonicalUpdateInput` (`customer-profile-contracts.ts:116-124`). The answer is `externalReference`.
7. **Goal:** find which route does **not** record usage telemetry. **Check:** `grep -n recordVersionUsage src/app/api -r` lists only three route files. `versions/route.ts` is missing.

### Level 3 (mid): change behaviour safely

8. **Goal:** reject `Object.prototype` keys as versions. **Check:** change `getVersionDefinition` to `return Object.hasOwn(versionRegistry, version) ? versionRegistry[version as ApiVersionId] : undefined;`. Then a scratch node:test case `assert.equal(getVersionDefinition("toString"), undefined)` must pass. The current code fails it (case 6 asserts the current behaviour).
9. **Goal:** make v1 PATCH stop clobbering `familyName` when `fullName` has one token. **Check:** `toCanonicalUpdateInput("v1", { fullName: "Ada" }).familyName` should be `undefined` (left unchanged), while create keeps the `"Unknown"` fallback. Today it is `"Unknown"` (case 8).
10. **Goal:** make `changedFields` truthful. **Check:** filter out `undefined` values, either in the mapper or in the service at `customer-profile-service.ts:103`. A v1 email-only update must then audit `["email"]`. Today it audits 4 keys (case 15). Fixing it in the mapper also fixes the in-memory fake's spread-undefined divergence (`fake-repositories.ts:76-80`).
11. **Goal:** map Prisma's unique-violation error to 409. **Check:** a duplicate-email POST returns `{ code: "CONFLICT" }`. Not run: needs deps.

### Level 4 (senior): design and review

12. **Goal:** make telemetry unable to change the HTTP outcome (finding F4). **Check:** with a container mock whose `recordUsage` rejects, POST still returns 201, and the error is logged rather than thrown. Repeat for all five handlers. A shared wrapper is better than five copies. Not run: needs deps.
13. **Goal:** replace the character-sum bucket with a well-distributed, version-salted hash, without moving existing clients unexpectedly. **Check:** write down which clients change bucket at the current percentage. For `legacy-mobile-app` (72) and `internal-admin` (27), say whether they gain or lose v2 access at 40%. A rollout algorithm change is itself a rollout.
14. **Goal:** decide where deprecation truth lives: registry or `ApiVersion` table (finding F10). **Check:** after your change, exactly one place sets the `Sunset` header value, the dashboard (`version-dashboard.tsx:95`) and the generated docs (`scripts/generate-version-docs.ts:19`) read from it, and the unused columns are either read or dropped.
15. **Goal:** fix the route test so it proves the ADMIN-only rule (finding F1). **Check:** follow `docs/learning/testing-rationale.md`. The test must fail if you remove `assertRole(session, ["ADMIN"])` at `api-version-service.ts:96`, and must report the `/Role CLIENT cannot/` message.
