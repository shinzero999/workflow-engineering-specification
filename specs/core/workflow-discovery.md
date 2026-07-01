\# Workflow Discovery



> Version: 1.0.0

>

> Status: Draft

>

> Part of the Workflow Engineering Specification (WES)



\---



\# 1. Introduction



Workflow Discovery defines the standard process for reconstructing a software workflow from available engineering evidence.



The purpose of Workflow Discovery is to produce an accurate Workflow Report describing the current behavior of a system.



Workflow Discovery is descriptive.



It does not evaluate, optimize, redesign, or criticize the system.



\---



\# 2. Goals



Workflow Discovery has four primary goals.



\- Discover the current workflow.

\- Produce a compliant Workflow Report.

\- Preserve observable behavior.

\- Minimize assumptions.



\---



\# 3. Non-Goals



Workflow Discovery does NOT:



\- Review architecture.

\- Suggest improvements.

\- Recommend refactoring.

\- Evaluate code quality.

\- Judge engineering decisions.



These responsibilities belong to later WES specifications.



\---



\# 4. Inputs



Workflow Discovery operates on engineering evidence.



Possible evidence sources include:



\- Source Code

\- Design Documents

\- Architecture Documents

\- Sequence Diagrams

\- UML

\- OpenAPI Specifications

\- Event Definitions

\- Infrastructure Definitions

\- API Specifications

\- Database Schemas



The availability of multiple evidence sources increases confidence but is not required.



\---



\# 5. Output



Workflow Discovery MUST produce exactly one Workflow Report.



The Workflow Report MUST conform to the Workflow Report Specification.



\---



\# 6. Discovery Principles



\## WD-001



Discovery MUST describe the current system.



It MUST NOT describe an ideal system.



\---



\## WD-002



Discovery MUST prioritize observable evidence over assumptions.



When conflicts exist,



observable implementation takes precedence.



\---



\## WD-003



Discovery MUST separate facts from uncertainty.



Unknown information SHALL be explicitly reported.



\---



\## WD-004



Responsibilities MUST be identified before implementation details.



Implementation exists to fulfill responsibilities.



Responsibilities define the workflow.



\---



\## WD-005



Discovery MUST preserve abstraction.



Workflow descriptions SHALL remain implementation independent.



\---



\# 7. Discovery Process



Workflow Discovery SHALL execute the following phases in order.



```

Collect Evidence



↓



Identify Entry Points



↓



Follow Happy Path



↓



Extract Responsibilities



↓



Identify States



↓



Identify Boundaries



↓



Identify External Systems



↓



Determine Guarantees



↓



Collect Evidence



↓



Record Unknowns



↓



Generate Workflow Report

```



Phases MUST NOT be skipped.



The ordering MAY be repeated iteratively when additional evidence becomes available.



\---



\# 8. Discovery Scope



Workflow Discovery SHOULD begin from a single workflow entry point.



Examples include:



\- HTTP Request

\- CLI Command

\- Queue Message

\- Scheduled Job

\- Event

\- User Action

\- Webhook

\- Function Invocation



Multiple entry points SHOULD be analyzed independently.



Each entry point SHOULD produce an independent workflow before later consolidation.



\---



\# 9. Happy Path Rule



\## WD-006



The primary workflow MUST describe the successful execution path.



Exception handling SHALL NOT appear in the initial workflow.



Recovery paths are documented only after the primary workflow has been established.



This rule exists to prevent accidental complexity from obscuring the fundamental workflow.



\---



\# 10. Responsibility Discovery Specification



Responsibilities define the logical purpose of a workflow.



Workflow Discovery reconstructs responsibilities before considering implementation details.



Responsibilities represent \*\*why\*\* a workflow step exists.



They MUST remain implementation independent.



\---



\## WD-010



Workflow Discovery MUST identify responsibilities before identifying functions, classes, APIs, or implementation details.



Responsibilities define the workflow.



Implementation provides evidence.



\---



\## WD-011



Each responsibility MUST represent exactly one logical purpose.



Responsibilities SHALL NOT combine unrelated concerns.



Good



```

Validate Request

```



Bad



```

Validate Request and Save User

```



If multiple logical purposes exist, they SHALL be represented as separate responsibilities.



\---



\## WD-012



Responsibilities SHOULD be named using business intent.



Preferred examples



```

Receive Request



Authenticate User



Load Conversation



Prepare History



Generate Response



Persist Conversation

```



Avoid implementation-oriented names.



Poor examples



```

Invoke Lambda



Execute SQL



Call Repository



Run Tool Loop



Parse JSON

```



\---



\## WD-013



Responsibilities MUST be technology independent.



Changing the implementation technology SHALL NOT require renaming the responsibility.



Example



Good



```

Persist Conversation

```



Implementation



\- DynamoDB

\- PostgreSQL

\- Redis



All satisfy the same responsibility.



