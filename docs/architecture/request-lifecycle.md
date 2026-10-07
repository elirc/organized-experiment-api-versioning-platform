# Request Lifecycle

Request: Create a customer profile through the deprecated `v1` contract
1. `src/app/api/platform/customer-profiles/route.ts` — `POST()` receives the request, calls `buildApiContext()`, parses the `v1` body with `getCreateProfileSchema()`, and migrates it with `toCanonicalCreateInput()`.
2. `src/lib/http/api-context.ts` — `buildApiContext()` verifies auth and resolves the effective version definition.
3. `src/lib/auth/session.ts` — `requireSession()` reads session headers and rejects missing auth.
4. `src/services/api-version-service.ts` — `getEffectiveVersionDefinition()` merges static registry data with runtime rollout state.
5. `src/lib/versioning/version-rollout.ts` — `assertVersionAccess()` checks whether the caller can use the requested version.
6. `src/lib/validation/customer-profile-schemas.ts` — `getCreateProfileSchema("v1").parse()` enforces the legacy request shape.
7. `src/lib/versioning/customer-profile-contracts.ts` — `toCanonicalCreateInput()` converts `fullName` and `status` into canonical fields.
8. `src/services/customer-profile-service.ts` — `createProfile()` checks the create role list (`assertRole(session, ["ADMIN", "SUPPORT", "CLIENT"])` at line 67; `ANALYST` is excluded) and writes the audit event. It does **not** call `assertCanMutateProfile()`, because there is no existing record whose ownership could be checked yet. Ownership comes from `apiContext.session.userId`, which the route passes into `toCanonicalCreateInput()` at `route.ts:80-84`.
9. `src/repositories/customer-profile-repository.ts` — `create()` inserts the canonical profile record.
10. `src/repositories/audit-log-repository.ts` — `record()` writes `customer_profile.created`.
11. `src/lib/http/api-response.ts` — `jsonWithVersionHeaders()` adds `Deprecation`, `Warning`, and `Sunset` headers for `v1`.
12. `src/lib/http/route-utils.ts` — `recordVersionUsage()` (called at `route.ts:98-103`) writes an `ApiUsageLog` row with `deprecationFired: true`, because v1's lifecycle is `DEPRECATED`.
13. Returns `201` with `{ profile: { id, externalReference, fullName, email, status, createdAt } }`

Request: List customer profiles through the `v2` contract
1. `src/app/api/platform/customer-profiles/route.ts` — `GET()` receives the request, builds the API context, parses query filters with `listProfilesQuerySchema`, and maps results with `toVersionedCustomerProfile()`.
2. `src/lib/http/api-context.ts` — `buildApiContext()` authenticates the request and resolves rollout-aware version metadata.
3. `src/lib/auth/session.ts` — `requireSession()` creates `SessionContext`.
4. `src/services/api-version-service.ts` — `getEffectiveVersionDefinition()` applies runtime rollout overrides.
5. `src/lib/versioning/version-rollout.ts` — `assertVersionAccess()` blocks callers that are outside the rollout window.
6. `src/lib/validation/customer-profile-schemas.ts` — `listProfilesQuerySchema.parse()` validates optional filters.
7. `src/services/customer-profile-service.ts` — `listProfiles()` enforces allowed read roles.
8. `src/repositories/customer-profile-repository.ts` — `listForSession()` applies the ownership-aware query scope through `buildVisibilityWhere()`.
9. `src/lib/versioning/customer-profile-contracts.ts` — `toVersionedCustomerProfile()` formats the canonical record as `v2`.
10. `src/lib/http/route-utils.ts` — `recordVersionUsage()` logs the request outcome.
11. Returns `200` with `{ profiles: [...] }`

Request: Client attempts to change rollout for `v2`

There are two different rejection points, and which one fires depends on the caller's `x-client-id`. The original version of this trace showed only the second one.

