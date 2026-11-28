# UIA-001 — Design Debt Register

**Audit date:** 2026-11-29 · **Main commit:** `cfda5e1d48197e50523fbcab20889bfb21eb600a`

This register records observed implementation debt. Items marked **structural absence** are confirmed from the repository tree. Runtime/visual defects are marked **not measurable** until a real UI exists.

| ID | Priority | Finding | Evidence | Required response |
|---|---|---|---|---|
| UI-DEBT-001 | P0 | No Web application source exists | No `apps/web/` or route/component source | Build one bounded Web vertical slice after API/identity and product prerequisites |
| UI-DEBT-002 | P0 | No shared UI package exists | No `packages/ui/` or UI package manifest | Establish package ownership and exports only when at least two real consumers justify extraction |
| UI-DEBT-003 | P1 | Semantic token system is not implemented | No token source, CSS variables catalogue or contrast pairs | Define and test semantic tokens before styling app screens |
| UI-DEBT-004 | P1 | No accessible primitives exist | No component code for focus, fields, dialogs, navigation or status | Implement keyboard, focus, labels, error and reduced-motion behavior with each primitive |
| UI-DEBT-005 | P1 | Operational status semantics have no UI implementation | No API-backed pending/queued/running/succeeded/rejected/stale/unknown components | Bind status to authoritative API state; never treat an animation as success |
| UI-DEBT-006 | P1 | No source/evidence component system exists | No source citation, claim/evidence or provenance components | Build source-aware patterns after API and narrative contracts exist |
| UI-DEBT-007 | P1 | No accessibility/performance baseline exists | No browser bundle, route or rendered component | Establish viewport, keyboard, reduced-motion, contrast, screen-reader and performance baselines with the first vertical slice |
| UI-DEBT-008 | P2 | No theme/motion/FX implementation exists | No CSS/SCSS, theme or motion source | Add bounded FX after tokens and primitives, with low-performance and reduced-motion modes |
| UI-DEBT-009 | P2 | No visual regression suite exists | No UI package, screenshot fixtures or browser tests | Add deterministic visual fixtures after stable primitives and themes exist |
| UI-DEBT-010 | P2 | No approved UI asset masters are tracked | No raster/vector/font/audio assets found in tree | Complete asset/rights inventory before importing assets into runtime packages |

## Not measured / not asserted

The repository audit cannot establish that a component is visually poor, inaccessible, slow or duplicated because no components exist to inspect. It also does not establish that the user has no external design assets. Such findings require a source/asset inventory and an actual browser build.

## Recommended implementation order

1. Close UIA-001 with this inventory; separately complete DAS-001/ART-001/VEC-001 source and rights audits.
2. Define semantic tokens and contrast pairs (UIA-002).
3. Define platform/world theme resolution (UIA-003).
4. Build accessible UI primitives with tests (UIA-004 plus its atomic children).
5. Build domain compositions/layouts (UIA-005 plus its atomic children).
6. Add bounded motion/FX (UIA-006) only after reduced-motion and performance controls exist.
7. Add story/evidence visualizations with list/table equivalents (UIA-007).
8. Add catalogue and visual regression (UIA-008).

No production UI package or app was added as part of this audit.
