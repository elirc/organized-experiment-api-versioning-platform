# Flow Traces

## Flow: List profiles through v1
1. `src/components/version-dashboard.tsx` — user selects `v1`, which changes `selectedVersion`.
2. `src/hooks/use-customer-profiles.ts` — `useCustomerProfiles("v1")` fires `GET /api/platform/customer-profiles?version=v1`.
3. `src/app/api/platform/customer-profiles/route.ts` — `GET()` route handler starts orchestration.
4. `src/lib/http/api-context.ts` — `buildApiContext()` authenticates and resolves the effective version.
5. `src/lib/auth/session.ts` — `requireSession()` creates `SessionContext`.
6. `src/services/api-version-service.ts` — `getEffectiveVersionDefinition()` merges registry and runtime rollout state.
7. `src/lib/versioning/version-rollout.ts` — `assertVersionAccess()` checks rollout eligibility.
8. `src/lib/validation/customer-profile-schemas.ts` — `listProfilesQuerySchema.parse()` validates filters.
9. `src/services/customer-profile-service.ts` — `listProfiles()` checks read permissions.
10. `src/repositories/customer-profile-repository.ts` — `listForSession()` applies ownership-aware query scope.
11. `src/lib/versioning/customer-profile-contracts.ts` — `toVersionedCustomerProfile()` formats canonical rows as `v1`.
12. `src/lib/http/route-utils.ts` — `recordVersionUsage()` logs the request.
13. Returns `200` with `v1` profile payloads.

## Flow: Create profile through v2
1. External client or test caller sends `POST /api/platform/customer-profiles` with `x-api-version: v2`.
2. `src/app/api/platform/customer-profiles/route.ts` — `POST()` receives the request.
3. `src/lib/http/api-context.ts` — `buildApiContext()` resolves session and version.
4. `src/lib/validation/customer-profile-schemas.ts` — `getCreateProfileSchema("v2").parse()` validates the body.
5. `src/lib/versioning/customer-profile-contracts.ts` — `toCanonicalCreateInput()` migrates the `v2` contract to canonical DTOs.
6. `src/services/customer-profile-service.ts` — `createProfile()` checks roles and decides audit metadata.
7. `src/repositories/customer-profile-repository.ts` — `create()` inserts the canonical row.
8. `src/repositories/audit-log-repository.ts` — `record()` writes `customer_profile.created`.
9. `src/lib/versioning/customer-profile-contracts.ts` — `toVersionedCustomerProfile()` converts the canonical record back into `v2`.
10. `src/lib/http/api-response.ts` — `jsonWithVersionHeaders()` attaches version headers.
11. `src/lib/http/route-utils.ts` — `recordVersionUsage()` stores usage telemetry.
12. Returns `201` with the `v2` profile payload.

## Flow: Reject invalid archived-to-active transition
1. Caller sends `PATCH /api/platform/customer-profiles/[profileId]` for an archived record.
2. `src/app/api/platform/customer-profiles/[profileId]/route.ts` — `PATCH()` parses the versioned patch body.
3. `src/lib/http/api-context.ts` — `buildApiContext()` authenticates and resolves version.
4. `src/lib/versioning/customer-profile-contracts.ts` — `toCanonicalUpdateInput()` converts the versioned patch into canonical fields.
5. `src/services/customer-profile-service.ts` — `updateProfile()` loads the visible record with `getProfile()`.
6. `src/repositories/customer-profile-repository.ts` — `findByIdForSession()` fetches only records visible to the caller.
7. `src/lib/auth/permissions.ts` — `assertCanMutateProfile()` verifies mutation rights.
8. `src/services/customer-profile-service.ts` — `assertValidLifecycleTransition()` (lines 23-35) throws `CONFLICT` because the requested `lifecycleState` differs from `ARCHIVED`. Only the lifecycle field is frozen. A PATCH that changes only `email` on an archived profile succeeds (verified with node:test).
9. `src/lib/http/route-utils.ts` — `toErrorResponse()` converts the error and `recordVersionUsage()` logs the failure.
10. Returns `409` with `code: "CONFLICT"`.