1. `src/app/api/platform/versions/[version]/rollout/route.ts:28-29` — `PATCH()` awaits `context.params` and narrows the path segment with `toApiVersionId()` (`api-context.ts:62-68`). Anything other than `v1`/`v2` becomes a 400 `BAD_REQUEST`.
2. `route.ts:30` — `buildApiContext(request, versionId)` passes the path version as `explicitVersion`, so `getRequestedVersion()` ignores `x-api-version` and `?version=` (`api-context.ts:30-34`).
3. `src/lib/auth/session.ts:19-29` — `requireSession()` reads the caller role. Missing or unknown headers produce a 401.
4. `src/services/api-version-service.ts:77-89` — `getEffectiveVersionDefinition()` overlays the stored rollout on the registry entry.
5. `src/lib/versioning/version-rollout.ts:19-34` — `assertVersionAccess()` runs **before** the body is parsed. A `CLIENT` whose client ID is not allowlisted and whose bucket is at or above the rollout percentage is rejected here with `"Version v2 is not rolled out to client <id> yet."` **Rejection point A.**
6. `route.ts:31` — `rolloutUpdateSchema.parse()` validates `percentage` (integer 0-100) and `allowlistClientIds` (at most 20 non-empty strings). The schema is `.strict()` (`customer-profile-schemas.ts:45-48`).
7. `src/services/api-version-service.ts:96` — `updateRollout()` calls `assertRole(session, ["ADMIN"])`.
8. `src/lib/auth/permissions.ts:15-19` — `assertRole()` throws `forbidden("Role CLIENT cannot perform this action.")`. **Rejection point B.** Only a client already inside the rollout reaches this point (allowlisted, or bucket below the percentage).
9. `route.ts:56-68` — `toErrorResponse()` maps the `ApiError` to JSON. `recordVersionUsage()` records the failed attempt against `apiContext?.version`. If `buildApiContext` itself threw, it records against `getDefaultVersion()` (line 57), which is `v1`, not the version in the path.
10. Returns `403` with `{ error, code: "FORBIDDEN", details: undefined }`. `details` is dropped by `JSON.stringify`, so the body has only `error` and `code`.

The two rejection points return the same status and code, so a test that asserts only `status === 403` and `code === "FORBIDDEN"` cannot tell them apart. See `docs/learning/testing-rationale.md`.

## Line-anchored trace: the shared request pipeline

All five route handlers that call `buildApiContext` (in 3 files: `grep -rn "buildApiContext(request" src/app` returns 5 lines) have the same skeleton. Here is the list handler, copied exactly from `src/app/api/platform/customer-profiles/route.ts:27-36`:

```ts
export async function GET(request: NextRequest) {
  let apiContext: Awaited<ReturnType<typeof buildApiContext>> | undefined;

  try {
    apiContext = await buildApiContext(request);
    const filters = listProfilesQuerySchema.parse({
      email: request.nextUrl.searchParams.get("email") ?? undefined,
      lifecycleState: request.nextUrl.searchParams.get("lifecycleState") ?? undefined
    });
    const profiles = await services.customerProfiles.listProfiles(apiContext.session, filters);
```

`apiContext` is declared outside the `try` so the `catch` can tell how far the request got. If `buildApiContext` threw, `apiContext` is `undefined` and the catch falls back to `getRequestedVersion(request)` (`route.ts:57`).

### Stage 1: version negotiation (`src/lib/http/api-context.ts:26-43`)

```ts
  const requestedVersion =
    explicitVersion ??
    request.headers.get("x-api-version") ??
    request.nextUrl.searchParams.get("version") ??
    getDefaultVersion().id;
```

Precedence is: path parameter (rollout route only), then the `x-api-version` header, then the `?version=` query parameter, then the registry default (`v1`). `src/hooks/use-customer-profiles.ts:42-46` sends **both** the query parameter and the header with the same value, so the header always wins. If you change one without the other while debugging, the query parameter will look ignored.

`getVersionDefinition(requestedVersion)` (`version-registry.ts:57-59`) is a plain property lookup, `versionRegistry[version as ApiVersionId]`. An unknown string like `v3` returns `undefined`, and line 39 turns that into 400 `BAD_REQUEST`. `Object.prototype` keys are different: `toString`, `constructor` and `__proto__` return truthy values and get through this check (finding F3, verified with node:test). The next call, `getEffectiveVersionDefinition(requestedVersion.id)`, then receives `undefined` as the version ID. By reading the code, that reaches Prisma `findUnique({ where: { id: undefined } })` (`version-catalog-repository.ts:45-49`), which Prisma rejects, giving a 500 instead of a 400. That last step was not run: it needs `@prisma/client`.

### Stage 2: authentication (`src/lib/auth/session.ts:19-38`)

`requireSession()` trusts four request headers. `x-user-id`, `x-user-role` and `x-client-id` are required, and the role must be one of the four `UserRole` values (`session.ts:17,25`). `x-user-email` is optional. The file's own senior note (line 31) says this is a learning adapter. Any caller can claim `ADMIN`.

Order inside `buildApiContext` (`api-context.ts:49-54`): the session comes first, so a request with a bad version **and** no headers gets 401, not 400.

### Stage 3: runtime overlay and rollout gate (`api-context.ts:51-54`)

```ts
  const version = await services.apiVersions.getEffectiveVersionDefinition(requestedVersion.id);

  // ⚠️ SENIOR NOTE: Version access must be evaluated after runtime overrides are applied or rollout toggles become non-functional.
  assertVersionAccess(session, version);
```

`getEffectiveVersionDefinition` (`api-version-service.ts:77-89`) replaces **only** `rollout`. `lifecycle`, `sunsetDate` and the other fields always come from the code registry (finding F10). Every request costs one `apiVersion.findUnique` query. Nothing caches it.

### Stage 4: validation (route-specific)