\---



\## WD-014



Responsibilities MUST be observable.



A responsibility SHALL be supported by observable evidence.



Evidence MAY include



\- Source Code

\- Sequence Diagram

\- Design Documentation

\- API Definition

\- Event Definition



If no evidence exists,



the responsibility SHALL NOT be invented.



Instead,



the analyzer SHALL record an Unknown.



\---



\## WD-015



Responsibilities MUST define a clear completion point.



The completion point answers



"What becomes true after this responsibility succeeds?"



Example



Responsibility



```

Load Conversation

```



Completion



```

Conversation has been loaded into the current workflow context.

```



\---



\## WD-016



Responsibilities SHOULD define stable business concepts.



Responsibilities SHOULD survive implementation refactoring.



Changing



```

REST API



↓



GraphQL

```



SHOULD NOT change



```

Retrieve Customer

```



\---



\## WD-017



Responsibilities MUST NOT describe algorithms.



Algorithmic details belong to implementation evidence.



Good



```

Prepare Conversation History

```



Bad



```

Sort Messages by Timestamp



Remove Invalid Tool Messages



Merge Adjacent Tool Results



Trim Context Window

```



Those activities may exist internally but collectively fulfill a single responsibility.



\---



\## WD-018



Responsibilities SHOULD be coarse enough to express intent,



yet fine enough to preserve workflow understanding.



Responsibilities SHOULD generally represent



one meaningful business activity.



Too coarse



```

Process Request

```



Too detailed



```

Read Header



Read Body



Deserialize JSON



Validate Schema



Validate Fields



Validate Business Rules

```



Preferred



```

Validate Request

```



\---



\## WD-019



Responsibilities MAY be decomposed when independent guarantees exist.



Example



Instead of



```

Generate AI Response

```



it may be appropriate to identify



```

Prepare Prompt



Invoke Language Model



Validate Response

```



if each responsibility



\- has its own purpose,

\- has observable completion,

\- and has independent guarantees.



\---



\## WD-020



Workflow Discovery MUST stop decomposition when additional detail no longer improves workflow understanding.



Discovery aims to reconstruct architecture,



not implementation.



Further decomposition SHOULD be considered implementation analysis rather than workflow analysis.



\---



\# 11. State Discovery Specification



States represent observable conditions of the system.



Workflow Discovery reconstructs system states produced by responsibilities.



States describe \*\*what becomes true\*\*, not \*\*what is executed\*\*.



\---



\## WD-021



Workflow Discovery MUST identify observable states.



A state represents a condition that exists after one or more responsibilities complete successfully.



Good



```

Conversation Loaded

```



Bad



```

Load Conversation

```



\---



\## WD-022



States MUST describe conditions.



States SHALL NOT describe operations.



Preferred



```

History Prepared



Authentication Completed



Response Generated

```



Avoid



```

Prepare History



Authenticate User



Generate Response

```



\---



\## WD-023



Every major responsibility SHOULD produce at least one observable state.



Example



Responsibility



```

Validate Request

```



Produces



```

Request Validated

```



\---



\## WD-024



States MUST be externally observable or logically verifiable.



Examples



\- Conversation Loaded

\- Request Validated

\- Transaction Committed

\- Response Sent



Internal implementation details SHOULD NOT be represented as states.



Poor examples



\- SQL Executed

\- Variable Assigned

\- JSON Parsed



\---



\## WD-025



States SHOULD be implementation independent.



Changing frameworks, databases, or infrastructure SHALL NOT change the meaning of a state.



Good



```

Conversation Persisted

```



Independent of whether the implementation uses DynamoDB, PostgreSQL, or another storage technology.



\---



\## WD-026



States MAY be shared by multiple responsibilities.



Example



```

Conversation Ready

```



may result from:



\- Load Conversation

\- Prepare Conversation History

\- Validate Conversation Context



if the combined responsibilities establish the same observable condition.



\---



\## WD-027



Workflow Discovery SHOULD avoid transient implementation states.



Examples to avoid



\- Cache Miss

\- Database Connection Open

\- Thread Created

\- Promise Resolved



These describe implementation mechanics rather than workflow progress.



\---



\## WD-028



State transitions SHOULD be monotonic whenever practical.



A workflow SHOULD progress toward completion through increasingly complete states.



Example



```

Request Received

&#x20;       ↓

Request Validated

&#x20;       ↓

Conversation Loaded

&#x20;       ↓

Prompt Prepared

&#x20;       ↓

Response Generated

&#x20;       ↓

Conversation Persisted

&#x20;       ↓

Completed

```



State transitions that repeatedly oscillate SHOULD be documented separately as iterative behavior.



\---



\## WD-029



Exceptional states SHALL NOT appear in the primary workflow.



Examples



```

Authentication Failed



Retrying



Timeout



Database Unavailable

```



These belong to exception workflows, not the happy path.



