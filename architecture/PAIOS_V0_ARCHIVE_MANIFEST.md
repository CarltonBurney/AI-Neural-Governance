# PAIOS v0 Archive Manifest
**Status:** REFERENCE | **Version:** 0.1 | **Last Updated:** 2026-09-30

## Overview

This manifest documents architectural components from previous PAIOS iterations and their disposition in PAIOS Core v0.1. Components are archived non-destructively per the non-destructive refactor rule.

**Archive Root:** `/archive/paios-agent-architecture-v0/`

**Purpose:** Preserve previous architecture as an R&D design library from which capabilities may later be promoted into agents.

---

## Archive Entries

### Multi-Agent Model Components (Archived)

The previous PAIOS architecture employed multiple specialized agents. These have been reclassified and archived.

#### A.1 Research Agent → Capability

**Original ID:** `paios-research-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/agents/research-agent/`  
**New Classification:** CAPABILITY  
**Rationale:**
- Research is a deterministic ability (search query → ranked results)
- No autonomous reasoning required
- Can be implemented as service + external search API
- No persistent state needed across research sessions

**Components Archived:**
- [ ] research-agent.md (design)
- [ ] research-agent-prompt.txt (LLM prompt)
- [ ] research-workflows.md (workflows)
- [ ] research-integration-examples.md

**Promotion Path:**
If future implementation demonstrates need for autonomous research reasoning (e.g., multi-stage hypothesis testing with independent refinement), this capability may be promoted to agent status. Archived design documents are available for reference.

---

#### A.2 Email Agent → Capability

**Original ID:** `paios-email-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/agents/email-agent/`  
**New Classification:** CAPABILITY  
**Rationale:**
- Email operations are API-driven (read/send/organize)
- No autonomous decision-making required
- Deterministic routing based on rules
- Can be implemented as tool integration

**Components Archived:**
- [ ] email-agent.md (design)
- [ ] email-agent-prompt.txt (LLM prompt)
- [ ] email-workflows.md (workflows)
- [ ] email-integration-specs.md

**Promotion Path:**
Archived design available if autonomous email analysis becomes necessary.

---

#### A.3 Calendar Agent → Capability

**Original ID:** `paios-calendar-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/agents/calendar-agent/`  
**New Classification:** CAPABILITY  
**Rationale:**
- Calendar operations are API-driven (view/create/update events)
- No autonomous scheduling decisions required
- Can be implemented as tool integration
- Human approval for scheduling conflicts

**Components Archived:**
- [ ] calendar-agent.md (design)
- [ ] calendar-agent-prompt.txt (LLM prompt)
- [ ] calendar-workflows.md (workflows)
- [ ] calendar-conflict-resolution.md

**Promotion Path:**
Archived if autonomous scheduling reasoning becomes necessary.

---

#### A.4 Document Agent → Capability

**Original ID:** `paios-document-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/agents/document-agent/`  
**New Classification:** CAPABILITY  
**Rationale:**
- Document retrieval is search/filter operation
- No autonomous reasoning needed
- Can be implemented as search capability
- Deterministic permission filtering

**Components Archived:**
- [ ] document-agent.md (design)
- [ ] document-agent-prompt.txt (LLM prompt)
- [ ] document-workflows.md (workflows)
- [ ] document-schema.md

**Promotion Path:**
Archived design available if complex document analysis becomes necessary.

---

#### A.5 Reporting Agent → Capability

**Original ID:** `paios-reporting-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/agents/reporting-agent/`  
**New Classification:** CAPABILITY  
**Rationale:**
- Report generation is template + data assembly
- No autonomous reasoning required
- Can be implemented as workflow (template + data retrieval)
- Deterministic formatting

**Components Archived:**
- [ ] reporting-agent.md (design)
- [ ] reporting-agent-prompt.txt (LLM prompt)
- [ ] report-templates.md (report definitions)
- [ ] reporting-workflows.md

**Promotion Path:**
Archived if report generation requires complex autonomous analysis.

---

#### A.6 CRM Agent → Capability

