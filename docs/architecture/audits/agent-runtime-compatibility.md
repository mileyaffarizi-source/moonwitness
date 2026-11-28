# AGT-001 — Agent Runtime Compatibility

**Audit date:** 2026-11-29  
**Audited main commit:** `cfda5e1d48197e50523fbcab20889bfb21eb600a`

## Verified repository runtime contract

| Contract | Current repository value | Evidence |
|---|---|---|
| Node.js exact pin | `26.13.1` | `.nvmrc` and `.node-version` |
| Node.js engine | `>=26.13.1 <27` | Root `package.json` |
| Package manager | `pnpm@12.24.0` | Root `package.json` |
| pnpm engine | `12.24.0` | Root `package.json` |
| Workspace patterns | `apps/*`, `packages/*` | `pnpm-workspace.yaml` |
| TypeScript base | Strict NodeNext / ES2022 baseline | `tsconfig.base.json` |
| CI runtime source | `.nvmrc` | Repository CI workflow |
| Frozen install | Required | `pnpm install --frozen-lockfile` in CI |

## Agent dependency state

No Agent package exists at this commit. No Mastra package, LLM provider SDK, database/memory adapter, vector-store adapter or Agent telemetry SDK is present in the root package manifest or project importer in `pnpm-lock.yaml`.

Therefore:

- The repository's Node/pnpm contract is verified.
- Compatibility of a specific Mastra version with Node 26.13.1 is **not yet verified** because no Mastra version is selected or installed.
- Provider SDK compatibility is **not applicable yet** because no provider SDK is selected.
- An Agent build, bundle, startup, health check and provider smoke test cannot be run before the app exists.
- No dependency upgrade or lockfile change is justified by this audit.

## Required compatibility gate before implementation merge

1. Pin an exact Mastra version and every provider SDK version; avoid floating ranges for runtime dependencies.
2. Confirm upstream Node engine/support declaration and peer dependency constraints.
3. Add the Agent workspace manifest and lockfile changes on a dedicated branch.
4. Run `pnpm install --frozen-lockfile` on Node 26.13.1 / pnpm 12.24.0.
5. Run typecheck, lint, unit tests and a no-credential bootstrap/health test.
6. Verify provider configuration fails closed when absent and never logs secret values.
7. Run a mocked provider contract test; use a real provider smoke test only with owner-approved credentials and spend limits.
8. Record exact dependency versions, CI runs, budgets and unresolved platform limitations.

## Explicit non-decisions

This audit does not select OpenAI, Anthropic, Google, Groq, OpenRouter or another provider; does not select model IDs; does not approve production secret storage; and does not set monetary budgets. Those decisions require workload and privacy requirements plus an owner-approved cost envelope.
