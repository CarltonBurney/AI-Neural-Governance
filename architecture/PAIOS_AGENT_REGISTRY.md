# PAIOS Agent Registry
**Status:** CANONICAL | **Version:** 0.1 | **Last Updated:** 2026-09-30

## Overview

Agent registry for PAIOS Core v0.1. Lists all agent-classified components with their classification rationale, responsibilities, lifecycle, and status.

**Classification Standard:** A component is an Agent when it requires independent reasoning, persistent state, lifecycle separation, or asynchronous autonomous capability.

---

## Active Agents

### 1. PAIOS Orchestrator

**UUID:** `paios-orchestrator-001`  
**Status:** ACTIVE | FOUNDATIONAL  
**Classification:** AGENT (retained)

#### Rationale for Agent Classification:
- Receives and interprets user intent (independent reasoning required)
- Maintains session and context state across interactions (persistent state)
- Coordinates multiple capabilities based on conditional logic
- Manages approval workflows asynchronously
- Has its own lifecycle independent from individual capabilities
- Must autonomously observe user input, decide on capability sequence, orchestrate execution, and report results

#### Responsibilities:
1. Parse user intent
2. Resolve identity and role context
3. Assemble authorized contextual information
4. Route to required capabilities
5. Plan multi-step operations
6. Request approval when required
7. Invoke services and tools
8. Verify results
9. Record audit trail
10. Return results to user

#### Interfaces:
- **Input:** User intent (text, structured request)
- **Output:** Verified result + audit record
- **Context:** Identity, role, permissions, session state
- **Integrations:** All services, capabilities, tools

#### Lifecycle:
- Initiated on user request
- Persists for session duration
- May coordinate multiple sequential operations
- Terminates when session ends or user requests exit

#### Implementation Status:
- [ ] Designed
- [ ] Partially implemented
- [ ] Fully implemented

#### Dependencies:
- Identity & Context Service
- Capability Router
- All capabilities
- Approval Service
- Verification Service
- Audit Service

---

### 2. Background Worker

**UUID:** `paios-worker-background-001`  
**Status:** CONDITIONAL | NOT YET PROMOTED  
**Classification:** SERVICE (default) → AGENT (if needed)

#### Current Classification: SERVICE

**Rationale:**
Background operations can be handled as deterministic job queue with status tracking. Autonomy is not required for v0.1.

#### Promotion Criteria:
Promote to Agent if ANY of these become necessary:
- Background operations require independent reasoning about retry logic
- Asynchronous work needs persistent state across invocations
- Background operations must independently handle failures and escalations
- Long-lived workflows need to observe external state changes autonomously

#### Responsibilities (if promoted):
- Manage asynchronous capability execution
- Handle retries and backoff
- Manage long-running operations
- Report progress and completion

#### Current Status:
- [ ] In use
- [x] Not required for MVP
- [ ] Candidate for future promotion

---

### 3. Governance Approval Worker

**UUID:** `paios-worker-governance-001`  
**Status:** CONDITIONAL | NOT YET PROMOTED  
**Classification:** SERVICE (default) → AGENT (if needed)

#### Current Classification: SERVICE

**Rationale:**
Approval workflow can be handled as deterministic state machine with human decision points. Agent autonomy not required for v0.1.

#### Promotion Criteria:
Promote to Agent if ANY of these become necessary:
- Approval decisions require independent governance reasoning
- Escalation logic requires autonomous judgment
- Compliance checks need continuous autonomous monitoring
- Approval service needs persistent state independent from orchestrator

#### Responsibilities (if promoted):
- Evaluate approval requirements
- Route to appropriate approvers
- Manage approval workflow state
- Escalate on timeout or disagreement
- Record governance decisions

#### Current Status:
- [ ] In use
- [x] Not required for MVP
- [ ] Candidate for future promotion

---

## Reclassification Summary

| Previous Classification | New Classification | Rationale |
|------------------------|-------------------|-----------|
| Research Agent | CAPABILITY | Function can be handled as modular ability with deterministic service backend |
| Email Agent | CAPABILITY | Email operations are API-driven, not autonomous reasoning tasks |
| Calendar Agent | CAPABILITY | Calendar operations are API-driven, not autonomous reasoning tasks |
| Document Agent | CAPABILITY | Document retrieval is deterministic search + retrieval, not agent-level reasoning |
| Reporting Agent | CAPABILITY | Report generation is template + data assembly, not autonomous reasoning |
| Workflow Agent | SERVICE | Workflow orchestration is deterministic execution, not independent reasoning |
| n8n Integration | INTEGRATION | n8n is external tool platform, not an agent |
| Power Automate Integration | INTEGRATION | Power Automate is external tool platform, not an agent |
| SharePoint Agent | DATA_SOURCE | SharePoint is data/document store, not an agent |
| OneDrive Agent | DATA_SOURCE | OneDrive is cloud storage, not an agent |
| Google Drive Agent | DATA_SOURCE | Google Drive is cloud storage, not an agent |

---

## Agent Lifecycle Model

```
DESIGN → PROTOTYPE → IMPLEMENT → VALIDATE → PRODUCTION
                                     ↑
                            Feedback Loop
```

Only components that genuinely require autonomous reasoning remain in the AGENT classification.

---

## Constraints for v0.1

1. No new agents without explicit approval from architecture review
2. Existing service components cannot become agents without rationale
3. Agents must have clearly defined interfaces and lifecycle
4. Agents must be testable and verifiable
5. Agents must participate in audit trail

---

## Future Agent Candidates

Monitored for potential agent promotion if implementation experience demonstrates need for autonomy:

- Long-running workflow manager (if complex conditional logic emerges)
- Cross-capability dependency resolver (if multi-capability coordination becomes complex)
- Anomaly detector (if pattern-based autonomous observation becomes necessary)

---

## Version History

| Version | Date | Status | Changes |
|---------|------|--------|---------|
| 0.1 | 2026-09-30 | CURRENT | Initial registry. Only PAIOS Orchestrator retained as agent. Background and Governance workers classified as services. |

