# Architecture Overview

This project is a production-style learning app for evolving a public REST API over time without freezing the system in place. Requests enter through Next.js route handlers like `src/app/api/platform/customer-profiles/route.ts`, move through shared request context in `src/lib/http/api-context.ts`, hit validation in `src/lib/validation/customer-profile-schemas.ts`, then flow into services such as `src/services/customer-profile-service.ts` and repositories such as `src/repositories/customer-profile-repository.ts`.

Top-level folder map:
- `src/app` contains the HTTP surface and UI entry points. The versioned API lives under `src/app/api/platform/**`, while the dashboard shell starts in `src/app/page.tsx`.
- `src/lib` contains cross-cutting boundaries. Auth lives in `src/lib/auth/session.ts` and `src/lib/auth/permissions.ts`; request setup lives in `src/lib/http/api-context.ts`; version metadata and rollout logic live in `src/lib/versioning/version-registry.ts` and `src/lib/versioning/version-rollout.ts`.
- `src/services` contains business logic. `src/services/customer-profile-service.ts` owns profile rules like invalid lifecycle transitions, and `src/services/api-version-service.ts` owns rollout updates and usage summaries.
- `src/repositories` contains database access. `src/repositories/customer-profile-repository.ts` scopes profile reads by owner, `src/repositories/version-catalog-repository.ts` persists rollout overrides, and `src/repositories/usage-metric-repository.ts` records per-version usage.
- `prisma` contains the relational model in `prisma/schema.prisma`.
- `docs` contains architecture and learning guides that point back to concrete code paths such as `docs/architecture/request-lifecycle.md` and `docs/learning/flow-traces.md`.
- `tests` contains focused examples of the system boundaries: route auth in `tests/routes/version-rollout-route.test.ts`, validation in `tests/validation/customer-profile-schemas.test.ts`, and service-layer invariants in `tests/services/customer-profile-service.test.ts`.

The central architectural idea is that the canonical domain model stays version-agnostic. `src/lib/versioning/customer-profile-contracts.ts` translates `v1` and `v2` payloads at the HTTP edge, so `CustomerProfileService` only sees canonical fields such as `givenName`, `familyName`, `lifecycleState`, and `marketingOptIn`.

## About this documentation set (read first)

**Expansion cap.** These guides were refined and expanded to roughly 3x their original size, not the 5-7x that was the target for thin docs. The codebase is 37 tracked source, script, schema and test files totalling 2,502 lines (`git ls-files 'src/*' 'tests/*' scripts prisma | xargs wc -l`). Of those, 1,635 lines are server-side TypeScript (`src/lib`, `src/services`, `src/repositories`, `src/app/api`, `src/types`). The guides went from 5,398 to about 16,000 words (`wc -w` over all tracked `.md` files). Every path, function and line number below was checked against the files; going further would mean repeating the same 30 functions in different words, which is padding.

**What changed in this pass.**
- Every claim was re-checked against the code. Wrong claims were fixed in place. The most important one: the 403 in `tests/routes/version-rollout-route.test.ts` comes from the rollout gate, not from the ADMIN role check (see `docs/learning/testing-rationale.md`).
- `file:line` anchors were added to the traces. Line numbers refer to the files as committed. If you edit a file, its anchors will drift.
- Verified senior findings, debugging scenarios and a junior-to-senior exercise ladder (Goal plus **Check**) were added.
- What was actually executed is listed in the verification log below. Anything not in that log was verified only by reading the code.

### Documentation map

| Doc | Use it for |
| --- | --- |
| `docs/architecture/README.md` (this file) | Orientation, file inventory, verification log, findings index |
| `docs/architecture/request-lifecycle.md` | Line-anchored request traces, including error and telemetry paths |
| `docs/architecture/auth-and-permissions.md` | Session headers, role matrix, rollout gate and the order the checks run in |
| `docs/architecture/domain-model.md` | Prisma schema vs. runtime usage, lifecycle mapping between versions |
| `docs/api/v1.md`, `docs/api/v2.md` | Public contract per version. **Note:** `npm run docs:versions` overwrites both files (see each file) |
| `docs/learning/guided-reading-path.md` | Reading order, then the Goal + **Check** exercise ladder |
| `docs/learning/flow-traces.md` | UI-to-database traces and debugging scenarios (symptom, where to look, cause) |
| `docs/learning/concepts-demonstrated.md` | Each concept explained from real code snippets |
| `docs/learning/load-bearing-files.md` | The files that would hurt most if they were wrong, with line anchors |
| `docs/learning/testing-rationale.md` | What each of the 4 tests really proves, plus the node:test checks run for these docs |
| `docs/learning/build-journal.md` | Design decisions and PR slices |

