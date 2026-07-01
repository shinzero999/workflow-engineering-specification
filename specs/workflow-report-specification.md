\# Workflow Report Specification



> Version: 1.0.0

>

> Status: Draft

>

> Part of the Workflow Engineering Specification (WES)



\---



\# 1. Introduction



The Workflow Report is the canonical representation of a software workflow.



It serves as the standard interface between all WES specifications.



Every core specification MUST consume or produce a Workflow Report according to this specification.



The Workflow Report is implementation-independent.



It represents engineering knowledge rather than source code.



\---



\# 2. Goals



The Workflow Report has four primary goals.



\- Describe how a system currently behaves.

\- Capture engineering knowledge in a structured form.

\- Provide a common interface between WES specifications.

\- Enable reproducible workflow analysis.



\---



\# 3. Non-Goals



The Workflow Report does NOT:



\- evaluate architecture

\- suggest improvements

\- rank code quality

\- prescribe implementation



Those responsibilities belong to other specifications.



\---



\# 4. Normative Language



The key words



\*\*MUST\*\*



\*\*MUST NOT\*\*



\*\*SHOULD\*\*



\*\*SHOULD NOT\*\*



\*\*MAY\*\*



are to be interpreted as described in RFC 2119.



\---



\# 5. Workflow Report Structure



Every Workflow Report MUST contain the following sections.



```

Workflow Report



├── Metadata

├── Workflow

├── Responsibilities

├── States

├── Boundaries

├── External Systems

├── Guarantees

├── Unknowns

├── Evidence

└── Summary

```



No mandatory section may be omitted.



\---



\# 6. Metadata



\## WR-001



A Workflow Report MUST define metadata.



Minimum fields:



\- Report Version

\- Specification Version

\- Analysis Date

\- Analyzer

\- Target System



Example



```

Report Version



1.0



Analyzer



ChatGPT



Target



Chat Service

```



\---



\# 7. Workflow



\## WR-002



A Workflow MUST represent responsibilities.



A Workflow MUST NOT describe implementation details.



Good



```

Load Conversation

```



Bad



```

conversationRepository.findById()

```



\---



\## WR-003



Workflow steps MUST be ordered.



Each step represents one logical responsibility.



\---



\## WR-004



Workflow steps SHOULD be concise.



Recommended:



2–10 words.



\---



\## WR-005



Workflow steps MUST describe intent.



Good



```

Persist Conversation

```



Bad



```

Update DynamoDB Item

```



\---



\# 8. Responsibilities



Each workflow step MUST have exactly one responsibility.



Responsibilities describe



why



a step exists.



They do not describe



how



the step is implemented.



Each responsibility MUST contain:



\- Name

\- Purpose

\- Inputs

\- Outputs

\- Guarantees

\- Evidence

\- Confidence



\---



\## WR-006



Purpose MUST be implementation independent.



Good



```

Prepare Conversation History

```



Bad



```

Sort messages and remove duplicates

```



\---



\## WR-007



Confidence MUST be reported.



Allowed values:



High



Medium



Low



Unknown



Confidence reflects certainty of analysis,



not software quality.



\---



\# 9. States



\## WR-008



A Workflow Report MUST identify significant system states.



States represent observable conditions of the system.



Examples



```

Conversation Loaded



History Prepared



Waiting for External Service



Completed



Failed

```



\---



\## WR-009



States MUST describe conditions,



not operations.



Good



```

History Prepared

```



Bad



```

Prepare History

```



\---



\# 10. Boundaries



\## WR-010



Workflow boundaries MUST identify responsibility transitions.



Typical examples include:



Authentication



Validation



Persistence



Business Logic



Messaging



Streaming



External Communication



\---



\# 11. External Systems



\## WR-011



Every interaction with an external system MUST be recorded.



Examples



Database



Queue



Filesystem



OpenAI



AWS



HTTP API



Redis



\---



\# 12. Guarantees



\## WR-012



Every responsibility MUST define its guarantees.



Guarantees describe what is true after successful completion.



Example



```

Conversation exists.



Conversation history has been loaded.



Deleted conversations have been excluded.

```



Guarantees MUST be observable.



\---



\# 13. Unknowns



\## WR-013



Unknown observations MUST be reported explicitly.



Unknown MUST be preferred over assumptions.



Example



```

Retry strategy



Unknown



Reason



No observable implementation.

```



\---



\# 14. Evidence



\## WR-014



Every responsibility SHOULD provide evidence.