## Flow: Admin updates v2 rollout percentage
1. `src/components/version-dashboard.tsx` — user clicks `Roll v2 out to 75%`.
2. `src/hooks/use-api-versions.ts` — `useUpdateVersionRollout()` fires `PATCH /api/platform/versions/v2/rollout`.
3. `src/app/api/platform/versions/[version]/rollout/route.ts` — `PATCH()` resolves `versionId` from the path.
4. `src/lib/http/api-context.ts` — `buildApiContext()` authenticates the admin and resolves the effective version definition.
5. `src/lib/validation/customer-profile-schemas.ts` — `rolloutUpdateSchema.parse()` validates the operational payload.
6. `src/services/api-version-service.ts` — `updateRollout()` enforces `ADMIN` role and writes the audit event.
7. `src/repositories/version-catalog-repository.ts` — `updateRollout()` persists runtime rollout state.
8. `src/repositories/audit-log-repository.ts` — `record()` writes `api_version.rollout_updated`.
9. `src/lib/http/route-utils.ts` — `recordVersionUsage()` logs the operational request.
10. Returns `200` with the merged version summary.

## Flow: Reject client rollout change (as the committed test actually runs it)

Corrected in this pass. The earlier version of this trace said the test reaches `assertRole()`. It does not.

1. `tests/routes/version-rollout-route.test.ts:43-55`: the test builds a `NextRequest` with `x-user-role: CLIENT` and `x-client-id: legacy-mobile-app`.
2. `tests/routes/version-rollout-route.test.ts:8-16`: the whole `services` container is replaced with `vi.fn()` mocks. `getEffectiveVersionDefinition` resolves to v2 with `percentage: 40` and `allowlistClientIds: ["beta-client"]` (lines 26-37).
3. `src/app/api/platform/versions/[version]/rollout/route.ts:28-30`: the path is parsed to `v2` and `buildApiContext(request, "v2")` is called.
4. `src/lib/http/api-context.ts:49-51`: the session is valid, and the mocked effective definition comes back.
5. `src/lib/versioning/version-rollout.ts:19-33`: `CLIENT` gets no bypass, `legacy-mobile-app` is not allowlisted, and `stableBucket("legacy-mobile-app")` is **72**, which is not below 40. The function throws `forbidden("Version v2 is not rolled out to client legacy-mobile-app yet.")`.
6. The route's `catch` (`route.ts:56-68`) builds the 403 response and calls the **mocked** `recordUsage`.
7. Returns `403` with `code: "FORBIDDEN"`. Steps for `rolloutUpdateSchema.parse()` (line 31) and `updateRollout()` (line 34) never run. Even if they did, `updateRollout` is a mock, so the real `assertRole(session, ["ADMIN"])` at `api-version-service.ts:96` is never exercised by this test.

How this was verified: `assertVersionAccess` was run under `node --experimental-transform-types --test` with the exact session and mocked definition from the test. It throws a 403 whose message matches `/not rolled out/`. The vitest file itself was not run: it needs deps.

## Flow: Dashboard first load (why the v2 panel shows an error)

1. `src/app/page.tsx:21` renders `<VersionDashboard />`. `src/app/layout.tsx` wraps it in `Providers`, which creates one `QueryClient` with `staleTime: 30_000` (`src/components/providers.tsx:7-16`).
2. `src/components/version-dashboard.tsx:23`: `selectedVersion` starts as `"v1"`.
3. Two queries start in parallel. `useApiVersions()` (`use-api-versions.ts:45-53`) uses **admin** headers, and `useCustomerProfiles("v1")` (`use-customer-profiles.ts:57-62`) uses **client** headers (`demo-session.ts:1-6`).
4. The user clicks "Explore v2" (`version-dashboard.tsx:52-56`). The query key changes to `["customer-profiles", "v2"]`.
5. `GET /api/platform/customer-profiles?version=v2` with `x-api-version: v2` and `x-client-id: legacy-mobile-app` passes through `buildApiContext` to `assertVersionAccess`. Bucket 72 ≥ 40, so the result is 403.
6. `use-customer-profiles.ts:49-51` throws `new Error(body.error)`. The panel renders the message in coral text (`version-dashboard.tsx:144-148`): "Version v2 is not rolled out to client legacy-mobile-app yet."
7. The user clicks "Roll v2 out to 75%" (`version-dashboard.tsx:106-112`). Rollout becomes 75% and `legacy-mobile-app` is added to the allowlist. `onSuccess` invalidates only `["api-versions"]` (`use-api-versions.ts:71-75`), **not** `["customer-profiles", ...]`. The cached v2 error therefore stays until React Query retries or refetches (for example, on window focus or after switching versions and back). This is from reading. React Query's refetch behaviour on errored queries was not exercised here.

