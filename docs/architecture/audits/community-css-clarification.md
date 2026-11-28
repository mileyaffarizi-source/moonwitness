# WEB-001 — Community (CSS) Clarification Record

**Audit date:** 2026-11-29  
**Status:** Unresolved product terminology; implementation gated.

## Exact source wording

The Web product specification uses **Community (CSS)** and explicitly states that CSS is a provisional label whose intended expansion/meaning must be confirmed from original product notes or by the product owner.

The audited repository contains no product note or implementation that expands this acronym.

## What is known

- Community is mentioned as a possible part of the MoonWitness public experience.
- It is distinct from editorial/corpus canon.
- If it is a social/community system, the Web blueprint requires decisions about membership, profiles, posts/discussions, moderation, reports, trust/reputation, privacy, content rights, anti-spam and safety.
- User-generated content must not automatically become approved narrative canon or corpus material.

## What is not known

- What the letters CSS stand for.
- Whether Community is a product module, a content/community service, a social space or another concept.
- Whether the intended feature includes accounts, profiles, feeds, discussion, comments, groups or moderation.
- Who owns Community data and which API contracts should expose it.
- Visibility, age/audience, moderation, retention, privacy, reporting and appeal rules.

## Safe implementation decision

Do not silently reinterpret CSS as Cascading Style Sheets or invent a social-network architecture. Keep the feature label provisional. WEB-001 can complete its audit by recording the unresolved term, but WEB-012 and any Community implementation must remain gated until the product owner/source archive supplies evidence.

## Evidence needed to resolve

1. Original notes, blueprint fragments or product brief containing the term.
2. Product-owner confirmation of the exact expansion and purpose.
3. Scope boundary between public editorial content and user-generated content.
4. Account, identity, privacy, moderation and retention decisions.
5. API/domain ownership and publication/canon separation.