Evidence MAY include:



\- Source files

\- Classes

\- Functions

\- Design documents

\- Sequence diagrams



Evidence is informative.



Responsibilities remain implementation independent.



\---



\# 15. Summary



\## WR-015



Every Workflow Report MUST conclude with a summary containing:



\- Total workflow steps

\- Total responsibilities

\- Total states

\- Total boundaries

\- Total external systems

\- Total unknowns



\---



\# 16. Quality Gates



A Workflow Report is considered complete when:



\- Every workflow step has a responsibility.

\- Every responsibility has guarantees.

\- Every guarantee is observable.

\- Every unknown is explicitly recorded.

\- Every workflow boundary is identified.

\- Every external dependency is listed.

\- Evidence exists for all major responsibilities.



\---



\# 17. Versioning



Workflow Reports SHALL follow Semantic Versioning.



Major versions indicate breaking structural changes.



Minor versions indicate new optional sections.



Patch versions indicate editorial corrections.



\---



\# 18. Compliance



A report is WES compliant if all mandatory requirements defined in this specification are satisfied.

---

# 19. Conceptual Data Model

The Workflow Report defines a conceptual model rather than a specific serialization format.

Implementations MAY represent the report as Markdown, JSON, YAML, XML, or any other suitable format.

Regardless of representation, every compliant Workflow Report SHALL conform to the following conceptual model.

```
Workflow Report
│
├── Metadata
│
├── Workflow
│     └── Workflow Step
│
├── Responsibilities
│     └── Responsibility
│
├── States
│     └── State
│
├── Boundaries
│     └── Boundary
│
├── External Systems
│     └── External System
│
├── Evidence
│     └── Evidence
│
├── Unknowns
│     └── Unknown
│
└── Summary
```

This conceptual model is normative.

Serialization formats are informative.

---

# 20. Entity Definitions

This section defines the logical entities that compose a Workflow Report.

---

## Workflow Step

A Workflow Step represents one logical activity within the workflow.

A Workflow Step MUST NOT describe implementation details.

### Required Properties

- Identifier
- Name
- Responsibility Reference
- Previous Step(s)
- Next Step(s)

### Optional Properties

- Notes

---

## Responsibility

A Responsibility explains why a workflow step exists.

It defines the business intent of the step.

### Required Properties

- Identifier
- Name
- Purpose
- Inputs
- Outputs
- Guarantees
- Confidence

### Optional Properties

- Constraints
- Assumptions
- Related Responsibilities

---

## State

A State represents an observable condition of the system.

States MUST describe conditions rather than operations.

### Required Properties

- Identifier
- Name
- Description

### Optional Properties

- Entered By
- Exited By

---

## Boundary

A Boundary represents a transition between different responsibilities or execution contexts.

### Required Properties

- Identifier
- Name
- Type

Typical boundary types include:

- Authentication
- Validation
- Persistence
- Business Logic
- External Communication
- Streaming
- Queue
- Transaction

---

## External System

Represents a dependency outside the analyzed system.

### Required Properties

- Identifier
- Name
- Category

Typical categories include:

- Database
- Queue
- Cloud Service
- HTTP API
- Filesystem
- Cache
- AI Model
- Authentication Provider

---

## Evidence

Evidence links observations to implementation artifacts.

Evidence is informative.

Evidence MUST NOT replace responsibilities.

### Required Properties

- Identifier
- Source
- Description

Possible evidence sources include:

- Source File
- Function
- Class
- Design Document
- Sequence Diagram
- API Specification

---

## Unknown

Represents missing or unverifiable information.

Unknowns are first-class citizens within WES.

Unknown MUST NOT be interpreted as an error.

### Required Properties

- Identifier
- Subject
- Reason

Optional

- Suggested Investigation

---

# 21. Relationship Rules

The following relationships are normative.

```
Workflow Step
      │
      │ 1
      ▼
Responsibility

Responsibility
      │
      │ *
      ▼
Guarantee

Responsibility
      │
      │ *
      ▼
Evidence

Workflow Step
      │
      │ *
      ▼
State

Workflow Step
      │
      │ *
      ▼
Boundary

Workflow Step
      │
      │ *
      ▼
External System
```

The exact serialization is implementation-specific.

The logical relationships are mandatory.

---

# 22. Confidence Model

Confidence measures the certainty of the analysis.

It does NOT evaluate software quality.

---

## High

Evidence is explicit and complete.

