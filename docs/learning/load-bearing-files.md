# Load-Bearing Files

## src/lib/http/api-context.ts
- What it does: Builds the authenticated, version-aware request context for every protected route.
- What calls it: `src/app/api/platform/customer-profiles/route.ts`, `src/app/api/platform/customer-profiles/[profileId]/route.ts`, and `src/app/api/platform/versions/[version]/rollout/route.ts`.
- What it calls: `src/lib/auth/session.ts`, `src/services/api-version-service.ts`, and `src/lib/versioning/version-rollout.ts`.
- What would break or become insecure if this file were wrong: Routes could skip auth, ignore rollout controls, or resolve the wrong version.
- What a junior engineer would likely miswrite here: Applying rollout checks before loading runtime overrides.

## src/lib/versioning/customer-profile-contracts.ts
- What it does: Converts `v1` and `v2` payloads to canonical DTOs and back into version-specific responses.
- What calls it: Both profile route files under `src/app/api/platform/customer-profiles/**`.
- What it calls: `src/types/domain.ts`.
- What would break or become insecure if this file were wrong: Older clients could stop working, or the service layer could start depending on public-contract quirks.
- What a junior engineer would likely miswrite here: Mixing public API field names directly into service-layer types.

## src/services/customer-profile-service.ts
- What it does: Owns profile business rules, mutation permissions, and invalid lifecycle transitions.
- What calls it: `src/app/api/platform/customer-profiles/route.ts` and `src/app/api/platform/customer-profiles/[profileId]/route.ts`.
- What it calls: `src/lib/auth/permissions.ts`, `src/repositories/customer-profile-repository.ts`, and `src/repositories/audit-log-repository.ts`.
- What would break or become insecure if this file were wrong: Unauthorized profile changes, invalid archived-state transitions, or missing audit trails.
- What a junior engineer would likely miswrite here: Enforcing lifecycle rules only on one route instead of all mutation entry points.

## src/repositories/customer-profile-repository.ts
- What it does: Reads and writes customer profiles, including ownership-aware visibility filters.
- What calls it: `src/services/customer-profile-service.ts`.
- What it calls: `src/lib/db/prisma.ts`.
- What would break or become insecure if this file were wrong: A missing visibility filter would cause a cross-account data leak.
- What a junior engineer would likely miswrite here: Fetching by id and filtering in memory afterwards.

## src/services/api-version-service.ts
- What it does: Lists version summaries, applies runtime rollout overrides, updates rollout state, and records usage.
- What calls it: `src/app/api/platform/versions/route.ts`, `src/app/api/platform/versions/[version]/rollout/route.ts`, and `src/lib/http/api-context.ts`.
- What it calls: `src/repositories/version-catalog-repository.ts`, `src/repositories/usage-metric-repository.ts`, and `src/repositories/audit-log-repository.ts`.
- What would break or become insecure if this file were wrong: Rollout changes would not affect traffic correctly, or operational changes would go unaudited.
- What a junior engineer would likely miswrite here: Returning only database state and forgetting the registry-backed metadata.

## src/lib/validation/customer-profile-schemas.ts
- What it does: Defines the version-aware Zod validation boundary.
- What calls it: The profile routes and the rollout route.
- What it calls: `zod`.
- What would break or become insecure if this file were wrong: Invalid or future-only fields could bypass contract checks and corrupt downstream assumptions.
- What a junior engineer would likely miswrite here: Sharing one permissive schema between `v1` and `v2`.

## src/app/api/platform/customer-profiles/route.ts
- What it does: Orchestrates list and create requests for customer profiles.
- What calls it: Browser hooks in `src/hooks/use-customer-profiles.ts` and external clients.
- What it calls: `src/lib/http/api-context.ts`, `src/lib/validation/customer-profile-schemas.ts`, `src/lib/versioning/customer-profile-contracts.ts`, `src/services/customer-profile-service.ts`, and `src/lib/http/route-utils.ts`.
- What would break or become insecure if this file were wrong: Requests could skip validation, bypass migration, or miss telemetry/deprecation headers.
- What a junior engineer would likely miswrite here: Pushing business rules down into the handler.

## src/app/api/platform/versions/[version]/rollout/route.ts
- What it does: Exposes an admin-only operational endpoint for rollout control.
- What calls it: `src/components/version-dashboard.tsx` via `src/hooks/use-api-versions.ts`.
- What it calls: `src/lib/http/api-context.ts`, `src/lib/validation/customer-profile-schemas.ts`, `src/services/api-version-service.ts`, and `src/lib/http/route-utils.ts`.
- What would break or become insecure if this file were wrong: Non-admin callers could change live rollout state or invalid rollout configs could be persisted.
- What a junior engineer would likely miswrite here: Assuming the path segment `v2` is enough validation for the target version.

