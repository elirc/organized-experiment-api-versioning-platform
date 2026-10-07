# Concepts Demonstrated

## Service layer
Where to look: `src/services/customer-profile-service.ts` — `createProfile()`, `getProfile()`, `listProfiles()`, and `updateProfile()` own business rules instead of the routes.
Also see: `src/app/api/platform/customer-profiles/route.ts` for the thin orchestration layer above it.
Risk if wrong: Business rules drift across endpoints and become impossible to review consistently.

## Repository pattern
Where to look: `src/repositories/customer-profile-repository.ts` — `listForSession()` and `findByIdForSession()` own the actual Prisma query shapes.
Also see: `src/services/customer-profile-service.ts` for how services depend on repository interfaces instead of Prisma directly.
Risk if wrong: Data access and business logic get tangled, making scoping bugs harder to spot.

## Zod validation boundary
Where to look: `src/lib/validation/customer-profile-schemas.ts` — `getCreateProfileSchema()` and `getUpdateProfileSchema()` enforce contract-specific validation.
Also see: `src/app/api/platform/customer-profiles/route.ts` where `.parse()` is called before any service logic.
Risk if wrong: Invalid payloads make it into the service layer and create inconsistent persisted data.

## Auth/session flow
Where to look: `src/lib/auth/session.ts` — `requireSession()` creates `SessionContext` from headers.
Also see: `src/lib/http/api-context.ts` where auth is composed with version negotiation.
Risk if wrong: Protected routes can accidentally become anonymous or rely on inconsistent session shapes.

## Role-based access control
Where to look: `src/lib/auth/permissions.ts` — `assertRole()` and `assertCanMutateProfile()` contain reusable permission checks.
Also see: `src/services/api-version-service.ts` where `updateRollout()` uses `assertRole(session, ["ADMIN"])`.
Risk if wrong: Clients could mutate profile data or rollout configuration they should never control.

## State transitions
Where to look: `src/services/customer-profile-service.ts` — `assertValidLifecycleTransition()` blocks archived profiles from becoming active again.
Also see: `tests/services/customer-profile-service.test.ts` for the focused test that locks the rule down.
Risk if wrong: Archived records can be resurrected and break downstream assumptions about immutable history.

## Audit logging
Where to look: `src/repositories/audit-log-repository.ts` — `record()` persists structured audit entries.
Also see: `src/services/customer-profile-service.ts` and `src/services/api-version-service.ts` for the business events that trigger audit writes.
Risk if wrong: Incident review loses the ability to answer who changed production behavior and when.

## Version registry
Where to look: `src/lib/versioning/version-registry.ts` — `versionRegistry` defines supported versions, lifecycle, default behavior, docs paths, and baseline rollout.
Also see: `scripts/generate-version-docs.ts`. Correction: the generator takes only the **output path** (`docsPath`) from the registry (`listVersions()` at line 77). The content is a hard-coded template (lines 6-74) that repeats the status and sunset date as literals, so it can drift from the registry. The committed `docs/api/*.md` already differ from what it emits.
Risk if wrong: Routes, docs, and rollout behavior drift apart.

## Backward compatibility migration layer
Where to look: `src/lib/versioning/customer-profile-contracts.ts` — `toCanonicalCreateInput()` and `toCanonicalUpdateInput()` migrate legacy and modern contracts into one canonical model.
Also see: `docs/api/v1.md` and `docs/api/v2.md` for the rendered public contract differences.
Risk if wrong: The service layer becomes polluted with version-specific branches.

## Gradual rollout
Where to look: `src/lib/versioning/version-rollout.ts` — `assertVersionAccess()` enforces allowlist and percentage gates.
Also see: `src/services/api-version-service.ts` and `src/repositories/version-catalog-repository.ts` for the operational path that updates rollout state.
Risk if wrong: Version access becomes nondeterministic or rollout changes do not affect live traffic.

## Usage telemetry
Where to look: `src/lib/http/route-utils.ts` — `recordVersionUsage()` logs the request outcome after both success and failure.
Also see: `src/repositories/usage-metric-repository.ts` for persistence and `src/services/api-version-service.ts` for summaries.
Risk if wrong: Deprecated traffic looks smaller than it really is, which makes sunset decisions dangerous.

