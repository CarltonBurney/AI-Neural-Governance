# PAIOS Core v0.1 Dependency Map
**Status:** REFERENCE | **Version:** 0.1 | **Last Updated:** 2026-09-30

---

## Overview

Dependency map showing how PAIOS Core v0.1 components depend on each other. Used for:
- Implementation sequencing
- Impact analysis
- Parallel work identification
- Risk assessment

---

## Orchestrator Dependencies

### PAIOS Orchestrator

**Depends On (Required):**
- Identity & Context Service
- Capability Router
- Tool Execution Service
- Verification Service
- Audit & Logging Service
- Error & Exception Service
- Approval & Governance Service

**Depends On (Indirect - via other services):**
- All capabilities
- All integrations
- Database layer
- Authentication/authorization

**Unblocked By:**
- Specific capability implementations (can use stub implementations)
- Specific integration implementations (can use mock integrations)
- Phase 2+ extended features

**Critical Path:**
- Phase 0 services must complete before Orchestrator implementation
- Orchestrator must be testable with stub capabilities

---

## Service Dependencies

### Identity & Context Service

**Depends On:**
- User database
- Role/permission database
- Session store
- Context cache

**Used By:**
- PAIOS Orchestrator (identity resolution)
- Approval & Governance Service (approver routing)
- Verification Service (permission validation)
- Tool Execution Service (auth context)

**Can Start:** Immediately (Phase 0.2)

---

### Capability Router

**Depends On:**
- Capability registry (metadata only)
- Identity & Context Service (for permission-based routing)

**Used By:**
- PAIOS Orchestrator (intent routing)

**Can Start:** After Capability Registry defined (Phase 0.1)

---

### Approval & Governance Service

**Depends On:**
- Identity & Context Service (approver identification)
- Audit & Logging Service (approval recording)

**Used By:**
- PAIOS Orchestrator (approval requests)

**Can Start:** After Identity & Context Service

---

### Verification Service

**Depends On:**
- Tool Execution Service (execution results to verify)
- Audit & Logging Service (verification logging)

**Used By:**
- PAIOS Orchestrator (result verification)

**Can Start:** After Tool Execution Service

---

### Audit & Logging Service

**Depends On:**
- Audit log database schema
- Event schema definitions

**Used By:**
- PAIOS Orchestrator
- All services
- All capabilities

**Can Start:** Immediately (Phase 0.3)

---

### Tool Execution Service

**Depends On:**
- Tool registry (metadata)
- Authentication service
- Rate limiter
- Error handling

**Used By:**
- PAIOS Orchestrator
- All capabilities

**Can Start:** After tool registry defined (Phase 1.4)

---

### Error & Exception Service

**Depends On:**
- Error classification rules

**Used By:**
- All services
- All capabilities
- PAIOS Orchestrator

**Can Start:** Immediately (Phase 0.4)

---

## Capability Dependencies

### Search Capability

**Depends On:**
- Tool Execution Service
- Search index (Elasticsearch, database)
- Query parsing

**Used By:**
- Knowledge Retrieval capability
- Research capability
- Multiple workflows

**Can Start:** After Tool Execution Service (Phase 2.2)

---

### Knowledge Retrieval Capability

**Depends On:**
- Database layer
- Search capability
- Tool Execution Service
- Identity & Context Service (permission filtering)

**Used By:**
- PAIOS Orchestrator (Morning Loop)
- Other capabilities

**Can Start:** After database and search capabilities (Phase 2.3)

---

### Classification Capability

**Depends On:**
- LLM API integration
- Classification rules engine
- Tool Execution Service

**Used By:**
- PAIOS Orchestrator (Morning Loop)
- Other capabilities

**Can Start:** After LLM integration (Phase 2.4)

---

### Email Capability

**Depends On:**
- Gmail API integration (or Exchange API)
- Tool Execution Service
- Identity & Context Service

**Used By:**
- PAIOS Orchestrator (Morning Loop)
- Notification workflows

**Can Start:** After Tool Execution Service (Phase 2.7)

---

### Calendar Capability

**Depends On:**
- Google Calendar API (or Exchange API)
- Tool Execution Service
- Identity & Context Service

**Used By:**
- PAIOS Orchestrator (Morning Loop)
- Scheduling workflows

**Can Start:** After Tool Execution Service (Phase 2.8)

---

### Task Management Capability

**Depends On:**
- Database layer (tasks table)
- Tool Execution Service
- Identity & Context Service

**Used By:**
- PAIOS Orchestrator (Morning Loop)
- Workflow automation

**Can Start:** After database setup (Phase 2.5)

---

## Integration Dependencies

### LLM API Integration

**Depends On:**
- LLM service (Claude, GPT, etc.)
- Authentication
- Tool Execution Service wrapper

**Used By:**
- Classification capability
- Summarization capability (future)
- Data extraction capability (future)
- Any capability needing complex reasoning

**Can Start:** Phase 2.4 (requires LLM service access)

---

### Database Integration

**Depends On:**
- SQL database (PostgreSQL, MySQL)
- Schema definitions
- Tool Execution Service wrapper

**Used By:**
- Knowledge Retrieval capability
- Task Management capability
- Context storage
- Audit logging

**Can Start:** Phase 2.1 (requires database instance)

---

### Gmail Integration

**Depends On:**
- Gmail API access
- OAuth2 credentials
- Tool Execution Service wrapper

**Used By:**
- Email capability
- Notification capability (future)

**Can Start:** Phase 2.7 (requires Gmail API credentials)

---

### Google Calendar Integration

**Depends On:**
- Google Calendar API access
- OAuth2 credentials
- Tool Execution Service wrapper

**Used By:**
- Calendar capability
- Scheduling workflows