The primary workflow MUST describe successful execution.



\---



\## WD-030



Workflow Discovery MUST stop introducing new states when additional states no longer improve architectural understanding.



The objective is to explain workflow progression,



not implementation sequencing.



A small number of meaningful states is preferred over exhaustive implementation tracing.





\---



\# 12. Boundary Discovery Specification



Workflow boundaries define transitions between different responsibilities, execution contexts, ownership domains, or system interactions.



Workflow Discovery identifies boundaries to improve architectural understanding.



Boundaries explain \*\*where responsibility changes\*\*, not \*\*where functions are called\*\*.



\---



\## WD-031



Workflow Discovery MUST identify major workflow boundaries.



A boundary represents a meaningful transition within the workflow.



Typical examples include:



\- User → System

\- API → Business Logic

\- Business Logic → Persistence

\- System → External Service

\- Service → Queue

\- Queue → Worker



\---



\## WD-032



Boundaries MUST represent responsibility transitions.



Good



```

Business Logic



↓



Persistence

```



Bad



```

service.ts



↓



repository.ts

```



Implementation structure SHALL NOT define workflow boundaries.



\---



\## WD-033



Boundaries SHOULD be technology independent.



Changing implementation technologies SHALL NOT change the architectural meaning of a boundary.



Example



```

Persistence Boundary

```



remains valid whether the implementation uses:



\- DynamoDB

\- PostgreSQL

\- MongoDB



\---



\## WD-034



Workflow Discovery SHOULD identify ownership changes.



Ownership transitions frequently indicate workflow boundaries.



Examples include:



\- Client → Server

\- Service A → Service B

\- Application → Cloud Provider

\- Internal System → Third-party API



\---



\## WD-035



Cross-process communication MUST be represented as a boundary.



Examples include:



\- HTTP Request

\- Queue

\- Event Bus

\- WebSocket

\- gRPC

\- Message Broker



Cross-process execution represents a significant architectural transition.



\---



\## WD-036



Cross-transaction execution SHOULD be represented as a boundary.



Examples include:



\- Background Jobs

\- Scheduled Tasks

\- Retry Workers

\- Dead Letter Queue Processing



These activities execute independently of the original transaction.



\---



\## WD-037



Workflow Discovery SHOULD distinguish synchronous and asynchronous boundaries.



Examples



Synchronous



```

API



↓



Business Logic



↓



Database

```



Asynchronous



```

API



↓



Queue



↓



Worker

```



Execution characteristics influence workflow behavior and should be visible in the Workflow Report.



\---



\## WD-038



Boundaries SHOULD identify trust changes.



Examples include:



\- Internet → Internal Network

\- Anonymous User → Authenticated User

\- Internal System → External Provider



Trust boundaries are important architectural characteristics.



\---



\## WD-039



Workflow Discovery MUST avoid implementation-only boundaries.



The following SHOULD NOT be considered workflow boundaries:



\- Function Calls

\- Class Calls

\- Package Structure

\- Folder Structure

\- Module Imports



These are implementation details.



\---



\## WD-040



Workflow Discovery MUST stop introducing boundaries when additional boundaries no longer improve architectural understanding.



Boundaries exist to explain responsibility transitions.



They do not describe every execution step.



Workflow understanding takes precedence over implementation completeness.



\---



\# 13. External System Discovery Specification



External systems represent dependencies outside the workflow's ownership boundary.



Workflow Discovery identifies these dependencies to improve architectural understanding, risk assessment, and future evolution.



External systems describe \*\*what the workflow depends on\*\*, not \*\*how the dependency is implemented\*\*.



\---



\## WD-041



Workflow Discovery MUST identify all major external systems involved in the workflow.



An external system is any system, service, or infrastructure component whose behavior is not fully controlled by the workflow being analyzed.



Examples include:



\- Database

\- Cache

\- Queue

\- AI Model

\- External HTTP API

\- Authentication Provider

\- Object Storage

\- Event Bus

\- Notification Service



\---



\## WD-042



External systems MUST be described by responsibility rather than vendor.



Preferred



```

AI Language Model



Object Storage



Persistence Database



Authentication Provider

```



Less Preferred



```

OpenAI



Amazon S3



DynamoDB



Amazon Cognito

```



Vendor-specific implementations MAY be recorded as supporting evidence.



\---



\## WD-043



Workflow Discovery SHOULD classify external systems.



Suggested categories include:



\- Persistence

\- Messaging

\- AI

\- Authentication

\- Storage

\- Networking

\- Monitoring

\- Notification

\- Analytics

\- Third-party Integration



Implementations MAY define additional categories.



\---



\## WD-044



Each external system SHOULD define its primary responsibility within the workflow.



Example



External System



```

Persistence Database

```



Responsibility



```

Store conversation history.

```



\---



\## WD-045



