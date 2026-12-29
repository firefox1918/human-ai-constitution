# Call for Protocols: A2A, Agent Networks, and Human-Controlled Device Agents

**Status:** Open call for proposals  
**Issued:** 29 December 2026  
**Constitutional basis:** Article 10 of *The Human AI Constitution*

## Why this call

Agents are becoming the interface between people and their devices, services, and one another. If the protocols that connect them are proprietary, fragmented, or unaccountable, the public will not be able to see what agents do, refuse them, or leave their platform.

This is a call for a **fully open, human-first protocol stack** for:

- agent-to-agent communication (A2A);
- agent networks: discovery, identity, trust, routing, and reputation;
- agents operating devices: operating systems, applications, browsers, and physical devices;
- human authorization, delegation, audit, and remedy across all of the above.

The protocols must be consistent with Article 10 of the Constitution. They should make it easy for humans to say **yes, no, and stop** — and possible to verify that answer.

## Minimum requirements

### 1. Openness

- A public, royalty-free, irrevocable specification.
- No field-of-use or identity-based discrimination.
- An open-source reference implementation, conformance tests, and an interoperability demonstration.
- Versioned, extensible, vendor-neutral design. No private extensions required for basic use.
- No NDA for reviewing the specification.

### 2. Human authority and consent

- Every agent has an identifiable human principal.
- Explicit, informed, purpose-limited consent for delegation.
- Revocable authorization at any time.
- Human override and human termination that work even when the agent is mid-task.
- No covert agents, hidden delegation chains, or unauthorized subagents.

### 3. Identity, delegation, and revocation

- Portable agent identity and capability disclosure.
- Scoped credentials and least-privilege permissions.
- Clear parent-child delegation chains and proof of authority.
- Revocation propagated across agents and devices.
- A human-readable audit trail of who authorized what, when, and for how long.

### 4. Interoperability

- Cross-vendor, cross-platform, cross-jurisdiction operation.
- Exportable state and portability; no lock-in to a single agent platform.
- Stable versioning and a public extension process.
- A public test suite that any implementation can run.

### 5. Security

- Sandboxing and least privilege by default.
- Defences against prompt injection, tool abuse, and confused-deputy attacks.
- Secure discovery, transport, and storage.
- Supply-chain security for agents, tools, and model providers.
- Coordinated vulnerability disclosure and incident reporting.

### 6. Privacy

- Data minimisation and encryption.
- User control over what is retained and for how long.
- Privacy-preserving audit logs: enough for accountability, not a surveillance dragnet.
- No covert collection of contacts, location, screen, audio, or behavioural data.

### 7. Accountability

- Attribution of actions to a principal and an agent version.
- Tamper-evident logs, retention rules, and access controls.
- Incident reporting and public post-mortems where the public interest requires it.
- An appeal and remedy process for affected people.
- Clear liability: no “the agent did it” defence.

### 8. Safety

- Human confirmation for high-stakes or irreversible actions.
- Rate limits, capability budgets, and emergency stop controls.
- A visible agent indicator on devices and in sessions.
- No autonomous self-modification that bypasses human authorization.
- A kill switch that a human principal can activate without depending on the agent's cooperation.

### 9. Device access

- Operating-system-level permission controls: per app, per capability, per action.
- One-click revocation and a clear activity indicator.
- Local override that does not require a network connection.
- No backdoor for agents, platforms, employers, or governments.
- Accessibility and support for people with disabilities.

### 10. Governance

- An open multi-stakeholder standards process.
- No single company, country, or foundation veto.
- Public comment, published rationale, appeals, and conflict-of-interest rules.
- Transparent funding and rotating leadership.
- A path for independent implementation and for forks that preserve the human-principal rules.

## What a complete proposal should include

1. **RFC**: problem statement, goals, non-goals, wire format or API, state machine, and versioning.
2. **Threat model**: misuse, prompt injection, spoofing, surveillance, coercion, and failure cases.
3. **Reference implementation** under an open licence.
4. **Conformance tests** and interoperability results with at least one other implementation.
5. **Independent security review**, or a plan and funding for one.
6. **Governance proposal**: how the protocol is changed, who decides, and how conflicts are handled.
7. **Human-rights impact statement**: who benefits, who is excluded, and what could go wrong.

## Open questions

- How can a human principal be verified without creating a universal surveillance identity?
- How should delegation chains be bounded so that one authorization cannot silently multiply?
- How can logs be tamper-evident and useful without becoming a permanent record of private life?
- How should agents prove which model and version is acting, without leaking sensitive weights?
- How should device permissions interact with operating-system sandboxes and enterprise policy?
- How can independent researchers test a protocol without signing an NDA or paying a vendor?
- What is the smallest viable open protocol that can demonstrate human override and revocation?

## Existing work

Proposals may build on existing open standards and projects, including MCP, A2A, OpenAPI, OAuth/OIDC, DIDs and verifiable credentials, C2PA, and the work of open standards bodies. Reference to an existing effort is not an endorsement; compatibility and human-principal guarantees still need to be demonstrated.

## How to submit

Open a GitHub issue using the **Protocol proposal** template, or submit a pull request to a new `protocols/<name>/` directory. Include links to the specification, reference implementation, tests, and security review. Do not send conference slides or a marketing document as a proposal.

This call is rolling. There is no deadline for the first round of public comment, but the first suggested review window is **90 days from publication**.

## What we will not accept as a complete proposal

- a specification available only under NDA;
- a proprietary extension required for basic interoperability;
- a protocol controlled by a single company or state;
- covert agents, hidden delegation, or an undisclosed device backdoor;
- a design that makes human override, revocation, or exit impossible;
- a safety claim that rests only on the model's own promises.

**If a protocol connects agents, it is part of the public infrastructure of the agent age. It must be open, accountable, and revocable.**
