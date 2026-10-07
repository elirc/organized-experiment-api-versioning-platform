# Domain Model

```mermaid
erDiagram
  User ||--o{ CustomerProfile : owns
  User ||--o{ AuditLog : authors
  User ||--o{ ApiUsageLog : triggers
  ApiVersion ||--o{ ApiUsageLog : records

  User {
    string id
    string email
    string name
    UserRole role
    string clientId
  }

  CustomerProfile {
    string id
    string ownerUserId
    string externalReference
    string givenName
    string familyName
    string email
    ProfileLifecycleState lifecycleState
    boolean marketingOptIn
  }

  ApiVersion {
    string id
    VersionLifecycle lifecycle
    boolean isDefault
    int rolloutPercentage
    json allowlistJson
  }

  ApiUsageLog {
    string id
    string versionId
    string actorUserId
    string route
    string method
    int statusCode
  }

  AuditLog {
    string id
    string actorUserId
    string action
    string entityType
    string entityId
  }
```

Entities:
- `User`
  Schema/model: `prisma/schema.prisma` in the `model User` block.
  Primary service owner: `src/services/api-version-service.ts` for operational actions and `src/services/customer-profile-service.ts` for ownership-sensitive profile flows.
- `CustomerProfile`
  Schema/model: `prisma/schema.prisma` in the `model CustomerProfile` block.
  Primary service owner: `src/services/customer-profile-service.ts`.
- `ApiVersion`
  Schema/model: `prisma/schema.prisma` in the `model ApiVersion` block.
  Primary service owner: `src/services/api-version-service.ts`.
- `ApiUsageLog`
  Schema/model: `prisma/schema.prisma` in the `model ApiUsageLog` block.
  Primary service owner: `src/services/api-version-service.ts`, which calls `recordUsage()`.
- `AuditLog`
  Schema/model: `prisma/schema.prisma` in the `model AuditLog` block.
  Primary service owner: both `src/services/customer-profile-service.ts` and `src/services/api-version-service.ts` write through `src/repositories/audit-log-repository.ts`.

Contract note:
- `CustomerProfile` is the canonical storage model. `src/lib/versioning/customer-profile-contracts.ts` derives the `v1` and `v2` API contracts from it rather than storing version-specific tables.

The ER diagram above shows a subset of the columns. The full schema is `prisma/schema.prisma` (93 lines, 5 models, 3 enums). The sections below were checked line by line against it.

## Three type systems, one model

The same concepts are declared three times. Keeping them in sync is manual work:

| Concept | Prisma (`schema.prisma`) | TS domain (`src/types/domain.ts`) | Zod (`customer-profile-schemas.ts`) |
| --- | --- | --- | --- |
| Roles | `enum UserRole` (10-15) | `UserRole` (1) | `validRoles` set in `session.ts:17` (not Zod) |
| Version lifecycle | `enum VersionLifecycle` (17-21) | `VersionLifecycle` (3) | none |
| Profile lifecycle | `enum ProfileLifecycleState` (23-28) | `ProfileLifecycleState` (4) | `lifecycleStateSchema` (16) |
| Version IDs | `ApiVersion.id String` (44), unconstrained | `ApiVersionId = "v1" \| "v2"` (2) | `toApiVersionId` in `api-context.ts:62-68` (not Zod) |

`ApiVersion.id` is a free-form string in the database, but the code accepts only `"v1" | "v2"`. Rows like `"v3"` could exist in the table and would simply never be read, because `listVersionSummaries` iterates the **code** registry (`api-version-service.ts:69`).

## `CustomerProfile`: what the database enforces

```prisma
model CustomerProfile {
  id                 String               @id @default(cuid())
  ownerUserId        String
  externalReference  String               @unique
  givenName          String
  familyName         String
  email              String               @unique
```

(`prisma/schema.prisma:57-63`.)