Workflow Discovery SHOULD identify trust boundaries associated with external systems.



Examples include:



\- Internal Service → Third-party API

\- Backend → AI Provider

\- Application → Cloud Storage



Trust boundaries are valuable architectural information.



\---



\## WD-046



Workflow Discovery SHOULD identify ownership.



Typical ownership examples include:



\- Internal Team

\- Organization

\- Cloud Provider

\- Third-party Vendor

\- Customer-managed



Ownership information assists future architectural evolution.



\---



\## WD-047



Workflow Discovery MUST NOT describe implementation details of external systems.



Avoid



```

Uses HTTP/2



Uses TLS 1.3



Uses AWS SDK v3



Uses REST

```



These are implementation details.



The Workflow Report focuses on architectural dependencies.



\---



\## WD-048



Workflow Discovery SHOULD identify whether interaction is synchronous or asynchronous.



Examples



Synchronous



```

HTTP API



LLM Request



Database Query

```



Asynchronous



```

Queue



Event Bus



Webhook



Background Worker

```



Execution characteristics influence workflow behavior and should be visible.



\---



\## WD-049



Workflow Discovery SHOULD identify workflow-critical external systems.



A workflow-critical dependency is one whose failure prevents successful completion of the primary workflow.



Examples



Critical



\- Authentication Provider

\- Database

\- AI Model



Potentially Non-Critical



\- Metrics

\- Logging

\- Analytics



Criticality SHOULD be based on workflow behavior rather than implementation.



\---



\## WD-050



Workflow Discovery MUST stop introducing external systems when additional systems no longer improve workflow understanding.



Supporting infrastructure that does not materially affect workflow behavior MAY be omitted.



Examples include:



\- Logging Framework

\- Dependency Injection Container

\- Build System

\- Configuration Loader



The objective is architectural understanding rather than exhaustive infrastructure inventory.



\---



\# 14. Guarantee Discovery Specification



Guarantees define what becomes true after a responsibility completes successfully.



Workflow Discovery reconstructs guarantees from observable behavior.



Guarantees represent contractual outcomes rather than implementation details.



They form the primary correctness contract of a workflow.



\---



\## WD-051



Every responsibility MUST define at least one guarantee.



If no guarantee can be identified,



the responsibility SHALL be considered incomplete.



\---



\## WD-052



Guarantees MUST describe observable outcomes.



Good



```

Conversation history is available.

```



Bad



```

SQL query executed.

```



Implementation activity is not a guarantee.



\---



\## WD-053



Guarantees MUST describe postconditions.



A guarantee answers the question:



> What is true after this responsibility succeeds?



Example



Responsibility



```

Persist Conversation

```



Guarantee



```

Conversation has been durably stored.

```



\---



\## WD-054



Guarantees MUST be implementation independent.



Changing implementation technology SHALL NOT change the guarantee.



Example



```

Conversation has been persisted.

```



remains valid regardless of whether the implementation uses:



\- DynamoDB

\- PostgreSQL

\- MongoDB



\---



\## WD-055



Guarantees SHOULD be verifiable.



Verification MAY be performed through:



\- Observable system behavior

\- Workflow state

\- API response

\- Persistent data

\- Documented evidence



Guarantees that cannot be verified SHOULD have reduced confidence.



\---



\## WD-056



A guarantee SHOULD belong to exactly one responsibility.



If multiple responsibilities appear to produce the same guarantee,



Workflow Discovery SHOULD determine the responsibility that establishes the guarantee.



Supporting responsibilities MAY contribute,



but ownership SHOULD remain singular whenever practical.



\---



\## WD-057



Workflow Discovery MUST distinguish guarantees from side effects.



Primary guarantee



```

Conversation persisted.

```



Possible side effects



```

Metrics recorded.



Audit log written.



Notification sent.

```



Side effects SHALL NOT replace primary guarantees.



\---



\## WD-058



Guarantees SHOULD represent stable business outcomes.



Preferred



```

User is authenticated.



Conversation is available.



Response has been generated.

```



Avoid



```

Lambda invocation succeeded.



Cache updated.



JSON serialized.

```



These describe implementation rather than business outcomes.



\---



\## WD-059



Workflow Discovery SHOULD identify workflow-critical guarantees.



A workflow-critical guarantee is one that enables subsequent responsibilities.



Example



```

Conversation history prepared.

```



enables



```

Generate AI Response.

```



Critical guarantees define dependency relationships within the workflow.



\---



\## WD-060



Workflow Discovery MUST stop refining guarantees when additional detail no longer improves workflow understanding.



Guarantees should express architectural contracts,



not internal implementation mechanics.



Simple, stable guarantees are preferred over exhaustive technical descriptions.



\---



\# 15. Unknown Discovery Specification



Unknowns represent information that cannot be established from available evidence.



Workflow Discovery treats Unknowns as legitimate engineering findings rather than analysis failures.



