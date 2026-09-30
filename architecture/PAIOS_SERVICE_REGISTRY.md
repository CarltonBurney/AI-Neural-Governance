# PAIOS Service Registry
**Status:** CANONICAL | **Version:** 0.1 | **Last Updated:** 2026-09-30

## Overview

Service registry defines deterministic, stateless operations that support PAIOS orchestration. These are NOT agents. Services provide infrastructure, routing, validation, and governance.

**Architecture Principle:** Services are the backbone of orchestration, enabling the orchestrator to remain focused on intent and coordination.

---

## Core Infrastructure Services

### 1. Identity & Context Service

**ID:** `svc-identity-context-001`  
**Status:** PLANNED | MVP: Required  
**Type:** Foundation Service  
**Priority:** CRITICAL

#### Responsibilities:
1. Identity resolution (who is the user?)
2. Role resolution (what roles?)
3. RBAC evaluation (permissions?)
4. Tenant context (which organization?)
5. Permission boundaries (scope)
6. Session context (current session state)
7. Project context (current project)
8. Memory/context retrieval (relevant stored information)

#### Interface:
- **Input:** User ID, session ID, context query
- **Output:** User profile, roles, permissions, context

#### Implementation:
- [ ] User store connection
- [ ] Role database
- [ ] Permission matrix
- [ ] Session store
- [ ] Context cache

#### Dependencies:
- User database
- Role/permission store
- Session manager
- Context store

---

### 2. Capability Router

**ID:** `svc-capability-router-001`  
**Status:** PLANNED | MVP: Required  
**Type:** Routing Service  
**Priority:** CRITICAL

#### Responsibilities:
1. Parse user intent
2. Identify required capabilities
3. Order capabilities by dependency
4. Validate capability availability
5. Plan multi-step operations
6. Return execution plan

#### Interface:
- **Input:** User intent, context
- **Output:** Ordered list of capabilities + execution sequence

#### Implementation:
- [ ] Intent parser
- [ ] Capability matcher
- [ ] Dependency resolver
- [ ] Availability checker
- [ ] Plan builder

#### Dependencies:
- Capability registry
- Capability availability service
- Intent parser (may use LLM)

---

### 3. Approval & Governance Service

**ID:** `svc-approval-governance-001`  
**Status:** PLANNED | MVP: Required  
**Type:** Governance Service  
**Priority:** HIGH

#### Responsibilities:
1. Evaluate approval requirements
2. Determine approver(s)
3. Present action for approval
4. Capture approval decision
5. Handle escalation/timeout
6. Record authorization evidence
7. Prevent unauthorized execution

#### Configuration:
```json
{
  "default_policy": "HUMAN_IN_THE_LOOP",
  "approval_rules": {
    "data_deletion": { "requires": "manager_approval", "timeout": 3600 },
    "high_risk_operation": { "requires": "compliance_approval", "timeout": 7200 },
    "sensitive_access": { "requires": "security_approval", "timeout": 1800 }
  }
}
```

#### Interface:
- **Input:** Proposed action, context, risk level
- **Output:** Approval decision + evidence

#### Implementation:
- [ ] Rule engine
- [ ] Approver routing
- [ ] Human interface
- [ ] Timeout handler
- [ ] Evidence recorder

#### Dependencies:
- Approval rules engine
- Approver directory
- Human interface
- Audit store

---

### 4. Verification Service

**ID:** `svc-verification-001`  
**Status:** PLANNED | MVP: Required  
**Type:** Validation Service  
**Priority:** HIGH

#### Responsibilities:
1. Validate execution result
2. Confirm operation completion
3. Check result validity
4. Detect partial failures
5. Validate resulting state
6. Report verification result

#### Interface:
- **Input:** Operation, expected result, actual result
- **Output:** Verification status (success/partial/failed)

#### Implementation:
- [ ] Result validator
- [ ] State checker
- [ ] Partial failure detector
- [ ] Report generator

#### Dependencies:
- Operation definitions
- State validators
- Result parsers

---

### 5. Audit & Logging Service

**ID:** `svc-audit-001`  
**Status:** PLANNED | MVP: Required  
**Type:** Infrastructure Service  
**Priority:** HIGH

#### Responsibilities:
1. Record all operations
2. Track user intent
3. Log context resolved
4. Record capabilities used
5. Document tools invoked
6. Record authorization decisions
7. Log execution results
8. Record verification results
9. Track errors/warnings
10. Maintain immutable audit trail

#### Audit Record Schema:
```json
{
  "timestamp": "ISO-8601",
  "session_id": "string",
  "user_id": "string",
  "user_roles": ["string"],
  "tenant_id": "string",
  "intent": "string",
  "context_resolved": {},
  "capabilities_routed": ["string"],
  "approval_required": boolean,
  "approval_decision": "string",
  "approval_by": "string",
  "tools_invoked": ["string"],
  "execution_result": "success|partial|failed",
  "verification_result": "success|partial|failed",
  "errors": ["string"],
  "warnings": ["string"]
}
```

#### Interface:
- **Input:** Audit event
- **Output:** Audit record ID

#### Implementation:
- [ ] Event collector
- [ ] Record schema
- [ ] Immutable storage
- [ ] Query interface
- [ ] Retention policy

#### Dependencies:
- Audit store (immutable)
- Event schema
- Retention policies

