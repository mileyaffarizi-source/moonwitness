# WEB-001 — Web Route Inventory

**Audit date:** 2026-11-29 · **Main commit:** `cfda5e1d48197e50523fbcab20889bfb21eb600a`

## Implemented route inventory

| Route family | Observed source route | Status | Notes |
|---|---|---|---|
| Root landing | None | Not implemented | `apps/web/` does not exist |
| The Threshold / entry | None | Target only | Blueprint journey, no page/layout |
| Universe home / world selector | None | Target only | Registry-driven catalog not implemented |
| StoryTelling / work / edition | None | Target only | No page, API client or content adapter |
| Fact Exposure / evidence | None | Target only | No route or evidence component |
| Mission Board | None | Target only | No route or workflow contract integration |
| Change Advisory Board | None | Target only | Exact original workflow requires source recovery |
| Story archive / timeline | None | Target only | No route or data model |
| Agent Control Room | None | Target only | No Agent runtime/API run contract to render |
| Community (CSS) | None | Unresolved | Product definition not confirmed |
| Operations / OSS / BSS / ISP | None in Web | Separate apps | Must not be absorbed into the public Web application |
| A-L-L-A-H flagship | None in Web | Separate app | Owned by `apps/A-L-L-A-H`, not `apps/web` |

## Observed asset inventory

| Asset class | Tracked files found | Result |
|---|---:|---|
| Raster images | 0 | No source or optimized image assets in repository tree |
| SVG/vector | 0 | No logo/icon masters in repository tree |
| Audio | 0 | No SFX/ambience files in repository tree |
| Fonts | 0 | No font assets in repository tree |
| Web stylesheets | 0 | No CSS/SCSS source under app/package workspaces |

This is a repository-tree inventory only. It does not establish that no assets exist in a workstation, external design tool, private archive or prior conversation attachment.

## Suggested route plan — not implemented

1. `/` — MoonWitness landing and discovery.
2. `/threshold` — entry sequence, only if the accepted product journey requires a dedicated route.
3. `/worlds` — enabled world registry and permission-aware selection.
4. `/stories` and `/stories/[workId]` — authored works and source-linked editions.
5. `/exposure` and `/exposure/[claimId]` — Fact Exposure and evidence chain.
6. `/missions` — mission/task projection from authoritative APIs.
7. `/cab` — Change Advisory Board after the original workflow is recovered and approved.
8. `/community` — only after CSS/product scope, membership, privacy and moderation rules are confirmed.

These are naming proposals for a later implementation design, not accepted routes or commitments. Do not materialize them until the route contract and source ownership are approved.