## Line anchors for the files above

| File | Load-bearing lines | What exactly carries the load |
| --- | --- | --- |
| `src/lib/http/api-context.ts` | 30-34, 49-54 | Version precedence; the order session → version → runtime overlay → rollout gate |
| `src/lib/versioning/customer-profile-contracts.ts` | 64-79, 86-99, 116-124 | Name split, lifecycle down/up-mapping, v1 defaults |
| `src/services/customer-profile-service.ts` | 23-35, 90-95, 103 | Transition rule, check-then-write order, audit field list |
| `src/repositories/customer-profile-repository.ts` | 41-49, 84, 103 | Visibility filter and its two call sites (not used by `update`, 118-127) |
| `src/services/api-version-service.ts` | 85-88, 96, 101-110 | Runtime overlay (rollout only), ADMIN gate, rollout audit |
| `src/lib/validation/customer-profile-schemas.ts` | 18-38, 45-48, 52-58 | `.strict()` on every body schema; v1-or-else-v2 selector |
| `src/app/api/platform/customer-profiles/route.ts` | 75-84, 98-117 | Parse → translate ordering; success-path telemetry inside `try` (finding F4) |
| `src/app/api/platform/versions/[version]/rollout/route.ts` | 29-31, 57 | Path narrowing; context before body; fallback version for telemetry is the default, not the path |

## Load-bearing files that are easy to overlook

### src/lib/http/route-utils.ts (71 lines)
- What it does: it is the only translator from thrown errors to HTTP (`toErrorResponse`, 21-54), and the only telemetry writer (`recordVersionUsage`, 56-71).
- Why it is load-bearing: every status code a client sees, apart from the 200/201 success responses, is decided here. Anything that is not a `ZodError` or an `ApiError` becomes a 500. That includes Prisma constraint errors and malformed JSON (`SyntaxError`).
- What would break: change the `code` strings and every client or dashboard that switches on `code` breaks (see the senior note at `api-errors.ts:21`). Let `recordVersionUsage` throw and successful writes are reported as failures (F4).
- Junior miswrite: adding a new error class and forgetting a branch here. It would silently map to 500.

### src/lib/versioning/version-registry.ts (69 lines)
- What it does: it holds the static policy for both versions (14-49) and the default-version resolution (61-69).
- Why it is load-bearing: flipping `isDefault` changes the contract for every client that sends no version. `getDefaultVersion` throws a plain `Error` if no version is default (line 65), and it is called on error paths: the `catch` blocks at `versions/route.ts:34` and `rollout/route.ts:57`, plus the `version ?? getDefaultVersion()` fallbacks in `route-utils.ts:30,42,52`. A misconfigured registry therefore breaks even the error responses.
- Verified quirk: `getVersionDefinition` (57-59) returns prototype members for keys like `toString` (node:test case 6).

### src/lib/http/demo-session.ts (13 lines)
- What it does: it defines the only identities the UI ever uses.
- Why it is load-bearing for learning: `x-client-id: legacy-mobile-app` (line 4) has rollout bucket 72. That single value decides whether the dashboard's v2 panel works at the 40% baseline. It doesn't. These IDs must also exist as `User` rows, or telemetry FKs fail (`prisma/schema.prisma:80`).

### tests/fakes/fake-repositories.ts (138 lines)
- What it does: in-memory implementations of all four repository interfaces.
- Why it is load-bearing: the service tests verify the **fake's** visibility rule (`applyVisibility`, 21-30), not the Prisma one. If the two drift apart, the tests keep passing. Two of the four fakes are never used by any test.

## Files that are *not* load-bearing (safe first edits)

- `src/app/page.tsx`, `src/app/layout.tsx`, `src/app/globals.css`, `tailwind.config.ts`, `postcss.config.js`: presentation only.
- `src/components/providers.tsx`: one `QueryClient` with `staleTime: 30_000`.
- `src/lib/db/prisma.ts`: the standard global-singleton pattern for Next dev hot reloads (lines 8-16). The client is cached only outside production, which is the usual approach.

## Exercise

- **Goal:** rank the 12 load-bearing files by "blast radius if subtly wrong" and justify the top 3 with a line number each. **Check:** a defensible top 3 includes `api-context.ts` (line 54: drop it and rollout is gone for every route), `customer-profile-repository.ts` (line 48: drop it and every client sees every profile) and `route-utils.ts` (line 46: every unexpected error becomes 500, including the telemetry failures that F4 converts from success). If your list differs, the justification matters more than the order.