# The concepts in this code (with real snippets)

Every snippet below is copied exactly from the file and line range given. Comments marked "Note" are commentary added in this guide, not part of the code.

## 1. Canonical model + edge translation

The service never sees `fullName` or `status`. The v1 branch of the create mapper (`src/lib/versioning/customer-profile-contracts.ts:86-99`):

```ts
  if (version === "v1") {
    const migrated = splitFullName(payload.fullName);

    // ⚠️ SENIOR NOTE: This migration is intentionally lossy; v1 cannot represent marketing preferences or the full lifecycle state machine.
    return {
      ownerUserId,
      externalReference: payload.externalReference,
      givenName: migrated.givenName,
      familyName: migrated.familyName,
      email: payload.email,
      lifecycleState: fromLegacyStatus(payload.status),
      marketingOptIn: false
    };
  }
```

Why it matters: `CustomerProfileService` (`src/services/customer-profile-service.ts`) has no `if (version ...)` anywhere. Run `grep -n "v1\|v2" src/services/customer-profile-service.ts`: it matches nothing. That is the payoff of the pattern. The price is that lossy mappings live here and must be documented. The data-loss cases this produces (single-word names, TRIAL promotion) are in `docs/architecture/domain-model.md` and were run as node:test cases.

One TypeScript subtlety: `payload` is typed `CreateV1Input | CreateV2Input`, and the function narrows on `version`, not on `payload`. TypeScript cannot connect the two. Under TypeScript's normal rules, reading a property that exists on only one member of a union (`fullName` exists only on `CreateV1Input`) is error TS2339, so I would expect `tsc` to flag line 87. This was **not verified**: there is no TypeScript install in this checkout, and `next build` would be the place it surfaces. If you add a v3, prefer a discriminated union (`{ version: "v1"; body: CreateV1Input } | ...`) so the compiler enforces the pairing.

## 2. Strict per-version schemas

From `src/lib/validation/customer-profile-schemas.ts:50-58`:

```ts
// ⚠️ SENIOR NOTE: Strict schemas are important in versioned APIs because "ignored extra fields" can hide breaking changes during migrations.

export function getCreateProfileSchema(version: ApiVersionId) {
  return version === "v1" ? createProfileV1Schema : createProfileV2Schema;
}
```

With `.strict()`, a v1 client that sends a v2 field (`marketingOptIn`) gets a 400 instead of having the field silently ignored. The ternary has a trap, though: any version that is not `"v1"` gets the v2 schema. Adding `"v3"` to `ApiVersionId` would silently validate v3 bodies with v2 rules. A `Record<ApiVersionId, Schema>` lookup would turn that into a compile error.

## 3. Deterministic rollout

From `src/lib/versioning/version-rollout.ts:19-34`:

```ts
export function assertVersionAccess(session: SessionContext, version: VersionDefinition): void {
  if (session.role === "ADMIN" || session.role === "SUPPORT" || session.role === "ANALYST") {
    return;
  }

  if (version.rollout.allowlistClientIds.includes(session.clientId)) {
    return;
  }

  // ⚠️ SENIOR NOTE: Rollout checks must be stable per client or users will see nondeterministic behavior.
  if (stableBucket(session.clientId) < version.rollout.percentage) {
    return;
  }

  throw forbidden(`Version ${version.id} is not rolled out to client ${session.clientId} yet.`);
}
```

There are three tiers: staff bypass, then allowlist, then percentage. The function applies to **every** version, including v1, whose policy is 100% (`version-registry.ts:28-31`). Lowering v1's percentage is therefore a way to force-migrate clients off v1, which is a sunset mechanism hiding in plain sight. Measured buckets and the anagram weakness are in `docs/architecture/auth-and-permissions.md`.

## 4. Static policy + runtime overlay

From `src/services/api-version-service.ts:77-89`:

