# Mira Phase 4 — Platform SDK exploration draft

Status: **Draft / discussion only**

Date recorded: 2026-11-27

This document records an early Phase 4 direction. It does not authorize implementation, package publication, consumer migration, or a platform contract change.

## 1. Problem observed

Recent Mira cross-product integration has repeatedly required different consumers to understand the same platform concerns:

- Mira ID authorization and callback handling;
- PKCE state and validation;
- Cloud Auth issuer and endpoint configuration;
- application/service discovery;
- service credential issuance;
- application metadata versus service metadata;
- platform error interpretation;
- platform-specific secure storage, browser opening, and network transport.

The immediate motivation is not hypothetical reuse. Similar responsibilities already exist in multiple products, and integration defects can arise when each consumer independently interprets the same contract.

Examples observed in current repositories include:

- Mira Mobile owns dedicated Cloud Auth configuration, OAuth/PKCE handling, Cloud Auth API access, application-service discovery, and service credential behavior.
- Mira Desktop owns an independent Cloud Account implementation with its own OAuth callback, issuer, token handling, secure-storage boundary, and Electron-specific network requirements.
- Mira Mobile's current application-service UI contract explicitly distinguishes application name from service name and aggregates by application identity.
- Who You and Guanlan both define Mira Cloud Account / Cloud Auth as an external identity boundary rather than business logic they own.

These observations justify exploring a shared contract layer in Phase 4. They do not yet prove the final package shape.

## 2. Candidate responsibility

Working name:

- repository: `uichat-mira/mira-platform-sdk`
- possible package name: `@uichat-mira/platform-sdk`

The candidate SDK would be the shared client contract for Mira-specific platform integration.

A possible responsibility boundary is:

```text
Mira product / service
        |
        v
Mira Platform SDK
  - Mira ID client behavior
  - application/service contract
  - service credential acquisition
  - shared error model
  - platform adapter interfaces
        |
        v
standard protocol / product-owned behavior
```

The important boundary is that the SDK should end where a standard protocol or product-owned business capability begins.

## 3. Candidate areas to share

The following are candidates, not approved APIs.

### 3.1 Mira ID client behavior

Potential shared concerns:

- authorization request construction;
- PKCE generation and validation;
- OAuth callback parsing;
- issuer/state validation;
- code exchange;
- session refresh/logout semantics where the Cloud Auth contract supports them.

The SDK should not assume one UI framework or one secure-storage implementation.

### 3.2 Application and service catalog

Potential shared concerns:

- retrieving authorized applications and services;
- preserving application identity separately from service identity;
- typed application metadata;
- typed service metadata;
- resource, audience, scopes, and revision fields where they belong to the current Cloud Auth contract.

One explicit motivation is to prevent consumers from independently deciding that an application name and a service name are interchangeable.

### 3.3 Service credential acquisition

Potential shared concerns:

- typed request/response handling for service credential issuance;
- resource and expected-revision semantics;
- contract-level validation;
- revocation/conflict/error mapping.

Credential storage policy remains platform- and product-specific unless later evidence supports a narrower shared abstraction.

### 3.4 Shared platform errors

A common error vocabulary may reduce product-specific guessing while preserving low-level details for diagnostics.

Candidate categories could include:

- authentication required;
- consent denied;
- authorization revoked;
- service unavailable or removed;
- revision conflict;
- network failure;
- malformed or incompatible platform response.

Exact names and wire mappings remain unresolved.

### 3.5 Platform adapters

The shared layer may define capabilities that host environments provide rather than forcing one runtime implementation.

Illustrative only:

```ts
interface MiraPlatformAdapter {
  fetch: typeof fetch
  openExternal(url: string): Promise<void>
  secureStore: SecureStore
  randomBytes(size: number): Uint8Array
}
```

Electron, React Native, browsers, and Node runtimes may require different implementations.

The goal would be to share protocol/state semantics without pretending their runtime security and networking boundaries are identical.

## 4. Explicitly out of scope for this draft

The current exploration should not absorb:

- Mira product UI;
- Who You owner/admin login;
- Mira Desktop Remote Host semantics;
- Cloud Relay business semantics;
- Mira Mobile Local Provider behavior;
- product-specific authorization decisions;
- product-specific persistence;
- business permissions belonging to Who You, Guanlan, or another service;
- MCP `tools/list`, `tools/call`, or a Mira-specific fork/wrapper protocol that changes standard MCP semantics.

The working principle is:

> The Mira Platform SDK may bootstrap access to a service; once the standard MCP boundary begins, the standard MCP implementation owns MCP behavior.

## 5. Packaging direction is unresolved

A single package with subpath exports is currently a simpler candidate than an early multi-package monorepo.

Illustrative structure only:

```text
src/
  core/
  mira-id/
  applications/
  errors/
  adapters/
    browser/
    node/
    react-native/
    electron/
  testing/
```

No package layout is approved yet.

## 6. Conformance testing is a Phase 4 candidate

A potentially high-value outcome is not merely shared helper code but shared contract tests.

Possible goal:

- Cloud Auth contract changes can be checked against one conformance suite;
- Mobile/Desktop/service consumers no longer need to rediscover the same platform mismatch independently;
- evidence can distinguish a platform-contract failure from a product-specific integration failure.

This needs design before implementation because tests must prove actual contracts rather than freeze incidental implementation details.

## 7. Evidence still required before implementation

Before authorizing implementation, Phase 4 should answer at least:

1. Which OAuth/PKCE behavior is truly identical across Mobile, Desktop, web apps, and services?
2. Which credential/session behaviors cannot be shared because secure-storage and runtime boundaries differ?
3. What is the exact current Cloud Auth application/service schema and which fields are platform contracts versus current implementation details?
4. Should server-side products consume the same package, a subset, or only generated/shared contract types?
5. What error taxonomy can be stable without hiding actionable server diagnostics?
6. Does a shared SDK reduce integration surface enough to justify another versioned dependency?
7. Which current duplicated implementations should become conformance fixtures when Phase 4 begins?
8. What compatibility policy should exist once the first consumer adopts the SDK?

## 8. Current decision state

Agreed for now:

- create a dedicated Organization repository;
- treat this as **Mira Phase 4** material;
- record design drafts only;
- do not begin implementation or migrate consumers yet.

Not yet decided:

- final SDK name/package scope;
- final public API;
- package topology;
- versioning policy;
- first adopting consumer;
- implementation schedule;
- whether any server-side surface belongs in the same package.

A later explicit work item must turn selected parts of this draft into an implementation contract before code is added.