## Debugging scenarios (symptom → where to look → cause)

Each scenario follows a real code path. "Verified" means it was reproduced with node:test against the scratch copy. Otherwise the scenario comes from reading the code.

### 1. Dashboard v2 panel: "Version v2 is not rolled out to client legacy-mobile-app yet."
- **Where to look:** `src/lib/versioning/version-rollout.ts:24-33`, `src/lib/versioning/version-registry.ts:44-47`, `src/lib/http/demo-session.ts:4`.
- **Cause:** the demo client's bucket is 72 and the baseline rollout is 40% with no allowlist entry for it. This is expected behaviour, not a bug. Press the 75% button, or PATCH the rollout as an admin. Verified.

### 2. Every request returns 500 on a fresh database
- **Where to look:** `prisma/schema.prisma:66` (`CustomerProfile.owner` FK), `:80` (`ApiUsageLog.actor` FK), `:91` (`AuditLog.actor` FK); `src/lib/http/route-utils.ts:63-70`.
- **Cause:** the repo has no seed and no migrations, so the `User` table is empty. The demo headers claim `user_client_01` / `user_admin_01`, which do not exist. `recordVersionUsage` inserts `ApiUsageLog.actorUserId = "user_client_01"`, the FK fails, and the success path's `await` throws. The `catch` then tries to record again, fails again, and the error escapes the handler. Fix: insert `User` rows whose `id`s match `demo-session.ts`. From reading. Not run: needs Postgres.

### 3. `?version=v1` seems to be ignored; the response says `x-api-version: v2`
- **Where to look:** `src/lib/http/api-context.ts:30-34`.
- **Cause:** the `x-api-version` header beats the query parameter. The dashboard hook sends both (`use-customer-profiles.ts:42-46`), so editing one in devtools changes nothing.

### 4. Duplicate email returns 500 instead of 409
- **Where to look:** `prisma/schema.prisma:60,63`; `src/lib/http/route-utils.ts:46-53`.
- **Cause:** the Prisma unique-constraint error is neither `ZodError` nor `ApiError`, so it falls into the generic 500 branch. From reading.

### 5. A v1 PATCH `{ "fullName": "Cher" }` wiped the family name
- **Where to look:** `src/lib/versioning/customer-profile-contracts.ts:64-71,116-124`.
- **Cause:** `splitFullName` substitutes `"Unknown"` when there is no second token, and on PATCH that value overwrites the stored `familyName`. Verified.

### 6. A v1 client gets 409 when saving an unchanged archived profile
- **Where to look:** `customer-profile-contracts.ts:73-79`, `customer-profile-service.ts:23-35`.
- **Cause:** the client read `status: "inactive"`, which maps back to `SUSPENDED`. That is a lifecycle change away from `ARCHIVED`, so the service throws CONFLICT. Verified.

### 7. Audit log says `givenName`, `familyName`, `email`, `lifecycleState` all changed, but the user only edited email
- **Where to look:** `customer-profile-service.ts:103`, `customer-profile-contracts.ts:119-124`.
- **Cause:** `Object.keys(input)` counts keys whose value is `undefined`. Verified.

### 8. `?version=toString` returns 500 rather than 400
- **Where to look:** `src/lib/versioning/version-registry.ts:57-59`, `src/lib/http/api-context.ts:36-40,51`.
- **Cause:** the property lookup finds `Object.prototype.toString`, so the "unsupported version" guard passes. A later step then sees an undefined version ID. The lookup part is verified. The 500 itself comes from reading. Fix: `Object.hasOwn(versionRegistry, version)`.

### 9. Rollout change made in the database has no effect on `Deprecation` headers
- **Where to look:** `src/services/api-version-service.ts:85-88`, `src/lib/http/api-response.ts:27-37`.
- **Cause:** only `rollout` is read from the database. `lifecycle` and `sunsetDate` always come from `versionRegistry`.

### 10. Usage counts on the dashboard look low for the version catalog
- **Where to look:** `src/app/api/platform/versions/route.ts:20-36`.
- **Cause:** that handler never calls `recordVersionUsage`, so catalog reads are invisible. Only profile and rollout routes are counted.

### 11. A created profile returned 500, but the row exists
- **Where to look:** `src/app/api/platform/customer-profiles/route.ts:85-117`.
- **Cause:** the telemetry write after the create failed, and the `catch` converted the success into an error (finding F4). Check the `AuditLog` table for `customer_profile.created` to confirm the write happened.