Recording uncertainty explicitly improves the reliability and reproducibility of workflow analysis.



\---



\## WD-061



Workflow Discovery MUST record Unknowns whenever available evidence is insufficient.



Unknowns SHALL be reported explicitly.



Workflow Discovery MUST NOT replace missing evidence with speculation.



\---



\## WD-062



Unknowns MUST describe missing knowledge rather than unanswered questions.



Preferred



```

Retry strategy is unknown.

```



Avoid



```

How does retry work?

```



Workflow Reports record observations, not investigation tasks.



\---



\## WD-063



Every Unknown MUST include a reason.



Examples



\- Source code unavailable

\- Implementation not observable

\- Documentation missing

\- Dynamic behavior not executed

\- Evidence is contradictory



Unknowns without justification reduce report quality.



\---



\## WD-064



Unknowns SHOULD identify the affected responsibility whenever possible.



Example



Responsibility



```

Generate AI Response

```



Unknown



```

Response validation strategy is unknown.

```



Associating Unknowns with responsibilities improves future review and evolution.



\---



\## WD-065



Workflow Discovery SHOULD minimize Unknowns by collecting additional evidence.



Additional evidence MAY include:



\- Design documents

\- Source code

\- Sequence diagrams

\- Runtime logs

\- Architecture documentation

\- API specifications



Unknowns SHOULD only remain when sufficient evidence cannot be obtained.



\---



\## WD-066



Unknowns MUST NOT be interpreted as defects.



An Unknown indicates insufficient evidence.



It does not imply that the implementation is incorrect.



\---



\## WD-067



Unknowns SHOULD define confidence impact.



Examples



```

Confidence



Low



Reason



Primary implementation unavailable.

```



The existence of Unknowns may reduce confidence but SHALL NOT invalidate the Workflow Report.



\---



\## WD-068



Workflow Discovery SHOULD distinguish between temporary and structural Unknowns.



Temporary Unknowns



\- Missing repository access

\- Incomplete documentation

\- Partial implementation



Structural Unknowns



\- Runtime-generated behavior

\- Third-party managed systems

\- Closed-source dependencies



This distinction assists future investigations.



\---



\## WD-069



Workflow Discovery SHOULD consolidate duplicate Unknowns.



Multiple observations describing the same uncertainty SHOULD be represented as a single Unknown whenever practical.



This improves report readability and prevents redundant analysis.



\---



\## WD-070



Workflow Discovery MUST stop investigating an Unknown when additional effort is unlikely to improve workflow understanding.



Workflow Discovery is bounded by architectural value rather than exhaustive reverse engineering.



Unknowns that do not materially affect workflow understanding MAY remain unresolved.



\---



\# 16. Evidence Discovery Specification



Evidence provides objective support for observations recorded in a Workflow Report.



Workflow Discovery SHALL establish traceability between engineering evidence and discovered workflow elements.



Evidence increases confidence but SHALL NOT replace engineering judgment.



\---



\## WD-071



Every major Responsibility SHOULD reference supporting Evidence.



Evidence demonstrates why a Responsibility exists.



Responsibilities without supporting Evidence SHOULD reduce confidence unless explicitly justified.



\---



\## WD-072



Evidence MUST describe observable artifacts.



Acceptable examples include:



\- Source Code

\- Design Documents

\- Architecture Documents

\- Sequence Diagrams

\- API Specifications

\- Database Schemas

\- Infrastructure Definitions

\- Runtime Logs

\- Test Cases



Evidence SHALL originate from observable engineering artifacts.



\---



\## WD-073



Evidence SHOULD identify the source artifact.



Examples include:



```

chat-service.ts



ConversationService.generateResponse()

```



or



```

docs/architecture.md



Section 4.2

```



Evidence SHOULD be specific enough for another engineer to independently verify the observation.



\---



\## WD-074



Evidence SHOULD distinguish between primary and supporting evidence.



Primary Evidence



Directly establishes an observation.



Supporting Evidence



Increases confidence but does not independently establish the observation.



\---



\## WD-075



Multiple independent evidence sources SHOULD increase confidence.



Example



Responsibility



```

Prepare Conversation History

```



Supported by



\- Source Code

\- Sequence Diagram

\- Architecture Documentation



Confidence



```

High

```



\---



\## WD-076



Conflicting evidence MUST be explicitly reported.



Workflow Discovery SHALL NOT silently resolve contradictions.



Example



```

Design Document



↓



Queue



Source Code



↓



Direct HTTP Call

```



The conflict SHALL be documented.



Confidence SHOULD be reduced.



\---



\## WD-077



Evidence SHOULD support architectural observations rather than implementation mechanics.



Preferred



```

Conversation Repository

```



Less Preferred



```

Line 182 assigns variable x.

```



Evidence should explain workflow behavior.



\---



\## WD-078



Evidence MAY support multiple workflow elements.