---

### 6. Tool Execution Service

**ID:** `svc-tool-execution-001`  
**Status:** PLANNED | MVP: Required  
**Type:** Execution Service  
**Priority:** CRITICAL

#### Responsibilities:
1. Invoke external tools/APIs
2. Handle authentication
3. Manage rate limiting
4. Handle retries
5. Parse results
6. Handle errors
7. Report execution status

#### Supported Platforms:
- n8n
- Power Automate
- Microsoft Graph
- Google Workspace
- Databases
- Custom APIs

#### Interface:
- **Input:** Tool ID, parameters, auth context
- **Output:** Tool result + status

#### Implementation:
- [ ] Tool registry
- [ ] Auth handler
- [ ] Rate limiter
- [ ] Retry logic
- [ ] Error handler
- [ ] Result parser

#### Dependencies:
- Tool registry
- Auth service
- External APIs/tools

---

## Integration Services

### 7. n8n Integration Service

**ID:** `svc-n8n-integration-001`  
**Status:** PLANNED | MVP: Phase 2  
**Type:** Integration Service

#### Responsibilities:
- Trigger n8n workflows
- Monitor execution
- Retrieve results
- Handle errors

#### Interface:
- **Input:** Workflow ID, trigger data
- **Output:** Workflow execution result

---

### 8. Power Automate Integration Service

**ID:** `svc-powerautomate-integration-001`  
**Status:** PLANNED | MVP: Phase 2  
**Type:** Integration Service

#### Responsibilities:
- Trigger Power Automate flows
- Monitor execution
- Retrieve results
- Handle errors

#### Interface:
- **Input:** Flow ID, trigger data
- **Output:** Flow execution result

---

## Supporting Services

### 9. Notification Service

**ID:** `svc-notifications-001`  
**Status:** PLANNED | MVP: Desirable  
**Type:** Communication Service

#### Responsibilities:
1. Format notifications
2. Route to channels
3. Track delivery
4. Handle retries

#### Supported Channels:
- Email
- Slack
- SMS (phase 2)
- Teams (phase 2)

#### Interface:
- **Input:** Notification content, channel, recipients
- **Output:** Delivery status

---

### 10. Error & Exception Service

**ID:** `svc-error-handling-001`  
**Status:** PLANNED | MVP: Required  
**Type:** Error Handling Service

#### Responsibilities:
1. Categorize errors
2. Determine recovery strategy
3. Escalate critical errors
4. Log for troubleshooting
5. Notify relevant parties

#### Error Categories:
- Transient errors (retry)
- Configuration errors (escalate)
- Authorization errors (escalate)
- Data errors (validate, fallback)
- Integration errors (retry, escalate)

#### Interface:
- **Input:** Error, context
- **Output:** Recovery strategy

---

### 11. Cache Service

**ID:** `svc-cache-001`  
**Status:** PLANNED | MVP: Phase 2  
**Type:** Performance Service

#### Responsibilities:
1. Cache frequently accessed data
2. Manage cache TTL
3. Invalidate on updates
4. Reduce external API calls

#### Cached Data Types:
- User profiles
- Role/permission matrices
- Capability registries
- Recent queries

---

### 12. Rate Limiting Service

**ID:** `svc-rate-limit-001`  
**Status:** PLANNED | MVP: Phase 2  
**Type:** Protection Service

#### Responsibilities:
1. Enforce rate limits
2. Handle quota management
3. Queue requests
4. Report limit status

#### Limit Types:
- Per-user rate limits
- Per-API rate limits
- Concurrent operation limits

---

## Service Status Summary

| Service | Status | MVP Priority | Type |
|---------|--------|--------------|------|
| Identity & Context | PLANNED | Required | Foundation |
| Capability Router | PLANNED | Required | Routing |
| Approval & Governance | PLANNED | Required | Governance |
| Verification | PLANNED | Required | Validation |
| Audit & Logging | PLANNED | Required | Infrastructure |
| Tool Execution | PLANNED | Required | Execution |
| n8n Integration | PLANNED | Phase 2 | Integration |
| Power Automate Integration | PLANNED | Phase 2 | Integration |
| Notifications | PLANNED | Desirable | Communication |
| Error & Exception | PLANNED | Required | Error Handling |
| Cache | PLANNED | Phase 2 | Performance |
| Rate Limiting | PLANNED | Phase 2 | Protection |

---

## Service Interaction Model

```
USER REQUEST
    ↓
Identity & Context Service ← Determines who, their roles, permissions
    ↓
Capability Router ← Plans execution sequence
    ↓
Approval & Governance Service ← Requests approval if needed
    ↓
Tool Execution Service ← Executes capabilities/tools
    ↓
Verification Service ← Validates results
    ↓
Audit & Logging Service ← Records everything
    ↓
Result to User
```

---

## Design Principles

1. **Stateless:** Services do not maintain state between requests
2. **Deterministic:** Same input always produces same output
3. **Composable:** Services can be combined without coupling
4. **Observable:** All operations are logged and auditable
5. **Resilient:** Services handle errors gracefully
6. **Scalable:** Services can be independently scaled

---

## Version History

| Version | Date | Status | Changes |
|---------|------|--------|---------|
| 0.1 | 2026-09-30 | CURRENT | Initial registry with 12 services for PAIOS Core v0.1 |