**Can Start:** Phase 2.8 (requires Calendar API credentials)

---

### n8n Integration

**Depends On:**
- n8n instance (deployed)
- Workflow definitions
- Tool Execution Service wrapper

**Used By:**
- Workflow execution capability
- Business operations

**Can Start:** Phase 5.1 (requires n8n instance)

---

### Power Automate Integration

**Depends On:**
- Power Automate tenant
- Flow definitions
- Tool Execution Service wrapper

**Used By:**
- Workflow execution capability
- Microsoft 365 automation

**Can Start:** Phase 5.2 (requires Power Automate access)

---

## Critical Path Analysis

### Minimum Viable Path to First Working Feature

```
1. Project Structure (Phase 0.1) [3 days]
   ↓
2. Database Setup + Schema (Phase 2.1) [3 days]
   ↓
3. Audit Service (Phase 0.3) [3 days]
   ↓
4. Identity & Context Service (Phase 0.2) [5 days]
   ↓
5. Approval Service (Phase 0.5) [4 days]
   ↓
6. Error Service (Phase 0.4) [2 days]
   ↓
7. Tool Execution Service (Phase 1.4) [5 days]
   ↓
8. Capability Router (Phase 1.2) [4 days]
   ↓
9. Verification Service (Phase 1.3) [3 days]
   ↓
10. PAIOS Orchestrator (Phase 1.1) [8 days]
   ↓
11. Search Capability (Phase 2.2) [4 days]
   ↓
12. Knowledge Retrieval (Phase 2.3) [3 days]
    → FIRST WORKING FEATURE
```

**Estimated: 47 days minimum to first working feature (knowledge retrieval)**

### Critical Dependencies (Blocks Everything)

1. **Project structure & documentation**
2. **Database infrastructure**
3. **Identity & Context Service**
4. **Audit & Logging Service**
5. **PAIOS Orchestrator**

### Can Be Done in Parallel

Once Phase 1 services are defined:
- Gmail integration
- Calendar integration
- Classification capability
- Task management capability
- LLM API integration
- Search implementation
- Knowledge base setup

These 7 workstreams can run in parallel: ~4 days each = critical path remains ~47 days

---

## Dependency Graph (ASCII)

```
┌─────────────────────────────────────────────────────────────┐
│                    PAIOS Orchestrator                        │
└──────┬──────────────────┬──────────────────┬────────────────┘
       │                  │                  │
       ├────────────┬─────┴────────┬─────────┼──────────────┐
       │            │              │         │              │
   Identity     Capability      Tool      Verification   Error
   Context       Router      Execution    Service      Service
   Service       Service      Service
       │
       └────────────┬──────────────┬──────────────┐
                    │              │              │
                Approval      Audit & Log      Auth
                Service       Service          Service

┌──────────────────────────────────────────────────────────────┐
│                      Capabilities                             │
├──────────────────────────────────────────────────────────────┤
│ Search    Knowledge    Classification   Email    Calendar    │
│ Retrieval                                                    │
│ Tasks     Research     File Mgmt        CRM      Notification│
│ (10+ more)                                                  │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│                    Integrations                               │
├──────────────────────────────────────────────────────────────┤
│ Gmail    Calendar    Google Drive    OneDrive   SharePoint   │
│ Database  LLM API     Vision API      n8n        Power Auto  │
│ (7+ more)                                                    │
└──────────────────────────────────────────────────────────────┘
```

---

## Implementation Sequencing

### Sequential (Must Complete In Order)

1. Phase 0.1: Project structure (unblocks everything)
2. Phase 0.2: Identity & Context Service (needed by most)
3. Phase 0.3: Audit Service (needed everywhere)
4. Phase 0.4: Error Service (needed everywhere)
5. Phase 0.5: Approval Service (depends on Identity service)
6. Phase 1.4: Tool Execution Service (needed by all capabilities)
7. Phase 1.2: Capability Router (needs full registry)
8. Phase 1.3: Verification Service (needs Tool Execution)
9. Phase 1.1: Orchestrator (depends on all Phase 0-1 services)
10. Phase 3.1: Morning Loop (integration test)

### Parallel (Can Run Simultaneously)

Once Phase 1 services are defined:
- Phase 2.1: Database Integration ← can start immediately
- Phase 2.2: Search Capability ← can start after DB
- Phase 2.3: Knowledge Retrieval ← can start after Search
- Phase 2.4: Classification ← can start after LLM integration
- Phase 2.5: Task Management ← can start after DB
- Phase 2.7: Gmail ← can start after Tool Execution
- Phase 2.8: Calendar ← can start after Tool Execution

---

## Bottleneck Identification

### Development Bottlenecks

1. **Phase 0.2 (Identity & Context Service)**
   - Blocks: Orchestrator, Approval Service
   - Estimated: 5 days
   - Mitigation: Start with simplified version, enhance iteratively

2. **Phase 1.1 (PAIOS Orchestrator)**
   - Blocks: MVP testing
   - Estimated: 8 days
   - Mitigation: Implement with stub capabilities first

3. **Phase 2 Capabilities** (many needed for MVP)
   - Blocks: Morning Loop completion
   - Mitigation: Run in parallel workstreams

### External Bottlenecks

1. **API Access** (Gmail, Calendar, LLM)
   - Mitigation: Use test/sandbox APIs early, switch to production

2. **Database Schema** (must be defined early)
   - Mitigation: Start with minimal schema, evolve

3. **LLM API** (needed for classification)
   - Mitigation: Use mock LLM responses in Phase 2

---

## Version History

| Version | Date | Status | Changes |
|---------|------|--------|---------|
| 0.1 | 2026-09-30 | CURRENT | Initial dependency map with critical path analysis |