A single implementation artifact may provide evidence for:



\- Responsibilities

\- States

\- Guarantees

\- Boundaries



Evidence SHOULD NOT be duplicated unnecessarily.



\---



\## WD-079



Absence of Evidence MUST NOT be interpreted as evidence of absence.



If evidence cannot be found,



Workflow Discovery SHALL record an Unknown.



Speculation is prohibited.



\---



\## WD-080



Workflow Discovery MUST preserve traceability.



Every significant workflow observation SHOULD be traceable to one or more evidence sources.



A Workflow Report SHOULD allow an independent reviewer to understand why each major observation was recorded.



Traceability is a primary quality objective of WES.



\--- 



\# 17. Abstraction Specification



Abstraction controls the level of detail used in a Workflow Report. 



The objective is to produce workflow descriptions that are consistent across different analyzers, repositories, and AI models. 



Workflow Discovery MUST describe architectural behavior rather than implementation traces. 



\--- ## WD-081 



Workflow Discovery MUST prefer responsibilities over implementation steps. 



Preferred ``` Validate Request ``` Avoid ``` Parse JSON Validate Schema Validate Fields Validate Business Rules ``` Implementation details MAY exist internally but collectively fulfill a single responsibility. 



\--- ## WD-082 



Workflow Discovery MUST stop decomposition when additional detail no longer improves workflow understanding. 



The goal is workflow comprehension, not exhaustive execution tracing. 



A responsibility SHOULD represent one meaningful business activity. 



\--- ## WD-083 



Workflow Discovery SHOULD use the following abstraction hierarchy. 



Level 1 — Workflow ``` Generate AI Response ``` 

Level 2 — Responsibility ``` Prepare Prompt Invoke Language Model Validate Response ``` 

Level 3 — Implementation ``` Sort Messages Trim Tokens Call HTTP API Parse JSON ``` 



Workflow Reports SHOULD primarily operate at Level 1 and Level 2. 



Level 3 belongs to Evidence. 



\--- ## WD-084 



Workflow Discovery SHOULD merge implementation details that share a single guarantee. 



Example ``` Sort Messages Remove Invalid Messages Merge Tool Results Trim Context Window ``` MAY be represented as ``` Prepare Conversation History ``` if the combined activities establish a single observable guarantee. 



\--- ## WD-085 



Workflow Discovery SHOULD split responsibilities when independent guarantees exist. 



Example Instead of ``` Generate AI Response ``` it MAY be appropriate to identify ``` Prepare Prompt Invoke Language Model Validate Response ``` when each responsibility - has a distinct purpose, - produces a distinct guarantee, - and can be independently reasoned about. 



\--- ## WD-086 



Workflow Discovery SHOULD avoid responsibilities that are too coarse. 



Poor ``` Process Request ``` because the workflow loses architectural meaning. 



\--- ## WD-087 



Workflow Discovery SHOULD avoid responsibilities that are too fine-grained. 



Poor ``` Read Header Deserialize JSON Allocate Object Assign Field ``` because the workflow becomes an implementation trace. 



\--- ## WD-088 



Workflow Discovery SHOULD target approximately 5–15 responsibilities for a primary workflow whenever practical. 



Significantly fewer responsibilities may indicate over-abstraction. 



Significantly more responsibilities may indicate under-abstraction. 



This is a heuristic rather than a strict requirement. 



\--- ## WD-089 



Workflow Discovery SHOULD preserve stable business concepts. 



Responsibilities SHOULD remain meaningful even if frameworks, libraries, or infrastructure change. 



Good ``` Persist Conversation ``` Less Stable ``` Execute DynamoDB Update ```



\--- ## WD-090 



Workflow Discovery MUST prioritize consistency over maximum detail. 



When multiple valid abstractions exist, the analyzer SHOULD choose the abstraction level that is most likely to be reproduced by another analyzer given the same evidence. 



Cross-analyzer consistency is a primary objective of WES.



\---



\# 18. Discovery Smells Specification



Discovery Smells are indicators that a Workflow Report may not accurately represent the analyzed workflow.



A smell is a warning rather than a correctness violation.



The presence of one or more smells SHOULD encourage additional review.



Workflow Discovery MUST report smells without attempting automatic correction.



\---



\## WD-091



A Responsibility MAY be considered overly coarse if it attempts to describe multiple independent business purposes.



Example



```

Process Request

```



Possible Improvement



```

Validate Request



Load Conversation



Generate Response

```



\---



\## WD-092



A Responsibility MAY be considered overly fine-grained if it primarily reflects implementation mechanics.



Example



```

Allocate Object



Parse JSON



Assign Variable

```



Such observations are generally better represented as Evidence.



\---



\## WD-093



A Workflow MAY be considered evidence-poor if major observations lack supporting Evidence.



Examples include Responsibilities, Guarantees, or Boundaries that cannot be traced to observable artifacts.



