# Mira Platform SDK

> **Status: Phase 4 exploration draft**

This repository records design exploration for a possible shared Mira Platform SDK.

It is **not** an approved platform contract and currently contains **no runtime implementation**. Existing Mira products must not depend on it yet.

## Why this repository exists

Recent cross-product integration work has exposed repeated Mira-platform concerns across clients and services: Mira ID OAuth/PKCE, application/service discovery, service credential issuance, error interpretation, and platform-specific adapters.

Phase 4 will investigate whether those repeated concerns should become one shared client contract rather than being reimplemented independently in each product.

The working principle is deliberately narrow:

> Mira-specific platform integration may be shared; standard protocols remain standard.

In particular, this repository must not invent a Mira-specific replacement for MCP.

## Current draft

See [docs/phase-4-platform-sdk-draft.md](docs/phase-4-platform-sdk-draft.md).

Supplementary design input: [First-party cloud MCP shared logic inventory (Who You / Guanlan)](docs/phase-4-cloud-mcp-common-logic.md). This records server-side candidates and unresolved scope; it does not approve an expansion of the SDK contract.

## Repository state

- documentation only;
- no package publication;
- no consumer migration;
- no compatibility promise;
- no implementation without a separately authorized work item.

See [AGENTS.md](AGENTS.md) for repository-specific constraints.
