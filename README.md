# Mira Platform SDK

> **Status: Phase 4 exploration draft**

This repository records design exploration for a shared Mira standard application development kit (client and service-side).

It is **not** an approved platform contract and currently contains **no runtime implementation**. Existing Mira products must not depend on it yet.

## Why this repository exists

Recent cross-product integration work has exposed repeated Mira-platform concerns across clients and services: Mira ID OAuth/PKCE, application/service discovery, service credential issuance, error interpretation, and platform-specific adapters.

Phase 4 aims to absorb non-business platform integration into a complete, composable SDK: instance identity and AppSecret lifecycle, administrator and Mira ID authentication, sessions, manifests, registration, service discovery, credential verification, official MCP Server/Client SDK integration and optional common management UI.

> Integrate official MCP SDKs; do not reinvent MCP. Abstract standard application infrastructure as far as practical, leaving business logic and data with each application.

## Current draft

See [docs/phase-4-platform-sdk-draft.md](docs/phase-4-platform-sdk-draft.md).

Supplementary design input: [First-party cloud MCP shared logic inventory (Who You / Guanlan)](docs/phase-4-cloud-mcp-common-logic.md). This records source evidence and unresolved implementation choices. The main draft records the current design direction; neither document authorizes implementation.

## Repository state

- documentation only;
- no package publication;
- no consumer migration;
- no compatibility promise;
- no implementation without a separately authorized work item.

See [AGENTS.md](AGENTS.md) for repository-specific constraints.
