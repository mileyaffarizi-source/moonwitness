# WEB-001 — MoonWitness Web and Community Audit

**Audit date:** 2026-11-29  
**Audited branch:** `main`  
**Audited commit:** `cfda5e1d48197e50523fbcab20889bfb21eb600a`  
**Task:** `WEB-001` — Audit MoonWitness public landing and Community (CSS)  
**Result:** Repository-side audit complete; Web application is not materialized.

## Executive finding

The Web product direction is documented, but no executable Next.js application exists in the audited repository state. There is no `apps/web/` directory, no Web package manifest, no route source, no React/TypeScript UI component, no CSS/SCSS source and no tracked image/font/media asset in the repository tree.

This is an architecture/planning repository at this point, not a running public website. The current implementation inventory must not describe blueprint journeys as existing routes.

## Product identity and responsibilities

MoonWitness public experience is intended to communicate:

**MOONWITNESS — WHEN THE MOON WITNESS, WE SHARE A MESSAGE**

The intended product journeys include The Threshold/entry, universe and world discovery, StoryTelling, Fact Exposure/evidence discovery, Mission Board, Change Advisory Board and story/work/edition experiences. These remain target journeys until implemented and verified.

Ownership is deliberately separated:

- `apps/web`: MoonWitness public landing, source-aware research/story discovery and any Community experience after its scope is confirmed.
- `apps/A-L-L-A-H`: distinct A-L-L-A-H.COM flagship landing and Divine Corpus/Ontology/Law/Government Knowledge experience.
- `apps/docs`: documentation/wiki/DX knowledge and progress projection.
- `apps/OSS`, `apps/BSS`, `apps/ISP`: their respective operational/commercial/subscriber experiences; not part of the MoonWitness public front page.

Web is a client/presentation boundary. It must use approved API/identity contracts and cannot own business rules, database access, MikroORM or direct Odoo connections.

## Route and asset findings

- Materialized Web routes: **0**.
- Next.js layouts/pages/route handlers: **0**.
- React/TSX/JSX source files under app/package workspaces: **0**.
- CSS/SCSS files under app/package workspaces: **0**.
- Tracked image/vector/audio/font binary assets in the recursive repository tree: **0**.
- Next.js package/dependencies: **not declared**.
- Build output/bundle: **not available**; bundle audit is not applicable until a real Web package exists.

The route-level target and inventory are recorded in `web-route-inventory.md`. The Community label remains unresolved in `community-css-clarification.md`.

## Security and implementation constraints

When a Web application is introduced:

1. Server Components should be the default for data composition; Client Components should be limited to interactions, animation and browser state.
2. Keep Fastify, MikroORM, DB drivers, provider credentials and private Agent runtime out of client bundles.
3. Use a documented BFF/session strategy; protect cookie-authenticated mutations with CSRF and origin checks.
4. Enforce authorization at API/resource boundaries; hiding a control in the UI is not authorization.
5. Distinguish public cacheable material from user-, tenant-, Community- and operational data. Do not share private cached responses across users or tenants.
6. Render real loading, empty, stale, forbidden, partial, error and reconnect states. Animation must never imply an API operation succeeded.
7. Keep research claims, original sources, quotation, interpretation, evidence and disputed status visibly distinct.
8. Provide keyboard, screen-reader, contrast and reduced-motion paths alongside cinematic presentation.

## Product decision still required

The original product wording is **Community (CSS)**. The Web blueprint explicitly calls this a provisional label. No source found in the audited repository expands CSS. Do not assume it means Cascading Style Sheets, a social-network model or any particular feature set.

Until original product notes or the product owner confirms its intended meaning, only discovery and requirements research are allowed; no social graph, membership, profile, posting or moderation data model should be invented.

## Verification boundary

The report uses the recursive Git tree, README, app workspace guidance, application inventory, master/application/Web blueprints and task registry at the audited commit. It does not claim that production hosting, DNS, analytics, private assets or external source archives were inspected.

**Acceptance result:** routes/assets are inventoried as absent, Community CSS is explicitly unresolved, and Web versus A-L-L-A-H landing ownership is documented.
