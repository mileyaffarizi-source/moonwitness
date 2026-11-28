# AGT-001 — Agent Runtime and Requirements Audit

**Audit date:** 2026-11-29  
**Audited branch:** `main`  
**Audited commit:** `cfda5e1d48197e50523fbcab20889bfb21eb600a`  
**Task:** `AGT-001` — Audit Agent runtime and requirements  
**Result:** Repository-side audit complete; Agent runtime is not materialized.

## Executive finding

MoonWitness has an approved Agent architecture, but no executable Agent application exists in the audited repository state. The repository contains no `apps/agent/` directory, no Agent package, no TypeScript/JavaScript application source, and no Mastra dependency. The current root package is a private workspace foundation with validation scripts only.

This is a useful and intentional boundary: `apps/agent` must be created as a bounded executable slice, not inferred from its blueprint or represented by an empty placeholder.

## Observed repository evidence

| Area | Observed state at audited commit |
|---|---|
| Application path | `apps/agent/` is absent |
| Agent source | No Agent TypeScript/JavaScript source files found |
| Mastra | No Mastra package declaration in the root manifest or lockfile importer |
| Provider SDKs | No model-provider SDK is declared for an Agent runtime |
| Agent manifests/tools/workflows | No executable registry or manifest files found |
| API capability client | Not implemented in an Agent package |
| Memory/evaluation/observability | Specified by blueprint; no Agent implementation found |
| Runtime | Node.js 26.13.1, engine `>=26.13.1 <27` |
| Package manager | pnpm 12.24.0 |
| Workspace | `apps/*` and `packages/*`; no app/package runtime is currently present |
| Shared TS baseline | `tsconfig.base.json` exists, but there is no Agent tsconfig or Agent build |
| Root scripts | Repository lint, add-on lint, workflow lint, format, type-policy, repo/task checks and Node tests |
| Dependencies | Root importer declares the pinned pnpm package manager; no application runtime dependencies are declared |

## Architecture boundaries to preserve

The Agent blueprint establishes three distinct authorities:

- **Agent:** model orchestration, context assembly, tool/workflow registry, evaluation, memory, checkpoints and run history.
- **API:** identity authority, policy evaluation, domain rules, record access, business writes, transactions and audit.
- **DX:** developer workbench and local orchestration/control plane.

Agent tools must call approved API capabilities. Agent must not receive business database credentials, direct Odoo access, raw ORM handles, arbitrary shell access, Docker socket access, host credentials, RADIUS shared secrets or ACS device credentials. Remote host actions must be authorized by API and executed through Astronauts; protocol actions remain behind approved API/OSS/ISP boundaries and Arsy.

## Provider, budget and environment findings

| Question | Finding |
|---|---|
| Primary model provider | Not selected / not configured |
| Fallback provider | Not selected / not configured |
| Model IDs | Not selected |
| Provider credentials | No Agent secret integration or provider credential reference found; secret values were not inspected |
| Model routing/privacy policy | Blueprint requirement only; not implemented |
| Token and monetary budgets | Not configured; numeric budgets must not be invented |
| Per-run/per-user concurrency | Not configured |
| Retry/timeout policy | Defined as a blueprint requirement, not implemented |
| Memory backend and retention | Not selected / not configured |
| Evaluation dataset/scorers | Not present in an Agent package |
| Local agent executable/provider inventory | Not observable through repository access; requires the target workstation |
| Runtime secret manager | No Agent-specific binding configured |

Provider choice, model tier, fallback, data classification and spend limits remain explicit design decisions. No provider is recommended as selected merely because its SDK is available elsewhere or appears in historical conversation context.

## Findings and risks

1. The implementation surface is absent; there is no Agent runtime to launch or benchmark.
2. Selecting Mastra/provider versions before a real package and frozen-install compatibility test would be premature.
3. Model/provider costs cannot be estimated responsibly without workload, model, context, retry and concurrency assumptions.
4. The trusted actor/context contract and API capability catalogue are prerequisites for useful Agent tools.
5. Read-only operations should be the first executable Agent vertical slice. Business mutations, remote host actions and telecom operations remain gated by API authorization and human approval policy.
6. Provider secrets must be injected at runtime through the approved secret boundary; never commit credentials or put them in prompts/task metadata.

## Recommended implementation sequence

1. Complete shared API/identity contract prerequisites and decide the first read-only use case.
2. Create the minimal `apps/agent` package with validated configuration, health/readiness, structured logging and graceful shutdown.
3. Verify the selected Mastra release against the pinned Node 26.13.1 runtime and pnpm 12.24.0 with a frozen install.
4. Introduce a provider-neutral model adapter and a runtime-injected secret reference.
5. Add one typed, read-only API capability; do not expose database or host access.
6. Add manifest validation, cost/token/concurrency budgets, trace correlation and deterministic tests.
7. Add workflow persistence/recovery and adversarial evaluation before enabling broader tools.

## Verification boundary

This report is based on the recursive Git tree, root package manifest, pnpm lockfile, contributor/app workspace documentation and `BLUEPRINT-AGENT.MD` at the audited main commit. It does not claim to inspect the user's local workstation, provider account, secret values, network access, production systems or runtime deployment.

**Acceptance result:** current code/dependencies are inventoried; provider, budget and environment unknowns are explicitly documented. The Agent runtime itself remains unimplemented and is tracked by subsequent AGENT tasks.