- List: `listProfilesQuerySchema` (`customer-profile-schemas.ts:40-43`). It is **not** `.strict()`, but it only ever receives the two keys the route builds, so extra query parameters are dropped silently rather than rejected.
- Create/update: `getCreateProfileSchema` / `getUpdateProfileSchema` (lines 52-58). These return strict per-version schemas.
- Rollout: `rolloutUpdateSchema` (lines 45-48).

A `ZodError` becomes 400 `VALIDATION_ERROR` with `issues` (`route-utils.ts:22-32`).

Note: `await request.json()` runs **inside** `schema.parse(...)`. Malformed JSON throws a `SyntaxError`, which is neither `ZodError` nor `ApiError`, so it falls through to the 500 branch (`route-utils.ts:46-53`). This is from reading. To see it, send `body: "{"` and expect 500, not 400.

### Stage 5: translate, call the service, translate back

`toCanonicalCreateInput` / `toCanonicalUpdateInput` turn the versioned body into canonical DTOs. The service runs. Then `toVersionedCustomerProfile` maps the canonical record back to the caller's version. This is how a profile created through v2 can be read through v1, and the reverse.

### Stage 6: response headers (`src/lib/http/api-response.ts:24-37`)

```ts
  response.headers.set("x-api-version", version.id);
  response.headers.set("x-api-lifecycle", version.lifecycle);

  if (version.lifecycle === "DEPRECATED") {
    response.headers.set("Deprecation", "true");
```

For v1 this also sets `Warning: 299 - "v1 is deprecated and will sunset on 2026-12-31"` and `Sunset: 2026-12-31`. The values come from `version-registry.ts:18-21`. Error responses get the same headers because `toErrorResponse` also goes through `jsonWithVersionHeaders`.

Standards note: `Sunset` is defined in RFC 8594 as an HTTP-date (for example `Thu, 31 Dec 2026 00:00:00 GMT`), and the current `Deprecation` header spec (RFC 9745) uses a structured date (`@<epoch-seconds>`) rather than `true`. This code emits a bare ISO date and `true`. Clients and gateways that parse these headers strictly may ignore them. This is a gap to know about, not a test failure.

### Stage 7: telemetry (`src/lib/http/route-utils.ts:56-71`)

`recordVersionUsage` writes one `ApiUsageLog` row per request. It runs on the success path and again in `catch`. `deprecationFired` is computed from the version's lifecycle, not from whether the header was actually sent. `GET /api/platform/versions` (`versions/route.ts:20-36`) never records usage.

## Failure path: telemetry write fails after a successful mutation (finding F4)

Copied from `src/app/api/platform/customer-profiles/route.ts:85-117`:

```ts
    const profile = await services.customerProfiles.createProfile(
      apiContext.session,
      canonicalInput
    );

    const response = jsonWithVersionHeaders(
      {
        profile: toVersionedCustomerProfile(apiContext.version.id, profile)
      },
      { status: 201 },
      apiContext.version
    );

    await recordVersionUsage({
      request,
      version: apiContext.version,
      session: apiContext.session,
      responseStatus: response.status
    });

    return response;
  } catch (error) {
    const fallbackVersion = apiContext?.version ?? getRequestedVersion(request);
    const response = toErrorResponse(error, fallbackVersion);

    await recordVersionUsage({
```

If `recordVersionUsage` throws at line 98 (database blip, or an FK violation; see the fresh-database scenario in `docs/learning/flow-traces.md`), the profile row and its audit row are already committed. Control jumps to `catch`, and the client receives a 500 for a create that succeeded. If the client retries, the unique `email`/`externalReference` constraint makes the retry fail too (finding F5). If the second `recordVersionUsage` in `catch` also throws, the error escapes the handler and Next.js returns its own error response. Fix direction: treat telemetry as best-effort (`try/catch` around it, or fire-and-forget to a queue), and never let it decide the HTTP status. Verified by reading only. Exercising it needs a mocked container (vitest), which needs deps.

## Request: `GET /api/platform/versions` (dashboard catalog)

1. `src/hooks/use-api-versions.ts:45-53`: `useApiVersions()` fetches with `demoAdminHeaders`.
2. `src/app/api/platform/versions/route.ts:22`: `requireSession(request)` only. There is no `buildApiContext`, no rollout gate and no role check (finding F9).
3. `src/services/api-version-service.ts:60-75`: `listVersionSummaries()` runs `listRuntimeState()` and `summarizeByVersion()` in parallel (`Promise.all`, lines 61-64), then merges registry, runtime overlay and usage counts. The output keeps registry order (`listVersions()`), not database order.
4. `versions/route.ts:26-32`: the response carries `v1`'s headers (`getDefaultVersion()`), including `Deprecation: true`, even though this endpoint is not versioned. Clients that alert on `Deprecation` will flag this endpoint too.