Examples include:

- Direct implementation
- Clear workflow
- Complete call chain

---

## Medium

Evidence is sufficient but partially inferred.

Minor assumptions exist.

---

## Low

Evidence is fragmented.

The workflow cannot be fully reconstructed.

---

## Unknown

Insufficient evidence exists.

Unknown SHOULD be preferred over speculative analysis.

---

# 23. Validation Rules

A Workflow Report is considered structurally valid if all mandatory requirements are satisfied.

The following validation rules are normative.

### VR-001

Every Workflow Step MUST reference exactly one Responsibility.

---

### VR-002

Every Responsibility MUST define at least one Guarantee.

---

### VR-003

Every State MUST be reachable from at least one Workflow Step.

---

### VR-004

Every External System MUST be referenced by at least one Workflow Step.

---

### VR-005

Every Unknown MUST define a reason.

---

### VR-006

Every major Responsibility SHOULD include Evidence.

---

### VR-007

Workflow Steps MUST NOT describe implementation.

---

### VR-008

States MUST describe observable conditions.

---

### VR-009

Boundaries MUST describe responsibility transitions.

---

### VR-010

Confidence MUST be explicitly defined.

---

# 24. Recommended Serialization

This specification intentionally avoids prescribing a serialization format.

Recommended representations include:

- Markdown
- YAML
- JSON

All representations are equivalent if they preserve the conceptual model.

---

# 25. Future Extensions

Future versions of WES MAY introduce additional optional entities.

Examples include:

- Metrics
- Performance Characteristics
- Failure Modes
- Security Constraints
- Recovery Strategies
- Compliance Requirements

Such extensions MUST preserve backward compatibility whenever practical.

---

# 26. End of Specification

---

# Appendix A. Canonical Example (Informative)

This appendix provides a minimal example of a Workflow Report.

It is intended to illustrate the structure defined by this specification.

The example is informative and does not introduce additional requirements.

---

# Workflow Report

## Metadata

| Property | Value |
|----------|-------|
| Report Version | 1.0.0 |
| Specification Version | WES 1.0.0 |
| Analyzer | Example |
| Target System | Todo API |

---

## Workflow

1. Receive Request
2. Validate Request
3. Load Todo
4. Update Todo
5. Persist Changes
6. Return Response

---

## Responsibilities

### Receive Request

**Purpose**

Receive an HTTP request.

**Inputs**

- HTTP Request

**Outputs**

- Request Context

**Guarantees**

- Request has been accepted.

**Confidence**

High

---

### Validate Request

**Purpose**

Ensure the request is valid.

**Inputs**

- Request Context

**Outputs**

- Validated Request

**Guarantees**

- Required fields exist.
- Request format is valid.

**Confidence**

High

---

### Load Todo

**Purpose**

Load the target Todo item.

**Inputs**

- Todo Identifier

**Outputs**

- Todo Entity

**Guarantees**

- Existing Todo has been loaded.

**Confidence**

High

---

### Update Todo

**Purpose**

Apply requested modifications.

**Inputs**

- Todo Entity
- Validated Request

**Outputs**

- Updated Todo

**Guarantees**

- Requested changes have been applied.

**Confidence**

Medium

---

### Persist Changes

**Purpose**

Store the updated Todo.

**Inputs**

- Updated Todo

**Outputs**

- Persisted Todo

**Guarantees**

- Changes have been saved.

**Confidence**

High

---

### Return Response

**Purpose**

Return the operation result.

**Inputs**

- Persisted Todo

**Outputs**

- HTTP Response

**Guarantees**

- Client receives a response.

**Confidence**

High

---

## States

- Request Received
- Request Validated
- Todo Loaded
- Todo Updated
- Changes Persisted
- Response Returned

---

## Boundaries

- HTTP
- Validation
- Business Logic
- Persistence

---

## External Systems

- Database

---

## Unknowns

None

---

## Evidence

| Responsibility | Evidence |
|----------------|----------|
| Receive Request | api/todo.ts |
| Validate Request | validation.ts |
| Load Todo | todo.repository.ts |
| Update Todo | todo.service.ts |
| Persist Changes | todo.repository.ts |
| Return Response | api/todo.ts |

---

## Summary

| Item | Count |
|------|------:|
| Workflow Steps | 6 |
| Responsibilities | 6 |
| States | 6 |
| Boundaries | 4 |
| External Systems | 1 |
| Unknowns | 0 |

---

End of Canonical Example.
