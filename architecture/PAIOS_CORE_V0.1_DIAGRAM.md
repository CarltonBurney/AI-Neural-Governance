# PAIOS Core v0.1 Architecture Diagram

## System Architecture Overview

```mermaid
graph TB
    USER["👤 USER<br/>Intent Input"]
    
    ORCH["🎯 PAIOS ORCHESTRATOR<br/>(Agent - Central Intelligence)"]
    
    IDCTX["🔐 Identity & Context<br/>Service"]
    ROUTER["🛣️ Capability Router<br/>Service"]
    APPROVAL["✅ Approval & Governance<br/>Service"]
    VERIFY["✔️ Verification<br/>Service"]
    AUDIT["📝 Audit & Logging<br/>Service"]
    ERROR["⚠️ Error & Exception<br/>Service"]
    TOOL["🔧 Tool Execution<br/>Service"]
    
    CAPABILITIES["📚 Capability Library"]
    CAP1["Research"]
    CAP2["Knowledge Retrieval"]
    CAP3["Email Management"]
    CAP4["Calendar Management"]
    CAP5["Classification"]
    CAP6["Task Management"]
    CAP_MORE["+ 14 More Capabilities"]
    
    INTEGRATIONS["🌐 Integration Layer"]
    INT1["Gmail / Exchange"]
    INT2["Google Calendar"]
    INT3["Google Drive / OneDrive"]
    INT4["Database"]
    INT5["LLM APIs"]
    INT6["n8n / Power Automate"]
    INT_MORE["+ 11 More Integrations"]
    
    RESULT["📊 Verified Result<br/>+ Audit Trail"]
    
    USER -->|Intent| ORCH
    
    ORCH -->|Get Context| IDCTX
    ORCH -->|Route Intent| ROUTER
    ORCH -->|Request Approval| APPROVAL
    ORCH -->|Execute Tools| TOOL
    ORCH -->|Verify Result| VERIFY
    ORCH -->|Log Activity| AUDIT
    ORCH -->|Handle Errors| ERROR
    
    IDCTX -->|Permissions, Roles| ORCH
    ROUTER -->|Capability Plan| ORCH
    APPROVAL -->|Approval Decision| ORCH
    VERIFY -->|Verification Status| ORCH
    AUDIT -->|Logged| ORCH
    ERROR -->|Recovery Action| ORCH
    
    TOOL -->|Invoke| CAPABILITIES
    CAPABILITIES -->|Use| INTEGRATIONS
    
    CAPABILITIES --> CAP1
    CAPABILITIES --> CAP2
    CAPABILITIES --> CAP3
    CAPABILITIES --> CAP4
    CAPABILITIES --> CAP5
    CAPABILITIES --> CAP6
    CAPABILITIES --> CAP_MORE
    
    INTEGRATIONS --> INT1
    INTEGRATIONS --> INT2
    INTEGRATIONS --> INT3
    INTEGRATIONS --> INT4
    INTEGRATIONS --> INT5
    INTEGRATIONS --> INT6
    INTEGRATIONS --> INT_MORE
    
    ORCH -->|Result| RESULT
    RESULT -->|Response| USER
    
    style ORCH fill:#ff6b6b,stroke:#c92a2a,stroke-width:3px,color:#fff
    style IDCTX fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style ROUTER fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style APPROVAL fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style VERIFY fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style AUDIT fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style ERROR fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style TOOL fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style CAPABILITIES fill:#51cf66,stroke:#2f9e44,stroke-width:2px
    style INTEGRATIONS fill:#ffd43b,stroke:#f59f00,stroke-width:2px
    style USER fill:#a8e6cf,stroke:#51cf66,stroke-width:2px
    style RESULT fill:#a8e6cf,stroke:#51cf66,stroke-width:2px
```

---

## Execution Flow Detail