**Original ID:** `paios-crm-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/agents/crm-agent/`  
**New Classification:** CAPABILITY  
**Rationale:**
- CRM operations are API-driven
- No autonomous decision-making required
- Can be implemented as tool integration
- Human approval for significant updates

**Components Archived:**
- [ ] crm-agent.md (design)
- [ ] crm-agent-prompt.txt (LLM prompt)
- [ ] crm-workflows.md (workflows)
- [ ] crm-integration-specs.md

**Promotion Path:**
Archived if autonomous CRM reasoning becomes necessary.

---

#### A.7 OCR Agent → Capability

**Original ID:** `paios-ocr-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/agents/ocr-agent/`  
**New Classification:** CAPABILITY  
**Rationale:**
- OCR is vision API operation
- No autonomous reasoning required
- Can be implemented as tool integration
- Deterministic text extraction

**Components Archived:**
- [ ] ocr-agent.md (design)
- [ ] ocr-agent-prompt.txt (LLM prompt)
- [ ] ocr-workflows.md (workflows)

**Promotion Path:**
Archived if complex visual analysis becomes necessary.

---

#### A.8 Vision Agent → Capability

**Original ID:** `paios-vision-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/agents/vision-agent/`  
**New Classification:** CAPABILITY  
**Rationale:**
- Vision analysis is API operation
- Can be implemented as tool integration
- Deterministic image processing

**Components Archived:**
- [ ] vision-agent.md (design)
- [ ] vision-agent-prompt.txt (LLM prompt)
- [ ] vision-workflows.md (workflows)

**Promotion Path:**
Archived if autonomous visual understanding becomes necessary.

---

#### A.9 File Agent → Capability

**Original ID:** `paios-file-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/agents/file-agent/`  
**New Classification:** CAPABILITY  
**Rationale:**
- File operations are API-driven (read/write/move/delete)
- No autonomous reasoning required
- Can be implemented as tool integration
- Permission-based access control

**Components Archived:**
- [ ] file-agent.md (design)
- [ ] file-agent-prompt.txt (LLM prompt)
- [ ] file-workflows.md (workflows)
- [ ] file-permissions-model.md

**Promotion Path:**
Archived design available if autonomous file management becomes necessary.

---

#### A.10 Notification Agent → Capability

**Original ID:** `paios-notification-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/agents/notification-agent/`  
**New Classification:** CAPABILITY  
**Rationale:**
- Notifications are message dispatch operations
- No autonomous reasoning required
- Can be implemented as service + integrations
- Deterministic channel routing

**Components Archived:**
- [ ] notification-agent.md (design)
- [ ] notification-agent-prompt.txt (LLM prompt)
- [ ] notification-workflows.md (workflows)
- [ ] notification-templates.md

**Promotion Path:**
Archived if autonomous notification decisions become necessary.

---

#### A.11 Client Intelligence Agent → Capability

**Original ID:** `paios-client-intelligence-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/agents/client-intelligence-agent/`  
**New Classification:** CAPABILITY  
**Rationale:**
- Client intelligence is data aggregation + synthesis
- Can use LLM for synthesis (called from capability, not autonomous)
- Deterministic data retrieval + optional LLM analysis
- No persistent client state needed

**Components Archived:**
- [ ] client-intelligence-agent.md (design)
- [ ] client-intelligence-prompt.txt (LLM prompt)
- [ ] client-data-schema.md
- [ ] intelligence-synthesis-rules.md

**Promotion Path:**
Archived design available if autonomous client analysis becomes necessary.

---

### Tool & Platform Components (Reclassified)

The previous architecture treated some integrations as "agents." These are now correctly classified as integrations.

#### A.12 Workflow Agent → SERVICE

**Original ID:** `paios-workflow-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/agents/workflow-agent/`  
**New Classification:** SERVICE  
**Rationale:**
- Workflow orchestration is deterministic execution
- No autonomous reasoning required
- Can be implemented as service + external workflow platforms
- n8n and Power Automate handle workflow logic

**Components Archived:**
- [ ] workflow-agent.md (design)
- [ ] workflow-orchestration-model.md
- [ ] workflow-definitions.md