- `email` and `externalReference` are **globally** unique, not unique per owner. Two different clients cannot store the same customer email. In a multi-tenant future this becomes a cross-tenant existence oracle: a create fails if *someone else* has that email.
- When the uniqueness check fails, Prisma throws a known request error (code P2002 in Prisma's documented error codes). It is neither an `ApiError` nor a `ZodError`, so `toErrorResponse` returns 500 `INTERNAL_SERVER_ERROR` (`route-utils.ts:46-53`) rather than a 409 (finding F5). The `conflict()` helper exists (`api-errors.ts:39-40`), but its only call site is the lifecycle rule (`customer-profile-service.ts:33`). Verified by reading. Not run: needs Postgres + `@prisma/client`.
- `ownerUserId` is a foreign key to `User` (line 66). There is no seed script and no `User` creation endpoint, so on a fresh database **every** create fails the FK check and returns 500. See the debugging scenario in `docs/learning/flow-traces.md`.

## Lifecycle states across versions

The canonical state machine has four states. v1 can express only two. The mapping, copied from `src/lib/versioning/customer-profile-contracts.ts:73-79`:

```ts
function toLegacyStatus(state: ProfileLifecycleState): "active" | "inactive" {
  return state === "ACTIVE" || state === "TRIAL" ? "active" : "inactive";
}

function fromLegacyStatus(status: "active" | "inactive"): ProfileLifecycleState {
  return status === "active" ? "ACTIVE" : "SUSPENDED";
}
```

| Canonical state | v1 reads as | v1 writes that value back as | Round-trip safe? |
| --- | --- | --- | --- |
| `TRIAL` | `active` | `ACTIVE` | **No.** A trial is silently promoted |
| `ACTIVE` | `active` | `ACTIVE` | yes |
| `SUSPENDED` | `inactive` | `SUSPENDED` | yes |
| `ARCHIVED` | `inactive` | `SUSPENDED` | **No.** Gets 409 CONFLICT (`customer-profile-service.ts:32-34`) |

Both "No" rows were run as node:test cases (finding F6). A v1 client that does the common "GET, change the email, PUT everything back" pattern sends `status`. Because the v1 update schema is `.partial()`, it is allowed to send it. That client will promote trials or hit 409 on archived records. Mitigations: have v1 PATCH ignore `status` when it equals `toLegacyStatus(existing.lifecycleState)`, or document that v1 clients must omit `status` unless they mean to change it.

The only transition rule in the service is "leaving ARCHIVED is forbidden" (`customer-profile-service.ts:27-34`). Every other move is allowed, including `SUSPENDED → TRIAL`. And because the rule fires only when `lifecycleState` changes, the other fields of an ARCHIVED profile stay editable (finding F8, run as a node:test case).

## `ApiVersion`: half of this table is never read (F10)

```prisma
model ApiVersion {
  id                String         @id
  lifecycle         VersionLifecycle
  isDefault         Boolean        @default(false)
  deprecationDate   DateTime?
  sunsetDate        DateTime?
  rolloutPercentage Int            @default(100)
  allowlistJson     Json?
  docsPath          String
```

(`prisma/schema.prisma:43-51`.)

- **Read:** `rolloutPercentage` and `allowlistJson` only (`version-catalog-repository.ts:38-39`, `57-58`).
- **Written on first upsert:** `lifecycle`, `isDefault: false`, `docsPath`, both copied from the registry (`version-catalog-repository.ts:70-77`). `deprecationDate` and `sunsetDate` are never written.
- Practical consequence: editing `lifecycle` or `sunsetDate` in the database changes nothing at runtime. Response headers come from `versionRegistry` (`version-registry.ts:14-49`). A reader who sees these columns will assume the database is authoritative for deprecation. It is not.
- `allowlistJson` is `Json?`. The repository accepts any JSON array (`Array.isArray(...)` at lines 39, 59, 88) without checking that the elements are strings. A hand-edited row like `[1, null]` would flow into `allowlistClientIds.includes(session.clientId)` (`version-rollout.ts:24`). That does not crash, but it is not validated either. Writes through the API are safe because `rolloutUpdateSchema` validates them first (`customer-profile-schemas.ts:47`).
- When there is no row, `getRuntimeState` returns `null` and the registry's baseline rollout applies (`api-version-service.ts:87`). That is v2 at 40% with allowlist `["beta-client", "internal-admin"]`.

## `ApiUsageLog` and `AuditLog`

- `ApiUsageLog.actorUserId` is optional, but when present it is an FK to `User` (`schema.prisma:74,80`). Telemetry for a header-authenticated user who has no `User` row therefore fails at the database. Because telemetry failures are not caught (see F4 in `docs/architecture/request-lifecycle.md`), this breaks the request itself.
- `AuditLog.metadata` is `Json`, and nothing constrains its contents. The two writers store `{ lifecycleState, ownerUserId }` on create, `{ changedFields }` on update, and `{ percentage, allowlistClientIds }` on rollout (`customer-profile-service.ts:76-79,102-104`; `api-version-service.ts:106-109`). Update audits record field **names only**, with no before/after values, so they can answer "who touched it" but not "what was it before". And `changedFields` over-reports (F7): it is `Object.keys(input)`, and the mappers always emit every key (4 for v1, 5 for v2) even when the value is `undefined`. Verified with node:test: a v1 email-only PATCH audits `["givenName","familyName","email","lifecycleState"]`.
- Neither table has an index beyond its primary key, while `summarizeByVersion` does a `groupBy` over all of `ApiUsageLog` on every dashboard load (`usage-metric-repository.ts:40-52`). That is fine for a demo but becomes a full table scan per page view once traffic is real.

## Exercises

- **Goal (junior):** list every column of `CustomerProfile` that v1 cannot express. **Check:** you should name `marketingOptIn` (forced `false` on v1 create at `customer-profile-contracts.ts:97`, and left unchanged on v1 update because `toCanonicalUpdateInput` omits it) and the TRIAL/ACTIVE and SUSPENDED/ARCHIVED distinctions.
- **Goal (mid):** make a duplicate email return 409. **Check:** add a branch in `toErrorResponse` for Prisma's unique-violation error that maps to `conflict(...)`, and assert a 409 status with code `CONFLICT`. Not run: needs deps.
- **Goal (senior):** decide whether `ApiVersion.lifecycle`/`sunsetDate` should become authoritative or be dropped. **Check:** whichever you choose, `getEffectiveVersionDefinition` (`api-version-service.ts:77-89`) and `jsonWithVersionHeaders` must agree with the dashboard's `Sunset:` line (`version-dashboard.tsx:95`). Write down where the single source of truth lives.
