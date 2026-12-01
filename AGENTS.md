# Mira Platform SDK — Repository Instructions

Read the current `uichat-mira/.github@main/AGENTS.md` before any engineering action in this repository.

## Repository status

This repository currently records **Mira Phase 4 exploration drafts** for a shared Mira standard application development kit.

It is intentionally documentation-only at this stage.

- Drafts are not approved platform contracts.
- Draft API shapes are not compatibility commitments.
- Existing Mira products must not depend on this repository yet.
- Do not publish packages, add runtime implementation, migrate consumers, or change cross-repository contracts without an explicit authorized work item.
- Do not create Issues merely because a draft identifies future work; Issue creation requires explicit maintainer authority.

## Current purpose

Use this repository to capture and refine:

- repeated integration pain observed across Mira products;
- shared client-side and service-side application infrastructure, including official MCP SDK integration and complete instance/credential lifecycle;
- the boundary between integrating official standard-protocol SDKs (such as MCP) and reimplementing protocols;
- open questions, risks, and evidence needed before implementation is authorized.

The current design direction is owned by [the main Phase 4 draft](docs/phase-4-platform-sdk-draft.md). Investigation records support it without creating a second normative contract.

Prefer evidence from current Cloud Auth, Mira Mobile, Mira Desktop, Who You, Guanlan, and other actual consumers over hypothetical framework design.

## Draft discipline

Every design document must clearly distinguish:

- verified current behavior;
- proposed Phase 4 direction;
- unresolved questions;
- explicitly rejected scope.

Do not present a proposal as current platform truth.

When implementation is eventually authorized, create the smallest independently verifiable work items and preserve the Organization's source-of-truth, testing, environment, and authority rules.