```mermaid
graph TB
    START["User Sends Intent"]
    
    STEP1["1. ORCHESTRATOR<br/>Receives Intent"]
    STEP2["2. IDENTITY SERVICE<br/>Resolves User Context"]
    STEP3["3. ROUTER<br/>Plans Capability Sequence"]
    STEP4["4. APPROVAL<br/>Requests Permission if Needed"]
    STEP5["5. TOOL EXEC<br/>Invokes Capabilities"]
    STEP6["6. CAPABILITIES<br/>Execute via Integrations"]
    STEP7["7. VERIFY<br/>Validates Results"]
    STEP8["8. AUDIT<br/>Records Activity"]
    STEP9["9. ORCHESTRATOR<br/>Returns Result"]
    
    START --> STEP1
    STEP1 --> STEP2
    STEP2 --> STEP3
    STEP3 --> STEP4
    STEP4 -->|Approved| STEP5
    STEP4 -->|Denied| REJECT["Request Rejected"]
    STEP5 --> STEP6
    STEP6 --> STEP7
    STEP7 -->|Valid| STEP8
    STEP7 -->|Invalid| ERROR["Error Handling"]
    STEP8 --> STEP9
    ERROR --> STEP9
    REJECT --> STEP9
    
    style STEP1 fill:#ff6b6b,stroke:#c92a2a,stroke-width:2px,color:#fff
    style STEP2 fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style STEP3 fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style STEP4 fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style STEP5 fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style STEP6 fill:#51cf66,stroke:#2f9e44,stroke-width:2px
    style STEP7 fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style STEP8 fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style STEP9 fill:#ff6b6b,stroke:#c92a2a,stroke-width:2px,color:#fff
    style ERROR fill:#ff8a80,stroke:#d32f2f,stroke-width:2px,color:#fff
    style REJECT fill:#ff8a80,stroke:#d32f2f,stroke-width:2px,color:#fff
```

---

## Service Layer Dependencies

```mermaid
graph LR
    ORCH["PAIOS<br/>Orchestrator"]
    
    IDCTX["Identity &<br/>Context"]
    ROUTER["Capability<br/>Router"]
    TOOL["Tool<br/>Execution"]
    VERIFY["Verification"]
    APPROVAL["Approval &<br/>Governance"]
    AUDIT["Audit &<br/>Logging"]
    ERROR["Error &<br/>Exception"]
    
    ORCH --> IDCTX
    ORCH --> ROUTER
    ORCH --> TOOL
    ORCH --> VERIFY
    ORCH --> APPROVAL
    ORCH --> AUDIT
    ORCH --> ERROR
    
    APPROVAL --> IDCTX
    VERIFY --> AUDIT
    TOOL --> ERROR
    
    style ORCH fill:#ff6b6b,stroke:#c92a2a,stroke-width:3px,color:#fff
    style IDCTX fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style ROUTER fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style TOOL fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style VERIFY fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style APPROVAL fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style AUDIT fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style ERROR fill:#4dabf7,stroke:#1971c2,stroke-width:2px
```

---

## Capability Composition Example

### Morning Loop Example

