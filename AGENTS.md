# Mira Platform SDK — Repository Instructions

Read the current `uichat-mira/.github@main/AGENTS.md` before any engineering action in this repository.

## Repository status

This repository currently records **Mira Phase 4 exploration drafts** for a possible shared Mira Platform SDK.

It is intentionally documentation-only at this stage.

- Drafts are not approved platform contracts.
- Draft API shapes are not compatibility commitments.
- Existing Mira products must not depend on this repository yet.
- Do not publish packages, add runtime implementation, migrate consumers, or change cross-repository contracts without an explicit authorized work item.
- Do not create Issues merely because a draft identifies future work; Issue creation requires explicit maintainer authority.

## Current purpose

Use this repository to capture and refine:

- repeated integration pain observed across Mira products;
- candidate responsibility boundaries for a shared platform client layer;
- the boundary between Mira-specific platform integration and standard protocols such as MCP;
- open questions, risks, and evidence needed before implementation is authorized.

Prefer evidence from current Cloud Auth, Mira Mobile, Mira Desktop, Who You, Guanlan, and other actual consumers over hypothetical framework design.

## Draft discipline

Every design document must clearly distinguish:

- verified current behavior;
- proposed Phase 4 direction;
- unresolved questions;
- explicitly rejected scope.

Do not present a proposal as current platform truth.

When implementation is eventually authorized, create the smallest independently verifiable work items and preserve the Organization's source-of-truth, testing, environment, and authority rules.