```ts
  async getEffectiveVersionDefinition(versionId: ApiVersionId) {
    const runtime = await this.versionCatalogRepository.getRuntimeState(versionId);
    const definition = getVersionDefinition(versionId);

    if (!definition) {
      throw new Error(`Version ${versionId} is missing from the registry.`);
    }

    return {
      ...definition,
      rollout: runtime?.rollout ?? definition.rollout
    };
  }
```

The code registry says which versions exist and what their lifecycle is. The database says only how far each one is rolled out. Note the plain `new Error(...)` here: it is not an `ApiError`, so if it ever fired it would become a 500 (`route-utils.ts:46-53`). That is the right status for "the registry and the code disagree".

## 5. Errors as a contract

From `src/lib/http/api-errors.ts:12-23`:

```ts
export class ApiError extends Error {
  constructor(
    message: string,
    public readonly statusCode: number,
    public readonly code: string,
    public readonly details?: unknown
  ) {
    super(message);
    this.name = "ApiError";
    // ⚠️ SENIOR NOTE: Error codes become an API contract too, so changing them casually can break clients and dashboards.
  }
}
```

Services throw `ApiError`s. The single translator `toErrorResponse` turns them into `{ error, code, details }` with the matching status. The constructor uses **parameter properties** (`public readonly statusCode`). That syntax is why plain `node --experimental-strip-types` cannot load this file and you need `--experimental-transform-types`. It is a practical reason some teams ban parameter properties (TypeScript's `erasableSyntaxOnly` option exists for exactly this).

## 6. Headers as the deprecation channel

From `src/lib/http/api-response.ts:27-37`:

```ts
  if (version.lifecycle === "DEPRECATED") {
    response.headers.set("Deprecation", "true");
    response.headers.set(
      "Warning",
      `299 - "${version.id} is deprecated and will sunset on ${version.sunsetDate ?? "TBD"}"`
    );
  }

  if (version.sunsetDate) {
    response.headers.set("Sunset", version.sunsetDate);
  }
```

Because errors also go through this function, even a 403 or 500 on v1 tells the client that v1 is deprecated. That is good for observability. The header value formats are discussed in `docs/api/v1.md`.

## 7. Query-level authorization

From `src/repositories/customer-profile-repository.ts:41-49`:

```ts
function buildVisibilityWhere(session: SessionContext): Prisma.CustomerProfileWhereInput {
  if (session.role === "ADMIN" || session.role === "SUPPORT" || session.role === "ANALYST") {
    return {};
  }

  // Client-owned scoping lives here so every query path shares the same isolation rule.
  // ⚠️ SENIOR NOTE: If this filter moves out of the repository, one forgotten query can become a cross-account data leak.
  return { ownerUserId: session.userId };
}
```

It is used by `listForSession` (line 84) and `findByIdForSession` (line 103), but **not** by `update` (lines 118-127). See the gap list in `docs/architecture/auth-and-permissions.md`.

## 8. Dependency injection without a framework

From `src/lib/server/container.ts:24-31`:

```ts
export const services = {
  customerProfiles: new CustomerProfileService(customerProfileRepository, auditLogRepository),
  apiVersions: new ApiVersionService(
    versionCatalogRepository,
    usageMetricRepository,
    auditLogRepository
  )
};
```

It is a module-level singleton. Tests swap it in two ways: by constructing services with fakes (`tests/services/customer-profile-service.test.ts:40-43`), or by `vi.mock`-ing this whole module (`tests/routes/version-rollout-route.test.ts:8-16`). The second way is what hid the gap described in `docs/learning/testing-rationale.md`.

## Concept check

- **Goal:** for each of the 8 concepts above, name the one test (if any) that would fail if the concept were removed. **Check:** concept 2 has the validation test. Concept 5 is covered because both service tests assert on `code`/`statusCode`. Concept 7 is covered only through the fake's copy of the rule, not the Prisma code. Concept 3 is covered **by accident**: the route test's 403 actually comes from `assertVersionAccess`. Concept 8 is used rather than tested (`vi.mock`). Concepts 1, 4 and 6 have no committed test. `jsonWithVersionHeaders` runs inside the route test, but no header is asserted. The node:test checks in `docs/learning/testing-rationale.md` cover parts of 1, 3 and 4 outside the repo.