Evidence-poor reports SHOULD reduce confidence.



\---



\## WD-094



A Workflow MAY be considered implementation-centric if implementation details dominate architectural concepts.



Examples



```

Repository



Controller



Service



Lambda



HTTP Client

```



instead of



```

Persistence



Business Logic



External Service

```



Workflow Reports SHOULD prioritize architectural concepts.



\---



\## WD-095



A Workflow MAY contain duplicated Responsibilities.



Multiple Responsibilities that establish the same Guarantee SHOULD be reviewed.



Duplication MAY indicate incorrect decomposition.



\---



\## WD-096



A Workflow MAY contain redundant States.



Multiple States describing the same observable condition SHOULD be consolidated whenever practical.



\---



\## WD-097



A Workflow MAY contain disconnected workflow elements.



Examples include:



\- Responsibilities that produce no Guarantees.

\- States that are never established.

\- External Systems that are never referenced.



Disconnected observations SHOULD be investigated.



\---



\## WD-098



A Workflow MAY contain excessive Unknowns.



A large number of Unknowns may indicate insufficient evidence rather than a complex workflow.



Workflow Discovery SHOULD attempt to gather additional evidence before concluding analysis.



\---



\## WD-099



A Workflow MAY exhibit inconsistent abstraction.



Examples include mixing high-level Responsibilities with low-level implementation activities in the same workflow.



Example



```

Validate Request



Parse JSON



Persist Conversation



Execute SQL

```



Workflow Reports SHOULD maintain a consistent abstraction level.



\---



\## WD-100



Workflow Discovery SHOULD report Discovery Smells separately from workflow observations.



Discovery Smells are advisory.



They SHALL NOT modify the Workflow Report.



Subsequent WES specifications MAY use Discovery Smells as inputs for review or evolution.





\---



\# 19. Discovery Quality Gates



Discovery Quality Gates define the minimum quality requirements for a Workflow Report.



A Workflow Report SHOULD satisfy all applicable Quality Gates before being considered complete.



Failure to satisfy a Quality Gate does not invalidate the report, but SHALL reduce confidence and SHOULD be explicitly noted.



\---



\## WD-101



Every major Responsibility SHOULD define at least one Guarantee.



Responsibilities without Guarantees SHALL be identified in the report.



\---



\## WD-102



Every major Responsibility SHOULD reference supporting Evidence.



If Evidence is unavailable, the Responsibility SHOULD reference an associated Unknown.



\---



\## WD-103



Every State SHOULD be established by one or more Responsibilities.



States without an originating Responsibility SHOULD be reported.



\---



\## WD-104



Every major External System SHOULD be referenced by at least one Responsibility.



Unreferenced External Systems SHOULD be reviewed for relevance.



\---



\## WD-105



Unknowns SHOULD include an explicit reason.



Unknowns lacking justification SHOULD reduce report confidence.



\---



\## WD-106



Workflow abstraction SHOULD be consistent throughout the report.



Responsibilities, States, and Guarantees SHOULD remain at comparable levels of abstraction.



Significant inconsistency SHOULD be reported as a Discovery Smell.



\---



\## WD-107



The primary workflow SHOULD represent the Happy Path.



Exception handling, retries, and recovery behavior SHOULD be documented separately unless they are essential to understanding the primary workflow.



\---



\## WD-108



Workflow observations SHOULD be traceable.



An independent reviewer SHOULD be able to understand why each major Responsibility, State, Boundary, Guarantee, and External System appears in the report.



Evidence SHOULD provide sufficient traceability.



\---



\## WD-109



The Workflow Report SHOULD minimize unsupported assumptions.



When evidence is insufficient,



Unknowns SHALL be preferred over speculation.



\---



\## WD-110



Discovery SHOULD conclude only when additional investigation is unlikely to produce materially better architectural understanding.



Perfect completeness is not required.



Architectural completeness is the objective.



\---



\# 20. Discovery Deliverables



Workflow Discovery produces one primary deliverable and several optional supporting deliverables.



The purpose of the deliverables is to separate normative workflow descriptions from supporting analysis.



\---



\## WD-111



Workflow Discovery MUST produce exactly one Workflow Report.



The Workflow Report SHALL conform to the Workflow Report Specification.



The Workflow Report is the primary deliverable of Workflow Discovery.



\---



\## WD-112



Workflow Discovery SHOULD produce a Discovery Summary.



The Discovery Summary provides a concise overview of the analysis.



Typical contents include:



\- Scope

\- Entry Point(s)

\- Number of Responsibilities

\- Number of States

\- Number of External Systems

\- Number of Unknowns

\- Overall Confidence



The Discovery Summary is informative.



\---



\## WD-113



Workflow Discovery SHOULD report Discovery Smells separately from the Workflow Report.



Discovery Smells are advisory.



