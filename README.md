<div align="center">
  <picture>
    <source srcset="./banner-dark.png" media="(prefers-color-scheme: dark)"/>
    <source srcset="./banner-light.png" media="(prefers-color-scheme: light)"/>
    <img src="./banner-light.png" alt="Better Auth Logo"/>
  </picture>

  [![npm](https://img.shields.io/npm/dm/better-auth?style=flat&colorA=000000&colorB=000000)](https://npm.chart.dev/better-auth?primary=neutral&gray=neutral&theme=dark)
  [![npm version](https://img.shields.io/npm/v/better-auth.svg?style=flat&colorA=000000&colorB=000000)](https://www.npmjs.com/package/better-auth)
  [![GitHub stars](https://img.shields.io/github/stars/better-auth/better-auth?style=flat&colorA=000000&colorB=000000)](https://github.com/better-auth/better-auth/stargazers)

  <p>
    <a href="https://discord.gg/better-auth">Discord</a>
    ·
    <a href="https://better-auth.com">Website</a>
    ·
    <a href="https://github.com/better-auth/better-auth/issues">Issues</a>
  </p>
</div>

## Better Auth

Better Auth is a framework-agnostic authentication (and authorization) framework for TypeScript. It provides a comprehensive set of features out of the box and includes a plugin ecosystem that simplifies adding advanced functionalities with minimal code in a short amount of time. Whether you need 2FA, multi-tenant support, or other complex features, it lets you focus on building your actual application instead of reinventing the wheel.

### Why Better Auth

Authentication in the TypeScript ecosystem is a half-solved problem. Other open-source libraries often require a lot of additional code for anything beyond basic authentication. Rather than just pushing third-party services as the solution, I believe we can do better as a community—hence, Better Auth.

---

## AKT ecosystem: identity, governance and agent trust

> **Fork maintainer's architecture note:** This section documents a proposed integration direction for the AKT engineering ecosystem. It is not an official Better Auth roadmap, an upstream feature announcement, or a claim that these integrations have already been implemented.

I am evaluating Better Auth as a reusable identity and authentication foundation for applications in the AKT ecosystem. The aim is to reuse mature identity capabilities instead of independently rebuilding sign-in, sessions, organisation membership, application roles, OAuth/OIDC integrations and API-key lifecycle management in every product.

The central architectural principle is:

**Authenticate the principal. Authorise each action. Constrain execution. Record the evidence.**

Those are separate responsibilities and should remain separate in the architecture.

### Why this fork is relevant

The AKT ecosystem is being developed around interoperable, provider-neutral infrastructure governance and agent-enabled workflows. That creates identity requirements across several boundaries:

- People need accounts, sessions and organisation membership.
- Applications and services need distinct non-human identities.
- Agents need identifiable ownership, bounded capabilities and revocable access.
- Infrastructure operations need policy checks, approvals and narrowly scoped credentials.
- Sensitive execution needs runtime controls and evidence that can be inspected afterwards.

Better Auth may provide much of the application identity plumbing. The AKT products retain responsibility for their own control-plane contracts, infrastructure governance, runtime security and execution evidence.

### How the products fit together

| Project | Responsibility | Relationship to identity |
|---|---|---|
| **Better Auth (this fork)** | Reusable TypeScript authentication and identity-management foundation | Candidate implementation for users, sessions, organisations, application permissions and supported credential flows |
| **AK-PNOS** | Canonical, provider-neutral control-plane specification | Defines portable principal references, policy interfaces, approvals, workload identity and evidence contracts; must not depend on Better Auth |
| **AKCloud** | Governed infrastructure platform and control-plane implementation | Uses an identity adapter to map authenticated subjects to tenants, projects and governed operations; evaluates policy before execution |
| **AgentSON** | Agent execution provenance and evidence | Records what an agent executed and the evidence associated with that execution; complements identity rather than replacing it |
| **AKBuild** | Safer developer and build workflows | Uses developer and workload identity, time-limited authorisation and secure credential handling; does not rely on long-lived secrets in project files or agent prompts |
| **AKCloud Design Editor** | Visual design, editing and collaboration surface | Consumes shared identity, workspace and project access; sends governed operations to AKCloud APIs rather than holding broad cloud credentials |

### Proposed architecture

```text
People / organisations / applications / agents
                       |
                       v
          Better Auth or another identity provider
          Authentication, sessions, identity lifecycle
                       |
                       v
              AKCloud identity adapter
          Maps subjects to AK-PNOS principal references
                       |
                       v
                  AK-PNOS contracts
       Identity | policy | approvals | evidence references
                       |
                       v
                AKCloud control plane
       Tenant context | authorisation | governance | orchestration
                 /                 \
                v                   v
         Policy decision       Credential broker
          (e.g. OPA)          Short-lived provider credentials
                \                   /
                 v                 v
                 Execution adapters
             SkyPilot / cloud / local runtimes
                       |
                       v
            Runtime and network controls
                       |
              +--------+--------+
              |                 |
              v                 v
        System outcomes    AgentSON evidence
        and telemetry      Execution provenance
```

This is a target logical architecture, not a description of an already deployed integration.

### The important distinction: identity is not trust

A successful login does not authorise unrestricted infrastructure access. An API key is not a cloud workload identity. An agent's registration or declared capabilities do not prove that it is safe. An execution record does not, by itself, prove that the policy decision was correct or the outcome was safe.

The intended responsibility boundaries are:

- **Better Auth or an external identity provider:** authenticates a subject and manages supported identity records and credentials.
- **AK-PNOS and AKCloud:** resolve the subject into a governed context and decide whether a requested action is permitted, denied or requires approval.
- **Policy engine:** evaluates platform-specific rules and resource constraints.
- **Credential broker and provider IAM:** issue and constrain short-lived infrastructure credentials.
- **Runtime environment:** enforces isolation, tool access and network restrictions.
- **AgentSON:** records agent execution provenance and associated evidence.

Better Auth should not be treated as a replacement for OPA or another policy engine, AWS/Azure/OCI IAM, a secrets manager, gVisor or other runtime isolation, or AgentSON's evidence model.

### Agent identity: an area for investigation

Agent identity is a particularly important research and integration area. The current Better Auth ecosystem includes agent- and MCP-related work that should be evaluated against the AKT threat model before adoption.

The investigation should establish whether the relevant upstream capabilities are suitable for the intended production use cases, including:

- agent registration, ownership and lifecycle;
- distinct human, application, service, agent and runtime principals;
- capability declarations versus enforceable permissions;
- delegation and approval boundaries;
- credential expiry, revocation and rotation;
- MCP client authentication and tool-level authorisation;
- tenant isolation, impersonation resistance and audit correlation.

Do not assume that a plugin's existence means every one of these requirements is solved. Verify the exact upstream implementation, protocol, maturity, limitations and security properties before depending on it.

### How implementation will proceed

1. **Evaluate upstream first.** Record the upstream version and commit; review documentation, plugin maturity, supported databases, migration behaviour, security advisories and deployment assumptions.
2. **Build an identity adapter.** Map authenticated subjects to stable AK-PNOS principal references without coupling the specification to Better Auth or TypeScript.
3. **Integrate AKCloud governance.** Enforce tenant/project boundaries, resource permissions, policy decisions and approval gates for every infrastructure operation.
4. **Establish workload and agent identity.** Define non-human principals, short-lived credentials, delegation, revocation and tool/runtime enforcement.
5. **Connect AgentSON evidence.** Correlate the requester, principal, policy decision, operation and execution record while preventing secrets and unnecessary personal data from entering evidence.
6. **Adopt across products.** Integrate AKCloud, AKBuild and the Design Editor through stable contracts, while preserving the ability to use another identity provider.

### Fork and upstream strategy

The preferred approach is to keep this repository close to canonical Better Auth and avoid unnecessary changes to its core.

- Preserve upstream copyright and licence notices.
- Track upstream releases and security updates.
- Prefer supported configuration, plugins, adapters and separate AKT integration packages.
- Keep AKCloud-specific governance outside Better Auth core.
- Contribute generic fixes upstream where appropriate.
- Reassess whether a permanent fork is necessary after the proof of concept.

The value is not the fork by itself. The value is a tested, maintainable integration that avoids duplicated identity engineering while preserving provider independence.

### Architecture and delivery document

The detailed proposal, including product boundaries, identity model, delivery phases, security tests and open decisions, is maintained here:

**[AK-PNOS Identity and Agent Trust Integration Strategy](./docs/architecture/AK-PNOS-IDENTITY-INTEGRATION.md)**

---

## Contribution

Better Auth is a free and open source project licensed under the [MIT License](./LICENSE.md). You are free to do whatever you want with it.

You could help continuing its development by:

- [Contribute to the source code](./CONTRIBUTING.md)
- [Suggest new features and report issues](https://github.com/better-auth/better-auth/issues)

## Security
If you discover a security vulnerability within Better Auth, please report it via [GitHub Security Advisories](https://github.com/better-auth/better-auth/security/advisories/new).

All reports will be promptly addressed, and you'll be credited accordingly.