**Promotion Path:**
Reclassified as service. Remains available for reference.

---

#### A.13 Power Automate Agent → INTEGRATION

**Original ID:** `paios-power-automate-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/integrations/power-automate-agent/`  
**New Classification:** INTEGRATION (Tool Platform)  
**Rationale:**
- Power Automate is external workflow platform
- Not an agent; it's an execution tool
- PAIOS calls it, does not delegate autonomy to it
- Correctly classified as integration

**Components Archived:**
- [ ] power-automate-agent-design.md
- [ ] power-automate-integration-specs.md
- [ ] power-automate-example-flows.md

---

#### A.14 n8n Agent → INTEGRATION

**Original ID:** `paios-n8n-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/integrations/n8n-agent/`  
**New Classification:** INTEGRATION (Tool Platform)  
**Rationale:**
- n8n is external workflow automation platform
- Not an agent; it's an execution tool
- PAIOS calls it, does not delegate autonomy to it
- Correctly classified as integration

**Components Archived:**
- [ ] n8n-agent-design.md
- [ ] n8n-integration-specs.md
- [ ] n8n-example-workflows.md

---

#### A.15 SharePoint Agent → DATA_SOURCE

**Original ID:** `paios-sharepoint-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/integrations/sharepoint-agent/`  
**New Classification:** DATA_SOURCE (Integration)  
**Rationale:**
- SharePoint is document/content store
- Not an agent; it's a data source
- PAIOS queries it via Microsoft Graph API
- Correctly classified as data source integration

**Components Archived:**
- [ ] sharepoint-agent-design.md
- [ ] sharepoint-integration-specs.md
- [ ] sharepoint-schema-mapping.md

---

#### A.16 OneDrive Agent → DATA_SOURCE

**Original ID:** `paios-onedrive-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/integrations/onedrive-agent/`  
**New Classification:** DATA_SOURCE (Integration)  
**Rationale:**
- OneDrive is cloud storage
- Not an agent; it's a data source
- PAIOS uses Microsoft Graph API to access files
- Correctly classified as data source integration

**Components Archived:**
- [ ] onedrive-agent-design.md
- [ ] onedrive-integration-specs.md
- [ ] onedrive-schema-mapping.md

---

#### A.17 Google Drive Agent → DATA_SOURCE

**Original ID:** `paios-gdrive-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/integrations/gdrive-agent/`  
**New Classification:** DATA_SOURCE (Integration)  
**Rationale:**
- Google Drive is cloud storage
- Not an agent; it's a data source
- PAIOS uses Google Drive API to access files
- Correctly classified as data source integration

**Components Archived:**
- [ ] gdrive-agent-design.md
- [ ] gdrive-integration-specs.md
- [ ] gdrive-schema-mapping.md

---

#### A.18 Obsidian Agent → DATA_SOURCE

**Original ID:** `paios-obsidian-agent`  
**Archive Path:** `/archive/paios-agent-architecture-v0/integrations/obsidian-agent/`  
**New Classification:** DATA_SOURCE (Integration)  
**Rationale:**
- Obsidian is knowledge base/note store
- Not an agent; it's a data source
- PAIOS reads/writes notes via vault access
- Correctly classified as data source integration

**Components Archived:**
- [ ] obsidian-agent-design.md
- [ ] obsidian-integration-specs.md
- [ ] obsidian-vault-schema.md

---

### Conditional Components (Monitored for Promotion)

These components remain as services but are monitored for potential promotion to agent status if implementation experience demonstrates need.

#### A.19 Background Worker Service (Conditional)

**Original ID:** `paios-background-worker`  
**Archive Path:** `/archive/paios-agent-architecture-v0/services/background-worker/`  
**Current Classification:** SERVICE  
**Status:** CONDITIONAL  
**Promotion Criteria:**
- Promotion to AGENT requires asynchronous autonomous reasoning
- Job queue with status tracking may be sufficient for v0.1

**Components Archived:**
- [ ] background-worker-design.md
- [ ] async-job-queue-spec.md
- [ ] long-running-operation-model.md

---