### File inventory (server side)

| Layer | File | Lines | Key symbols |
| --- | --- | --- | --- |
| HTTP routes | `src/app/api/platform/customer-profiles/route.ts` | 119 | `GET` (27-69), `POST` (71-119) |
| HTTP routes | `src/app/api/platform/customer-profiles/[profileId]/route.ts` | 115 | `GET` (24-64), `PATCH` (66-115) |
| HTTP routes | `src/app/api/platform/versions/route.ts` | 36 | `GET` (20-36) |
| HTTP routes | `src/app/api/platform/versions/[version]/rollout/route.ts` | 69 | `PATCH` (21-69) |
| Request plumbing | `src/lib/http/api-context.ts` | 68 | `getRequestedVersion` (26-43), `buildApiContext` (45-60), `toApiVersionId` (62-68) |
| Request plumbing | `src/lib/http/route-utils.ts` | 71 | `toErrorResponse` (21-54), `recordVersionUsage` (56-71) |
| Request plumbing | `src/lib/http/api-response.ts` | 40 | `jsonWithVersionHeaders` (16-40) |
| Request plumbing | `src/lib/http/api-errors.ts` | 40 | `ApiError` (12-23), helpers (27-40) |
| Auth | `src/lib/auth/session.ts` | 38 | `requireSession` (19-38) |
| Auth | `src/lib/auth/permissions.ts` | 50 | `assertRole` (15-19), `canViewProfile` (21-28), `assertCanViewProfile` (30-37, never called), `assertCanMutateProfile` (39-50) |
| Versioning | `src/lib/versioning/version-registry.ts` | 69 | `versionRegistry` (14-49), `getVersionDefinition` (57-59), `getDefaultVersion` (61-69) |
| Versioning | `src/lib/versioning/version-rollout.ts` | 34 | `stableBucket` (15-17), `assertVersionAccess` (19-34) |
| Versioning | `src/lib/versioning/customer-profile-contracts.ts` | 163 | `splitFullName` (64-71), `toCanonicalCreateInput` (81-110), `toCanonicalUpdateInput` (112-134), `toVersionedCustomerProfile` (136-163) |
| Validation | `src/lib/validation/customer-profile-schemas.ts` | 58 | v1/v2 schemas (18-38), `rolloutUpdateSchema` (45-48) |
| Services | `src/services/customer-profile-service.ts` | 109 | `assertValidLifecycleTransition` (23-35), `updateProfile` (85-108) |
| Services | `src/services/api-version-service.ts` | 118 | `getEffectiveVersionDefinition` (77-89), `updateRollout` (91-113) |
| Repositories | `src/repositories/*.ts` | 37 + 128 + 53 + 92 | `buildVisibilityWhere` (customer-profile-repository.ts:41-49) |
| Wiring | `src/lib/server/container.ts` | 31 | `services` singleton (24-31) |
| Data | `prisma/schema.prisma` | 93 | 5 models, 3 enums |

There is no seed script, no `prisma/migrations/` folder, no `.env.example`, and no `README.md` at the repo root (`git ls-files` lists none of them). A fresh database therefore has no `User` rows. That matters: see "fresh database returns 500 for everything" in `docs/learning/flow-traces.md`.

### Verification log (what was actually run)

No `node_modules` exists, so `npm test` (vitest), `next dev` and anything that imports `zod`, `next/server` or `@prisma/client` was **not run: needs deps**. The checks below ran on plain Node 22.16:

1. **Rollout bucket arithmetic.** I ran `node -e` with the same reducer as `stableBucket` (`version-rollout.ts:15-17`). Results: `legacy-mobile-app` → 72, `beta-client` → 96, `internal-admin` → 27, `ppa-elibom-ycagel` (an anagram) → 72.
2. **node:test suite over the dependency-free modules.** I copied `src/types/domain.ts`, `api-errors.ts`, `permissions.ts`, `version-registry.ts`, `version-rollout.ts`, `customer-profile-contracts.ts`, `customer-profile-service.ts` and `tests/fakes/fake-repositories.ts` to a scratch folder. The only change was rewriting `@/` imports to relative `.ts` paths. Then I wrote 17 `node:test` cases, including ports of the 2 vitest service tests. `node --experimental-transform-types --test` → **17 pass, 0 fail**. Plain `--experimental-strip-types` fails at load with `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX` ("TypeScript parameter property is not supported in strip-only mode"), because `ApiError` and both services use constructor parameter properties.
3. **Service-level rollout check.** Same method, with `src/services/api-version-service.ts` and the unused in-memory version/usage fakes added. `node --experimental-transform-types --test rollout-service.test.ts` → **2 pass, 0 fail**. It confirms that `assertRole(session, ["ADMIN"])` rejects a CLIENT when called directly, which is the check the committed route test never reaches.
4. **Version-doc generator.** I ran `scripts/generate-version-docs.ts` from the same scratch copy with its import rewritten, writing to the scratch folder only. Its output differs from the committed `docs/api/v1.md` and `docs/api/v2.md` (see those files).

### Verified findings index

| # | Finding | Evidence | How verified |
| --- | --- | --- | --- |
| F1 | The rollout-route test's 403 is produced by the rollout gate before the body is parsed or `updateRollout` is called. `updateRollout` is a `vi.fn()` mock, so the real `assertRole(session, ["ADMIN"])` never runs in that test | `tests/routes/version-rollout-route.test.ts:5,11-12,47-49`; `api-context.ts:54`; `version-rollout.ts:29-33`; `api-version-service.ts:96` | node:test (bucket 72 ≥ 40 → FORBIDDEN "not rolled out") + reading |
| F2 | The dashboard's `v2` profile panel fails for the demo client until rollout goes above 72% or the client is allowlisted | `demo-session.ts:4`, `version-registry.ts:44-47`, `version-dashboard.tsx:106-112,144-148` | node:test |
| F3 | `getVersionDefinition()` returns non-version values for `Object.prototype` keys (`toString`, `constructor`, `__proto__`), so `?version=toString` is not rejected with 400 | `version-registry.ts:57-59`, `api-context.ts:36-40` | node:test; downstream 500 by reading only |
| F4 | If telemetry fails after a successful write, the handler's own `catch` turns that success into an error response. A second telemetry failure inside `catch` escapes the handler | `customer-profiles/route.ts:85-117` (the same shape appears in all 5 handlers that record telemetry, across 3 route files) | reading only |
| F5 | Unique-constraint violations (`email`, `externalReference`) and FK violations surface as 500 `INTERNAL_SERVER_ERROR`. The `conflict()` helper is only used for lifecycle | `schema.prisma:60,63`; `route-utils.ts:46-53`; `customer-profile-service.ts:33` | reading only |
| F6 | v1 round-trips are not idempotent. Writing back the `status` you just read promotes `TRIAL` to `ACTIVE`, and gets 409 on an `ARCHIVED` profile | `customer-profile-contracts.ts:73-79` | node:test |
| F7 | `changedFields` in the update audit always lists every mapper key, including keys whose value is `undefined` | `customer-profile-contracts.ts:119-124,127-133`; `customer-profile-service.ts:103` | node:test |
| F8 | "Archived is immutable" holds only for `lifecycleState`. Email and name changes on an ARCHIVED profile succeed | `customer-profile-service.ts:27-34` | node:test |
| F9 | `GET /api/platform/versions` accepts any valid session, including `CLIENT`, and returns other clients' allowlisted IDs | `versions/route.ts:22-24`; `version-dashboard.tsx:94` | reading only |
| F10 | The `ApiVersion` table's `lifecycle`, `isDefault`, `deprecationDate`, `sunsetDate` and `docsPath` columns are written on upsert-create but never read back. Lifecycle always comes from the code registry | `schema.prisma:43-55`; `version-catalog-repository.ts:28-62,66-82`; `api-version-service.ts:85-88` | reading only |
| F11 | `stableBucket` is a character-code sum, so anagram client IDs share a bucket | `version-rollout.ts:15-17` | node:test |
| F12 | `assertCanViewProfile` is dead code. Read isolation relies only on `buildVisibilityWhere` | `permissions.ts:30-37`; grep shows no call site | grep |

Details, exercises and fixes live in the docs listed in the map.
