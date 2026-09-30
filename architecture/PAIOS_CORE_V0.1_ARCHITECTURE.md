# PAIOS Core v0.1 Architecture
**Status:** CANONICAL | **Version:** 0.1 | **Date:** 2026-09-30

## Executive Summary

PAIOS Core v0.1 is a lean orchestration platform centered on one primary orchestrator that coordinates reusable capabilities, deterministic services, tool integrations, approval controls, verification, and auditability.

**Design Principle:** Nothing earns the title "Agent" merely because it performs a function. An Agent earns the title only when the function demonstrably requires independent reasoning, persistent state, or asynchronous autonomous work.

---

## Canonical Execution Flow

```
USER INPUT
    ↓
PAIOS ORCHESTRATOR
    ├→ Resolve Identity & Role Context
    ├→ Evaluate Permissions & Boundaries
    ├→ Assemble Contextual Information
    ├→ Route to Required Capability(ies)
    ├→ Plan Multi-Step Operations (if necessary)
    ├→ Request Approval (if required)
    ├→ Invoke Services, Tools, Workflows
    ├→ Verify Execution Results
    ├→ Record Auditable Activity
    └→ Return Result to User
```

---

## Architecture Layers

### 1. Orchestration Layer

**Component:** PAIOS Orchestrator  
**Classification:** AGENT (keeps agent status)  
**Responsibilities:**
- Receive user intent
- Resolve relevant identity and role context
- Assemble permitted contextual information
- Determine required capability or set of capabilities
- Plan multi-step operations when necessary
- Request approval for protected actions
- Invoke services, tools, and workflows
- Verify execution results
- Return concise results to user
- Record auditable activity

**Status:** Active, foundational component. The single source of orchestration logic.

---

### 2. Identity & Context Layer

**Type:** Service Layer (NOT an agent)  
**Responsibilities:**
- Identity resolution (who is the user?)
- Role resolution (what roles do they have?)
- RBAC evaluation (what are they permitted to do?)
- Tenant context (which organization/workspace?)
- Permission boundaries (scope of access)
- Session context (current session state)
- Project context (current working project)
- Memory/context retrieval (relevant stored information)

**Status:** Foundational. Must be deterministic and fast.

---

### 3. Capability Router

**Type:** Service (NOT an agent)  
**Purpose:** Map user intent to the smallest sufficient set of capabilities without spawning unnecessary agents  
**Output:** Ordered list of capabilities needed + their execution sequence

**Status:** Deterministic routing service.

---

### 4. Capability Library

**Type:** Ability Library (reusable, modular)  
**Initial Capabilities (v0.1):**
- Research
- Knowledge Retrieval
- Email Management
- Calendar Management
- Documents
- File Management
- OCR and Vision Ingestion
- Data Extraction
- Client Intelligence
- CRM Integration
- Reporting
- Project Context
- Task Management
- Business Operations
- Creative Asset Management
- Workflow Execution
- Notifications
- Search
- Summarization
- Classification

**Architecture:**
- Each capability is a modular ability
- Capabilities do NOT have to be agents
- Capabilities may be implemented as:
  - Deterministic services
  - Tool integrations
  - Workflow orchestration
  - LLM-driven operations (when required)

**Status:** Capability library is the primary unit of extension.

---

### 5. Execution Layer

**Type:** Tool and Workflow Infrastructure (NOT agents)  
**Examples:**
- n8n (workflow automation)
- Power Automate (Microsoft automation)
- Microsoft 365 / Microsoft Graph
- SharePoint
- OneDrive
- Google Drive / Google Workspace
- Obsidian
- Databases (SQL, NoSQL)
- Local services
- External APIs

**Critical Rule:** Execution platforms are infrastructure, not agents.  
**Status:** Tool integrations and API wrappers. No agent classification.

---

### 6. Approval & Governance Layer

**Type:** Service (NOT an agent)  
**Default Policy:** HUMAN_IN_THE_LOOP  
**Responsibilities:**
- Determine whether an operation requires approval
- Present proposed action clearly
- Capture approval or rejection
- Prevent unauthorized execution
- Record authorization evidence

**Status:** Service layer. May use LLM to present options, but approval decision is human.

---

### 7. Verification Layer

**Type:** Service (NOT an agent)  
**Purpose:** Confirm that requested operations actually completed and validate resulting state before reporting success  
**Status:** Deterministic validation service.

---

### 8. Audit Layer

