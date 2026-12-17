# AK-PNOS Identity and Agent Trust Integration Strategy

**Status:** Architecture proposal / discovery plan  
**Date:** 17 December 2026  
**Upstream project:** [Better Auth](https://github.com/better-auth/better-auth)  
**This repository:** [andiekobbietks/better-auth](https://github.com/andiekobbietks/better-auth)

> This document explains how Better Auth may fit into the wider AKT engineering ecosystem. It is an integration strategy, not a claim that the proposed integrations have already been implemented or security-validated.

## 1. Executive summary

Better Auth should be evaluated as a reusable TypeScript identity and authentication foundation for applications in the AKT ecosystem. It can potentially remove the need to build common identity plumbing from scratch: user authentication, sessions, organisation membership, role and permission administration, OAuth/OIDC integrations and application API-key management.

It must **not** become the policy authority for the whole platform, a cloud IAM replacement, a secrets manager, a workload sandbox, or an execution-audit system.

The proposed separation is:

- **Better Auth:** establishes and manages application identities and authentication credentials.
- **AK-PNOS:** defines provider-neutral control-plane contracts, identity references, policy decision interfaces and governance semantics.
- **AKCloud:** implements the operational platform: tenants, projects, infrastructure access, approvals, orchestration and provider adapters.
- **AgentSON:** records agent execution provenance and evidence: what an agent did, under which context, and what the execution record says happened.
- **AKBuild:** provides a safer developer environment and credential workflow, integrating with identity and short-lived authorisation rather than storing long-lived cloud credentials.
- **AKCloud Design Editor:** consumes the same identity and project model if/when it becomes a collaborative design and deployment surface.

The principle is: **authenticate the principal, authorise each action, constrain execution, and record the evidence.** These are separate responsibilities.

## 2. Why this matters

Building a platform that supports people, organisations, applications, services and autonomous agents creates identity work that is easy to underestimate.

Without a reusable identity foundation, each product can end up implementing its own:
- account and session lifecycle;
- password, MFA and recovery flows;
- organisation and membership model;
- role and permission administration;
- OAuth/OIDC provider integrations;
- application credentials and key rotation;
- invitation and account-management flows.

Duplicating these systems increases maintenance and creates inconsistent security behaviour. Better Auth is a candidate to provide the TypeScript application-layer building blocks, while AK-PNOS and AKCloud retain platform-specific governance.

## 3. Product responsibilities

### 3.1 Better Auth: identity foundation

**Purpose:** provide reusable application authentication and identity-management capabilities to TypeScript services and user-facing applications.

Evaluate upstream capabilities such as:
- user authentication and session management;
- multi-factor authentication and account security;
- organisation membership, invitations, teams, roles and permissions;
- OAuth/OIDC integrations and provider capabilities;
- API-key issuance, expiry, scopes and rate limits;
- agent-identity or MCP-related extensions where supported by the current upstream release.

**Boundary:** Better Auth authenticates identities and manages its supported identity records. It does not decide whether a particular cloud operation is safe, approved or compliant. Its API keys are not interchangeable with cloud-provider workload credentials such as AWS STS sessions.

**Fork policy:** keep the fork close to upstream. Prefer configuration, supported plugins, adapters and separately maintained integration packages. Do not turn the upstream authentication framework into an AKCloud-specific product through invasive changes. Maintain upstream attribution and licence notices, track upstream releases, and document any divergence.

### 3.2 AK-PNOS: canonical control-plane specification

**Purpose:** define the provider-neutral contracts that describe how governed infrastructure and services are represented and controlled.

AK-PNOS should define interfaces and semantics for:
- principals and identity references;
- tenants, organisations, projects and resource ownership;
- policy evaluation requests and decisions;
- approvals and human intervention;
- workload and agent identity references;
- credential brokerage interfaces;
- execution constraints and evidence references;
- provider capability discovery and adapters.

AK-PNOS should not require Better Auth, TypeScript, a particular database, OPA, AWS or any one identity provider. Better Auth is one possible implementation behind an identity adapter. Another deployment should be able to use an enterprise OIDC provider or another compatible identity system without rewriting the control-plane contract.

### 3.3 AKCloud: governed infrastructure platform

**Purpose:** turn AK-PNOS contracts into a usable cloud and infrastructure governance platform.

AKCloud is where the identity foundation becomes operational:
- users sign in;
- organisations and projects are represented;
- project membership and application roles are managed;
- infrastructure actions are requested;
- policy checks and approvals happen;
- provider adapters execute approved work;
- audit and AgentSON evidence are associated with the operation.

Potential flow:

1. A human or service authenticates through the configured identity provider.
2. AKCloud resolves the authenticated subject to an AK-PNOS principal and tenant/project context.
3. The caller requests an operation, such as provisioning or changing a resource.
4. AKCloud evaluates policy, resource ownership, permissions, risk and approval requirements.
5. If approved, a credential broker obtains narrowly scoped, short-lived provider credentials.
6. The execution backend (for example, SkyPilot or another adapter) runs within defined constraints.
7. The result and relevant execution evidence are recorded, including an AgentSON record where an agent performed the work.

Authentication is not authorisation. Possessing a valid session or API key must never by itself grant unrestricted infrastructure access.

### 3.4 AgentSON: agent execution provenance

**Purpose:** preserve portable, inspectable evidence about agent execution.

AgentSON answers: **How did the agent execute? What actions and events were recorded? What evidence can be inspected later?**

It complements rather than replaces identity:
- Better Auth or another identity provider may establish the human, application or agent identity.
- AK-PNOS/AKCloud determine whether that principal may request an operation.
- Runtime controls constrain what the agent can actually do.
- AgentSON records the execution provenance and evidence.

An AgentSON record is not proof that an agent was trustworthy, that a policy decision was correct, or that an action was safe. Evidence must be interpreted alongside policy decisions, runtime telemetry and system outcomes.

### 3.5 AKBuild: secure developer and build workflow

**Purpose:** provide a safer local development/build environment, including protection against credential mishandling and credential-hijacking risks.

Potential integration:
- use browser-based or device authorisation flows for developer sign-in where appropriate;
- avoid copying long-lived cloud secrets into project files or agent prompts;
- request narrowly scoped, time-limited credentials through an approved broker;
- separate a developer's identity from the identity of a build process or agent;
- record sensitive build and agent operations through appropriate audit/evidence interfaces.

Better Auth can help with application login and identity. It does not itself secure a developer workstation, protect a local vault, or replace cloud credential brokers and operating-system protections.

### 3.6 AKCloud Design Editor

**Purpose:** provide the visual, collaborative design/editor experience associated with AKCloud.

If the editor supports accounts, shared workspaces, projects, collaboration or deployment actions, it can consume the common identity and project model rather than inventing a separate account system.

The editor should call AKCloud APIs for governed operations. It should not hold broad cloud credentials or make policy decisions in the browser.

## 4. Proposed logical architecture

```text
Human users / organisations / applications / agents
                         |
                         v
             Better Auth or external IdP
       authentication, sessions, identity lifecycle
                         |
                         v
              AKCloud identity adapter
       maps authenticated subjects to AK-PNOS
             principal and tenant context
                         |
                         v
                  AK-PNOS contracts
     identity refs | policy API | approvals | evidence refs
                         |
                         v
                 AKCloud control plane
       resource ownership | policy | approvals | orchestration
                /                  \
               v                    v
       Policy decision         Credential broker
       (e.g. OPA)               short-lived credentials
               \                    /
                v                  v
                  Execution adapters
             SkyPilot / cloud / local runtimes
                         |
                         v
             Runtime isolation and controls
                         |
             +-----------+-----------+
             |                       |
             v                       v
       System outcomes         AgentSON evidence
       telemetry and logs      execution provenance
```

This is a logical separation, not a statement that all components or integrations currently exist.

## 5. Identity model and trust boundaries

The platform should distinguish at least these principal types:

| Principal | Example | Identity and control requirement |
|---|---|---|
| Human | Developer, operator, organisation administrator | Interactive authentication, MFA where appropriate, membership and role checks |
| Application | AKCloud dashboard or editor backend | Workload identity, scoped service permissions, secret rotation |
| Service | Provisioning or monitoring service | Non-human identity, least privilege, revocation and workload-specific credentials |
| Agent | Coding or infrastructure agent | Distinct agent identity, declared capabilities, bounded permissions, approval gates and execution evidence |
| Runtime | Build worker or isolated execution environment | Ephemeral workload identity, runtime isolation and narrowly scoped access |

Do not model an autonomous agent as an ordinary human account. Do not assume that a registered agent's declared capabilities are proof of safe behaviour. Every privileged action must be authorised at the point of use and constrained by the execution environment.

## 6. What Better Auth can and cannot provide

| Requirement | Proposed owner |
|---|---|
| Application sign-in and sessions | Better Auth or external IdP |
| User and organisation lifecycle | Better Auth, subject to product fit |
| Application roles and permissions | Better Auth for app-level access; AKCloud policy for platform actions |
| OAuth/OIDC integration | Better Auth or external IdP |
| Application API keys | Better Auth where its model fits |
| Agent registration and agent authentication | Evaluate current Better Auth agent-related capabilities; retain an adapter boundary |
| Infrastructure authorisation | AKCloud policy layer / policy engine |
| Cloud IAM and workload credentials | Provider IAM plus credential broker |
| Secret storage and rotation | Dedicated secrets manager / local secure vault |
| Runtime isolation and network restrictions | Execution runtime and infrastructure controls |
| Execution provenance | AgentSON plus system telemetry |
| Provider-neutral governance contracts | AK-PNOS |

## 7. Delivery plan

### Phase 0 — verify upstream fit (no custom fork changes)

- Record the upstream commit and release being evaluated.
- Review the current Better Auth documentation and plugin maturity.
- Verify the exact behaviour and limitations of organisation, access-control, API-key, OAuth/OIDC, MCP and agent-related capabilities.
- Review security advisories, supported databases, migration requirements, session behaviour and deployment assumptions.
- Decide whether a fork is actually needed. Prefer consuming upstream as a dependency if no core changes are necessary.

**Exit criterion:** a capability matrix with verified documentation links, test results and explicit gaps.

### Phase 1 — identity adapter proof of concept

- Create a small AKCloud integration package rather than embedding AKCloud logic in Better Auth core.
- Map Better Auth subjects to stable AK-PNOS principal references.
- Model organisation, tenant and project context without assuming they are identical concepts.
- Define token/session validation, issuer, audience, expiry, revocation and key-rotation expectations.
- Test tenant isolation and account lifecycle.

**Exit criterion:** a demonstrable login and project-membership flow with negative cross-tenant tests.

### Phase 2 — governed application access

- Integrate application roles with AKCloud policy decisions.
- Ensure every infrastructure action has an explicit authorisation check.
- Add approval gates for sensitive operations.
- Keep provider credentials out of browsers, agent prompts and ordinary application sessions.

**Exit criterion:** a user can request an operation, receive an allow/deny/approval decision, and cannot bypass the policy layer with a valid login alone.

### Phase 3 — workload and agent identity

- Define separate identities for applications, services, agents and ephemeral runtimes.
- Evaluate Better Auth agent-related functionality against the threat model.
- Define agent registration, ownership, capability claims, credential issuance, revocation and delegation.
- Use short-lived, audience-bound credentials where supported.
- Enforce permissions at the tool, API and runtime boundaries.

**Exit criterion:** a test agent can perform only explicitly permitted actions, and revoked or expired credentials fail closed.

### Phase 4 — AgentSON evidence integration

- Correlate principal, tenant, project, policy decision and execution identifiers.
- Record agent execution events without leaking secrets or unnecessary personal data.
- Preserve provenance and integrity properties of AgentSON records.
- Make clear which facts are identity assertions, policy decisions, runtime observations and agent-reported events.

**Exit criterion:** an operator can inspect an operation from authenticated requester through policy decision to execution evidence and outcome.

### Phase 5 — product adoption

- Integrate AKCloud dashboard and APIs.
- Integrate AKBuild developer workflows.
- Integrate the AKCloud Design Editor where collaboration or deployment requires identity.
- Publish the AK-PNOS identity adapter contract so other identity providers can be substituted.

**Exit criterion:** more than one AKT product consumes the same identity contract without sharing application-specific security assumptions.

## 8. Required security tests

At minimum, test:
- cross-tenant and cross-project access attempts;
- role escalation and privilege boundary failures;
- expired, revoked and rotated sessions or keys;
- token issuer/audience confusion and replay;
- agent impersonation and owner/delegation confusion;
- capability overclaiming and tool-level authorisation bypass;
- approval bypass and time-of-check/time-of-use races;
- secrets appearing in logs, AgentSON records, browser storage or agent context;
- compromised service credentials and emergency revocation;
- runtime escape, network egress and access to host credentials.

Security claims should be made only after tests and review. A successful login test is not a security assessment.

## 9. Fork and upstream maintenance policy

The public repository is a fork of Better Auth. The preferred strategy is to remain a close, maintainable fork while the integration is evaluated.

1. Preserve upstream copyright and licence notices.
2. Track the canonical upstream repository and releases.
3. Keep AKCloud adapters, examples and architecture documents outside upstream core packages wherever practical.
4. Do not imply endorsement by Better Auth or its maintainers.
5. Document every divergence and its reason.
6. Contribute generic fixes upstream where appropriate.
7. Reassess whether a fork is needed after the proof of concept.

A fork does not itself create a differentiated product. The value is the tested integration, provider-neutral contracts, governance model, operational controls and evidence workflow built around it.

## 10. Decisions still open

- Which AKCloud service owns the identity adapter?
- Is Better Auth the default identity provider, or one supported provider among several?
- Which database and deployment topology are required for the first deployment?
- Which agent-related Better Auth capabilities are stable and suitable for production?
- What is the canonical AK-PNOS principal and workload-identity schema?
- Which policy engine and credential broker will be used?
- How will identity, policy and AgentSON evidence identifiers correlate without exposing secrets or personal data?
- What is the minimum viable integration to demonstrate tenant isolation and least privilege?

## 11. Intended outcome

The goal is not to turn Better Auth into AKCloud. The goal is to avoid rebuilding mature identity functionality while keeping the distinctive engineering work in the right places:

- Better Auth provides reusable authentication and identity-management capabilities.
- AK-PNOS provides the portable control-plane contracts.
- AKCloud provides governed infrastructure operations.
- AgentSON provides execution provenance.
- AKBuild provides safer developer and build workflows.
- AKCloud Design Editor provides a user-facing design and collaboration surface.

This gives the ecosystem a coherent identity foundation without confusing authentication, authorisation, execution security and audit evidence.