```mermaid
graph TB
    USER["User:<br/>PAIOS, what's going on?"]
    
    ORCH["PAIOS Orchestrator"]
    
    GATHER["Gather Phase"]
    EMAIL["Email<br/>Capability"]
    CALENDAR["Calendar<br/>Capability"]
    TASKS["Task Management<br/>Capability"]
    
    ANALYZE["Analyze Phase"]
    CLASSIFY["Classification<br/>Capability"]
    SEARCH["Search<br/>Capability"]
    RETRIEVE["Knowledge<br/>Retrieval"]
    
    PRESENT["Present Phase"]
    FORMAT["Format<br/>Results"]
    
    DECIDE["Decision Phase"]
    APPROVE["Approval<br/>Service"]
    
    EXECUTE["Execute Phase"]
    ACTION["Execute<br/>Selected<br/>Action"]
    
    VERIFY["Verify Phase"]
    CHECK["Verification<br/>Service"]
    
    AUDIT["Audit Phase"]
    LOG["Audit<br/>Service"]
    
    RESULT["Return Result<br/>to User"]
    
    USER --> ORCH
    
    ORCH --> GATHER
    GATHER --> EMAIL
    GATHER --> CALENDAR
    GATHER --> TASKS
    
    EMAIL --> ANALYZE
    CALENDAR --> ANALYZE
    TASKS --> ANALYZE
    
    ANALYZE --> CLASSIFY
    ANALYZE --> SEARCH
    ANALYZE --> RETRIEVE
    
    CLASSIFY --> PRESENT
    SEARCH --> PRESENT
    RETRIEVE --> PRESENT
    
    PRESENT --> FORMAT
    FORMAT --> DECIDE
    
    DECIDE --> APPROVE
    APPROVE -->|Approved| EXECUTE
    APPROVE -->|Denied| RESULT
    
    EXECUTE --> ACTION
    ACTION --> VERIFY
    
    VERIFY --> CHECK
    CHECK --> AUDIT
    
    AUDIT --> LOG
    LOG --> RESULT
    
    RESULT --> USER
    
    style USER fill:#a8e6cf,stroke:#51cf66,stroke-width:2px
    style ORCH fill:#ff6b6b,stroke:#c92a2a,stroke-width:3px,color:#fff
    style GATHER fill:#fff4e6,stroke:#ff922b,stroke-width:2px
    style ANALYZE fill:#fff4e6,stroke:#ff922b,stroke-width:2px
    style PRESENT fill:#fff4e6,stroke:#ff922b,stroke-width:2px
    style DECIDE fill:#fff4e6,stroke:#ff922b,stroke-width:2px
    style EXECUTE fill:#fff4e6,stroke:#ff922b,stroke-width:2px
    style VERIFY fill:#fff4e6,stroke:#ff922b,stroke-width:2px
    style AUDIT fill:#fff4e6,stroke:#ff922b,stroke-width:2px
    style EMAIL fill:#51cf66,stroke:#2f9e44,stroke-width:2px
    style CALENDAR fill:#51cf66,stroke:#2f9e44,stroke-width:2px
    style TASKS fill:#51cf66,stroke:#2f9e44,stroke-width:2px
    style CLASSIFY fill:#51cf66,stroke:#2f9e44,stroke-width:2px
    style SEARCH fill:#51cf66,stroke:#2f9e44,stroke-width:2px
    style RETRIEVE fill:#51cf66,stroke:#2f9e44,stroke-width:2px
    style APPROVE fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style CHECK fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style LOG fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style RESULT fill:#a8e6cf,stroke:#51cf66,stroke-width:2px
```

---

## Classification: Agent vs. Service vs. Capability vs. Integration

```mermaid
graph TB
    ALL["PAIOS Components"]
    
    ALL -->|Has autonomous reasoning?<br/>Persistent state?<br/>Lifecycle?| AGENT["✅ AGENT<br/><br/>PAIOS Orchestrator<br/><br/>- Independent reasoning<br/>- Session state<br/>- Coordinates work"]
    
    ALL -->|Deterministic logic?<br/>Stateless?| SERVICE["🔧 SERVICE<br/><br/>Identity, Router, Approval,<br/>Verification, Audit, etc.<br/><br/>- Infrastructure<br/>- Support functions<br/>- No autonomy"]
    
    ALL -->|Domain capability?<br/>Reusable ability?| CAPABILITY["📚 CAPABILITY<br/><br/>Research, Email, Calendar,<br/>Classification, etc.<br/><br/>- Modular abilities<br/>- Composable<br/>- Not autonomous"]
    
    ALL -->|External platform?<br/>Tool or service?| INTEGRATION["🌐 INTEGRATION<br/><br/>Gmail, Google Drive, n8n,<br/>Power Automate, etc.<br/><br/>- Infrastructure<br/>- External platforms<br/>- Not agents"]
    
    style ALL fill:#ffd43b,stroke:#f59f00,stroke-width:2px
    style AGENT fill:#ff6b6b,stroke:#c92a2a,stroke-width:2px,color:#fff
    style SERVICE fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style CAPABILITY fill:#51cf66,stroke:#2f9e44,stroke-width:2px
    style INTEGRATION fill:#ffd43b,stroke:#f59f00,stroke-width:2px
```

---

## Version History

| Version | Date | Status |
|---------|------|--------|
| 0.1 | 2026-09-30 | CURRENT |