**Type:** Service (NOT an agent)  
**Purpose:** Record auditable activity  
**Fields Recorded:**
- User intent
- Context resolved
- Selected capability(ies)
- Tools invoked
- Authorization decision & evidence
- Execution result
- Verification result
- Errors and warnings
- Timestamps
- Session ID

**Status:** Immutable audit log.

---

## Agent Classification Policy

### When to Create an Agent:
1. Independent reasoning across multi-step objective is necessary
2. Persistent independent state is necessary
3. Meaningful lifecycle separate from orchestrator is needed
4. Asynchronous autonomous work is required
5. Component must independently observe, decide, act, and report
6. Delegated responsibility cannot be represented as deterministic service or capability

### When NOT to Create an Agent:
- Calling an API
- Searching information
- Reading email
- Reading a calendar
- Generating a report
- Running OCR
- Moving files
- Executing an n8n workflow
- Executing Power Automate
- Querying a database
- Retrieving documents
- Formatting content
- Classifying information
- Sending notifications

---

## Component Inventory

### Active Agents

| Component | Classification | Status | Notes |
|-----------|-----------------|--------|-------|
| PAIOS Orchestrator | AGENT | Active | Keeps agent status. Central orchestration logic. |
| Background Worker | SERVICE (conditional) | Conditional | Promote to agent only if asynchronous autonomous reasoning becomes necessary. |
| Governance Approval Worker | SERVICE (conditional) | Conditional | Promote only if independent governance lifecycle needed. |

### Services (Non-Agent Components)

| Service | Type | Status |
|---------|------|--------|
| Identity & Context Service | Foundation | Active |
| Capability Router | Service | Active |
| Approval Service | Governance | Active |
| Verification Service | Validation | Active |
| Audit Service | Infrastructure | Active |

### Capabilities (Not Agents)

- Research (may use external search APIs)
- Knowledge Retrieval (database queries, document search)
- Email (API wrapper)
- Calendar (API wrapper)
- File Management (filesystem + cloud storage)
- OCR & Vision (vision model API)
- Data Extraction (deterministic parsing + LLM when needed)
- CRM (API integration)
- Reporting (template + data assembly)
- Task Management (database + workflow)
- Notifications (message dispatch)
- Classification (deterministic rules + LLM when needed)

### Integrations (Not Agents)

- n8n
- Power Automate
- Microsoft 365
- Google Workspace
- Obsidian
- Databases
- External APIs

---

## MVP: PAIOS Morning Loop

**Goal:** Prove the complete orchestration model with one useful end-to-end workflow

**Trigger:** "PAIOS, what's going on?"

**Required Behavior:**
1. Identify active user and context
2. Retrieve authorized relevant information (email, calendar, tasks, notes)
3. Inspect relevant connected sources
4. Classify information into actionable vs. non-actionable context
5. Determine current priorities
6. Present recommended next actions
7. Accept approved action(s)
8. Execute action through appropriate tool or workflow
9. Verify successful execution
10. Write operation to audit trail
11. Return verified result

**Success Condition:** Complete loop operates end-to-end without manually transferring context between models or pretending unimplemented agents are operational.

---

## Constraints

1. Do not add new agents unless technically unavoidable
2. Do not preserve complexity solely because previous effort was invested
3. Do not confuse prompts with functioning software
4. Do not describe planned integrations as operational
5. Do not describe defined agents as running agents
6. Prefer deterministic software for deterministic tasks
7. Prefer capabilities over agents
8. Prefer services over autonomous reasoning where practical
9. Prefer one functioning end-to-end workflow over many partial systems
10. Preserve useful historical work through archival

---

## Definitions

**Agent:** A component with independent reasoning, persistent state, lifecycle separate from orchestrator, or requirement for asynchronous autonomous work.

**Capability:** A modular, reusable ability (Research, Email, Calendar, etc.) that may be implemented as a service, workflow, or integration.

**Service:** Deterministic, stateless operations (routing, approval, verification, audit, identity resolution).

**Integration:** External platform, API, or tool (n8n, Power Automate, Microsoft Graph, database).

**Tool:** A thin wrapper around an external capability (API client, driver, connector).

**Workflow:** Sequence of operations (n8n flow, Power Automate runbook, or orchestrated capability chain).

---

## Version History

| Version | Date | Status | Notes |
|---------|------|--------|-------|
| 0.1 | 2026-09-30 | CANONICAL | Initial PAIOS Core architecture with lean orchestration model |