#### A.20 Governance Approval Worker Service (Conditional)

**Original ID:** `paios-governance-worker`  
**Archive Path:** `/archive/paios-agent-architecture-v0/services/governance-worker/`  
**Current Classification:** SERVICE  
**Status:** CONDITIONAL  
**Promotion Criteria:**
- Promotion to AGENT requires independent governance reasoning
- Deterministic state machine may be sufficient for v0.1

**Components Archived:**
- [ ] governance-worker-design.md
- [ ] approval-state-machine-spec.md
- [ ] escalation-logic-rules.md

---

## Summary Table

| Original Component | New Classification | Archive Path | Status |
|-------------------|-------------------|--------------|--------|
| Research Agent | CAPABILITY | /archive/paios-agent-architecture-v0/agents/research-agent/ | Archived |
| Email Agent | CAPABILITY | /archive/paios-agent-architecture-v0/agents/email-agent/ | Archived |
| Calendar Agent | CAPABILITY | /archive/paios-agent-architecture-v0/agents/calendar-agent/ | Archived |
| Document Agent | CAPABILITY | /archive/paios-agent-architecture-v0/agents/document-agent/ | Archived |
| Reporting Agent | CAPABILITY | /archive/paios-agent-architecture-v0/agents/reporting-agent/ | Archived |
| CRM Agent | CAPABILITY | /archive/paios-agent-architecture-v0/agents/crm-agent/ | Archived |
| OCR Agent | CAPABILITY | /archive/paios-agent-architecture-v0/agents/ocr-agent/ | Archived |
| Vision Agent | CAPABILITY | /archive/paios-agent-architecture-v0/agents/vision-agent/ | Archived |
| File Agent | CAPABILITY | /archive/paios-agent-architecture-v0/agents/file-agent/ | Archived |
| Notification Agent | CAPABILITY | /archive/paios-agent-architecture-v0/agents/notification-agent/ | Archived |
| Client Intelligence Agent | CAPABILITY | /archive/paios-agent-architecture-v0/agents/client-intelligence-agent/ | Archived |
| Workflow Agent | SERVICE | /archive/paios-agent-architecture-v0/agents/workflow-agent/ | Archived |
| Power Automate Agent | INTEGRATION | /archive/paios-agent-architecture-v0/integrations/power-automate/ | Archived |
| n8n Agent | INTEGRATION | /archive/paios-agent-architecture-v0/integrations/n8n/ | Archived |
| SharePoint Agent | DATA_SOURCE | /archive/paios-agent-architecture-v0/integrations/sharepoint/ | Archived |
| OneDrive Agent | DATA_SOURCE | /archive/paios-agent-architecture-v0/integrations/onedrive/ | Archived |
| Google Drive Agent | DATA_SOURCE | /archive/paios-agent-architecture-v0/integrations/gdrive/ | Archived |
| Obsidian Agent | DATA_SOURCE | /archive/paios-agent-architecture-v0/integrations/obsidian/ | Archived |
| Background Worker | SERVICE | /archive/paios-agent-architecture-v0/services/background-worker/ | Conditional |
| Governance Worker | SERVICE | /archive/paios-agent-architecture-v0/services/governance-worker/ | Conditional |

---

## Archive Access & Recovery

To review archived components:

```bash
# Browse archive
ls -la /archive/paios-agent-architecture-v0/

# Read archived design
cat /archive/paios-agent-architecture-v0/agents/research-agent/research-agent.md

# Restore component for review
cp -r /archive/paios-agent-architecture-v0/agents/research-agent ~/paios-research-review/
```

---

## Promotion Process

If implementation experience suggests a capability should become an agent:

1. Document the rationale (why autonomous reasoning is necessary)
2. Read archived design documentation
3. Submit architecture review with evidence
4. Implement new agent following PAIOS agent guidelines
5. Archive new agent's initial design to `/archive/paios-core-v0.1/`
6. Update this manifest

---

## Version History

| Version | Date | Status | Changes |
|---------|------|--------|---------|
| 0.1 | 2026-09-30 | CURRENT | Initial archive manifest with 20 reclassified components |