They SHALL NOT modify the Workflow Report.



Each reported smell SHOULD reference the applicable WES rule whenever practical.



\---



\## WD-114



Workflow Discovery SHOULD include an Evidence Index.



The Evidence Index improves traceability between workflow observations and engineering artifacts.



A typical Evidence Index MAY include:



\- Evidence Identifier

\- Evidence Type

\- Source Artifact

\- Related Workflow Elements



The exact representation is implementation-specific.



\---



\## WD-115



Workflow Discovery MAY produce additional implementation-specific artifacts.



Examples include:



\- Interactive diagrams

\- Graph representations

\- JSON serialization

\- YAML serialization

\- Visualization data



Additional artifacts SHALL remain consistent with the Workflow Report.



The Workflow Report remains the normative deliverable.



\---



\# 21. Discovery Completion Criteria



Workflow Discovery is considered complete when the resulting Workflow Report provides sufficient architectural understanding of the analyzed workflow.



Completion is determined by architectural value rather than exhaustive implementation analysis.



\---



\## WD-116



Workflow Discovery MUST produce a valid Workflow Report.



The Workflow Report SHALL conform to the Workflow Report Specification.



\---



\## WD-117



All applicable Discovery Quality Gates SHOULD be evaluated before declaring completion.



Any unsatisfied Quality Gates SHALL be explicitly reported.



Unsatisfied Quality Gates do not necessarily invalidate the Workflow Report.



\---



\## WD-118



Outstanding Unknowns SHALL NOT prevent completion if they do not materially affect architectural understanding.



Workflow Discovery is not required to eliminate all Unknowns.



Remaining Unknowns SHOULD be documented together with their confidence impact.



\---



\## WD-119



Workflow Discovery SHOULD conclude when additional analysis is unlikely to materially improve the Workflow Report.



Examples include:



\- Repeated evidence supporting existing observations.

\- Additional implementation details that do not introduce new Responsibilities, Guarantees, States, or Boundaries.

\- Minor implementation variations within an already established Responsibility.



Architectural completeness takes precedence over implementation completeness.



\---



\## WD-120



Workflow Discovery MUST preserve reproducibility.



Given substantially equivalent evidence and the same version of this specification,



independent analyzers SHOULD produce substantially equivalent Workflow Reports.



Minor differences in wording are acceptable.



Material differences in workflow structure, Responsibilities, Guarantees, or architectural conclusions SHOULD be considered indicators for further review.



\---



\# 22. Conformance



An implementation claims conformance to this specification only if it satisfies the mandatory requirements defined herein.



Conformance enables consistent Workflow Discovery across different tools, organizations, and AI systems.



\---



\## WD-121



A conforming Workflow Discovery implementation MUST produce a Workflow Report that conforms to the Workflow Report Specification.



\---



\## WD-122



A conforming implementation MUST follow all applicable MUST requirements defined in this specification.



SHOULD requirements are recommended but not mandatory.



MAY requirements are optional.



\---



\## WD-123



A conforming implementation MUST distinguish between observed facts and inferred conclusions.



Observed facts SHALL be supported by Evidence.



Uncertainty SHALL be represented as Unknowns.



\---



\## WD-124



A conforming implementation MUST preserve traceability.



Major workflow observations SHALL be traceable to one or more Evidence sources.



\---



\## WD-125



A conforming implementation SHOULD produce substantially equivalent Workflow Reports when analyzing substantially equivalent Evidence using the same version of this specification.



Minor wording differences are acceptable.



Architectural conclusions SHOULD remain consistent.



\---



\# 23. Versioning



This specification follows semantic versioning.



Normative changes SHALL increment the major or minor version.



Editorial improvements MAY increment the patch version.



\---



\## WD-126



Workflow Reports SHOULD record the version of the Workflow Engineering Specification used during Discovery.



Example



```

Workflow Engineering Specification



Workflow Discovery v1.0.0

```



\---



\## WD-127



Workflow Reports MAY record implementation-specific analyzer information.



Examples include:



\- Human Reviewer

\- AI Analyzer

\- CLI Tool

\- IDE Extension



Analyzer information is informative.



It SHALL NOT affect conformance.



\---



\## WD-128



Future versions of this specification SHOULD preserve backward compatibility whenever practical.



Existing Workflow Reports SHOULD remain interpretable by future WES implementations.



\---



\## WD-129



Deprecated rules SHOULD remain documented.



Deprecated rules MAY be superseded by newer rules but SHOULD retain their original identifiers.



Rule identifiers are intended to remain stable across specification revisions.



\---



\## WD-130



This specification intentionally separates normative requirements from implementation guidance.



Implementation guidance belongs in companion documents such as:



\- Discovery Guide

\- Discovery Skill

\- Examples



Those documents support this specification but SHALL NOT modify its normative requirements.



\---



\# End of Workflow Discovery Specification



