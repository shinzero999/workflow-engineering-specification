\# Workflow Review Specification



Version: 1.0.0



\---



\# 1. Review Principles



Workflow Review evaluates the engineering quality of a Workflow Report.



Workflow Review does not rediscover the workflow.



Instead, it assesses whether the Workflow Report provides an accurate, complete, consistent, and useful architectural representation of the analyzed workflow.



The primary input to Workflow Review is a Workflow Report.



Additional Evidence MAY be consulted when necessary to validate or challenge observations contained within the Workflow Report.



Workflow Review produces Findings.



Workflow Review SHALL NOT modify the Workflow Report.



Suggested improvements belong to Workflow Evolution.



\---



\## WR-001



Workflow Review MUST treat the Workflow Report as the primary review artifact.



Workflow Review SHALL evaluate the quality of the report rather than reperform Workflow Discovery.



\---



\## WR-002



Workflow Review MUST distinguish observations from findings.



Observations originate from Workflow Discovery.



Findings originate from Workflow Review.



Workflow Review SHALL NOT replace discovered observations.



\---



\## WR-003



Workflow Review MUST evaluate engineering quality rather than implementation quality.



Examples include:



\- Completeness

\- Consistency

\- Traceability

\- Correctness

\- Abstraction

\- Maintainability



Implementation optimizations are outside the scope of Workflow Review.



\---



\## WR-004



Workflow Review SHOULD preserve separation of responsibilities.



Workflow Discovery answers:



> What is the workflow?



Workflow Review answers:



> Is the Workflow Report a sound engineering representation of that workflow?



Workflow Evolution answers:



> How should the workflow be improved?



These responsibilities SHALL remain distinct.



\---



\## WR-005



Workflow Review MUST produce Findings.



Each Finding SHOULD include:



\- Identifier

\- Severity

\- Category

\- Description

\- Related Rule

\- Related Workflow Element



The exact representation is implementation-specific.



\---



\## WR-006



Workflow Review SHOULD classify Findings by severity.



Suggested severity levels include:



\- Critical

\- Major

\- Minor

\- Informational



Implementations MAY define additional severity levels.



\---



\## WR-007



Workflow Review SHOULD prioritize architectural issues.



Examples include:



\- Missing Responsibilities

\- Missing Guarantees

\- Inconsistent States

\- Weak Evidence

\- Excessive Unknowns



Minor implementation observations SHOULD receive lower priority.



\---



\## WR-008



Workflow Review MUST preserve traceability.



Every Finding SHOULD reference one or more Workflow Report elements.



Supporting Evidence SHOULD be referenced whenever practical.



\---



\## WR-009



Workflow Review MUST distinguish violations from recommendations.



Violations identify deviations from this specification.



Recommendations describe opportunities for improvement.



Recommendations SHALL NOT be treated as violations.



\---



\## WR-010



Workflow Review MUST prioritize reproducibility.



Independent reviewers evaluating substantially equivalent Workflow Reports using the same version of this specification SHOULD produce substantially equivalent Findings.



Minor wording differences are acceptable.



Material differences SHOULD trigger further review.





\---



\# 2. Finding Specification



Findings are the primary output of Workflow Review.



A Finding records an engineering assessment derived from evaluating a Workflow Report.



Findings identify specification violations, architectural concerns, or opportunities for improvement.



Workflow Review SHALL distinguish between Violations and Recommendations.



\---



\## WR-011



Every Finding MUST have a unique identifier.



The identifier format is implementation-specific.



Identifiers SHOULD remain stable whenever practical.



\---



\## WR-012



Every Finding MUST specify its classification.



Supported classifications include:



\- Violation

\- Recommendation



Implementations MAY define additional classifications provided they do not alter the meaning of Violation or Recommendation.



\---



\## WR-013



A Violation MUST identify one or more violated WES rules.



Example



```

Classification



Violation



Related Rule



WD-051

```



Violations SHALL reference normative requirements.



\---



\## WR-014



A Recommendation MUST NOT be reported as a Violation.



Recommendations identify potential improvements.



Recommendations SHALL remain advisory.



\---



\## WR-015



Every Finding SHOULD define its Severity.



Suggested severity levels include:



\- Critical

\- Major

\- Minor

\- Informational



Severity represents engineering impact rather than implementation effort.



\---



\## WR-016



Every Finding SHOULD reference affected Workflow Report elements.



Examples include:



\- Responsibility

\- State

\- Boundary

\- External System

\- Guarantee

\- Unknown



Multiple workflow elements MAY be referenced.



\---



\## WR-017



Every Finding SHOULD include supporting rationale.



Rationale explains why the Finding was reported.



Supporting Evidence SHOULD be referenced whenever practical.



\---



\## WR-018



Workflow Review SHOULD consolidate duplicate Findings.



Multiple observations describing the same engineering concern SHOULD be represented as a single Finding whenever practical.



\---



\## WR-019



Workflow Review SHOULD prioritize Findings by architectural significance.



Findings affecting workflow correctness, guarantees, or architectural understanding SHOULD receive higher priority than cosmetic observations.



\---



\## WR-020



Workflow Review MUST preserve objectivity.



Findings SHALL be supported by Workflow Report observations and available Evidence.



Personal preferences, implementation style, and subjective opinions SHALL NOT be reported as Violations.



\---



\# 3. Responsibility Quality Specification



Workflow Review evaluates the engineering quality of Responsibilities recorded in the Workflow Report.



The objective is not to rediscover Responsibilities but to assess whether they accurately and effectively represent meaningful architectural responsibilities.



\---



\## WR-021



Every Responsibility SHOULD represent exactly one primary engineering purpose.



Responsibilities describing multiple unrelated purposes SHOULD be reported as Recommendations.



\---



\## WR-022



Every Responsibility SHOULD define one or more Guarantees.



Responsibilities lacking Guarantees SHALL be reported as Violations.



Related Rule



WD-051



\---



\## WR-023



Every Responsibility SHOULD be supported by Evidence or an associated Unknown.



Unsupported Responsibilities SHOULD reduce review confidence.



\---



\## WR-024



Responsibilities SHOULD be distinguishable from one another.



Two Responsibilities producing the same primary Guarantee SHOULD be reviewed for possible consolidation.



\---



\## WR-025



Responsibilities SHOULD maintain a consistent level of abstraction.



Responsibilities significantly more detailed or more abstract than neighboring Responsibilities SHOULD be reported as Recommendations.



\---



\## WR-026



Responsibilities SHOULD use stable engineering terminology.



Names tied to implementation technologies SHOULD be avoided whenever practical.



Preferred



```

Persist Conversation

```



Less Preferred



```

Execute DynamoDB Update

```



\---



\## WR-027



Responsibilities SHOULD preserve workflow continuity.



Inputs and outputs SHOULD connect naturally with adjacent Responsibilities.



Disconnected Responsibilities SHOULD be reported.



\---



\## WR-028



Responsibilities SHOULD contribute to the primary workflow.



Responsibilities whose removal does not materially affect workflow understanding SHOULD be reviewed.



\---



\## WR-029



Responsibilities SHOULD remain understandable without implementation knowledge.



An engineer unfamiliar with the implementation SHOULD be able to understand the Responsibility from its name and associated Guarantee.



\---



\## WR-030



Workflow Review MUST evaluate Responsibilities collectively.



Individual Responsibilities MAY appear reasonable in isolation while producing an inconsistent overall workflow.



Review SHALL consider both local quality and overall architectural coherence.



\---



\# 4. Guarantee Quality Specification



Workflow Review evaluates whether Guarantees clearly express the observable outcomes established by Responsibilities.



Guarantees provide the primary basis for assessing Responsibility quality.



\---



\## WR-031



Every major Responsibility SHOULD define at least one Guarantee.



Responsibilities lacking Guarantees SHALL be reported as Violations.



Related Rule



WD-051



\---



\## WR-032



Every Guarantee SHOULD describe an observable outcome.



Implementation activities SHALL NOT be reported as Guarantees.



Preferred



```

Conversation History Prepared

```



Avoid



```

Messages Sorted

```



unless sorting itself is the observable objective.



\---



\## WR-033



Guarantees SHOULD be verifiable.



A reviewer SHOULD be able to determine whether the Guarantee has been established.



Vague Guarantees SHOULD be reported as Recommendations.



\---



\## WR-034



Guarantees SHOULD be specific enough to distinguish Responsibilities.



Two Responsibilities SHOULD NOT rely upon identical Guarantees unless explicitly justified.



\---



\## WR-035



Guarantees SHOULD describe stable architectural outcomes.



Technology-specific wording SHOULD be avoided whenever practical.



Preferred



```

Conversation Persisted

```



Less Preferred



```

DynamoDB Item Written

```



\---



\## WR-036



Guarantees SHOULD collectively describe the successful completion of the primary workflow.



Missing architectural outcomes SHOULD be reported.



\---



\## WR-037



Guarantees SHOULD avoid unnecessary overlap.



Closely related Guarantees MAY be consolidated when they describe the same observable result.



\---



\## WR-038



Guarantees SHOULD remain understandable without implementation knowledge.



Readers SHOULD understand the outcome without reading source code.



\---



\## WR-039



Workflow Review SHOULD evaluate Guarantees as a complete set.



The collection of Guarantees SHOULD explain what the workflow accomplishes from an engineering perspective.



\---



\## WR-040



Guarantees are primary review targets.



If a Responsibility cannot be evaluated because its Guarantee is unclear,



Workflow Review SHOULD prioritize improving the Guarantee before reviewing implementation details.



\---



\# 5. Evidence Quality Specification



Workflow Review evaluates whether available Evidence sufficiently supports the architectural conclusions recorded in the Workflow Report.



Evidence establishes confidence in workflow observations.



Weak or missing Evidence reduces review confidence.



\---



\## WR-041



Every major architectural observation SHOULD be supported by one or more Evidence sources.



Observations lacking supporting Evidence SHOULD be reported.



\---



\## WR-042



Evidence SHOULD originate from observable engineering artifacts.



Examples include:



\- Source Code

\- Runtime Behavior

\- Architecture Documentation

\- Sequence Diagrams

\- API Specifications

\- Test Cases



Evidence derived solely from assumptions SHALL NOT be considered sufficient.



\---



\## WR-043



Evidence SHOULD be traceable.



A reviewer SHOULD be able to locate the supporting artifact without ambiguity.



Poor traceability SHOULD reduce confidence.



\---



\## WR-044



Primary Evidence SHOULD be preferred over secondary Evidence.



Examples of Primary Evidence include:



\- Source Code

\- Runtime Observation

\- Executable Behavior



Examples of Secondary Evidence include:



\- Design Documents

\- README Files

\- Informal Notes



Conflicts between Primary and Secondary Evidence SHOULD be resolved in favor of Primary Evidence unless justified otherwise.



\---



\## WR-045



Conflicting Evidence SHALL be explicitly reported.



Workflow Review SHALL NOT silently resolve contradictions.



Conflicting Evidence SHOULD generate a Finding.



\---



\## WR-046



Evidence SHOULD support architectural conclusions rather than implementation details.



Review SHALL evaluate whether the Evidence justifies the reported Responsibility, Guarantee, State, or Boundary.



\---



\## WR-047



Multiple independent Evidence sources SHOULD increase review confidence.



Independent corroboration strengthens architectural conclusions.



\---



\## WR-048



Workflow Review SHOULD distinguish between sufficient and insufficient Evidence.



Insufficient Evidence does not necessarily invalidate a Workflow Report, but SHOULD reduce confidence.



\---



\## WR-049



Evidence SHOULD remain proportional to the significance of the reviewed workflow element.



Critical architectural conclusions generally require stronger Evidence than minor observations.



\---



\## WR-050



Workflow Review MUST distinguish missing Evidence from contradictory Evidence.



Missing Evidence indicates insufficient support.



Contradictory Evidence indicates conflicting support.



These conditions SHALL be reported separately because they require different engineering responses.



\---



\# 6. State Quality Specification



Workflow Review evaluates whether the States recorded in the Workflow Report accurately represent meaningful workflow progression.



States describe observable conditions established throughout the workflow.



Review focuses on state consistency, transition validity, and architectural usefulness.



\---



\## WR-051



Every State SHOULD represent an observable workflow condition.



States describing temporary implementation details SHOULD be avoided.



Preferred



```

Conversation Loaded

```



Less Preferred



```

Variable Initialized

```



\---



\## WR-052



States SHOULD contribute to workflow understanding.



States whose removal would not materially affect understanding of the workflow SHOULD be reviewed.



\---



\## WR-053



Each major State SHOULD be established by one or more Responsibilities.



States lacking an originating Responsibility SHOULD be reported.



Related Rule



WD-103



\---



\## WR-054



State transitions SHOULD be logically consistent.



Review SHALL evaluate whether the workflow can naturally progress between adjacent States.



Impossible or contradictory transitions SHOULD generate Findings.



\---



\## WR-055



States SHOULD remain mutually distinguishable.



Different States SHOULD represent different observable conditions.



Closely related States MAY be merged when they describe the same architectural condition.



\---



\## WR-056



State transitions SHOULD preserve workflow continuity.



Unexpected gaps between States SHOULD be reported.



Example



```

Conversation Loaded



↓



Response Persisted

```



without an intermediate response generation stage.



\---



\## WR-057



States SHOULD remain stable across implementation changes.



Technology-specific States SHOULD be avoided whenever practical.



Preferred



```

Prompt Prepared

```



Less Preferred



```

Prompt JSON Serialized

```



\---



\## WR-058



Workflow Review SHOULD evaluate the complete State progression.



The collection of States SHOULD describe how the workflow evolves from entry to completion.



Missing major workflow phases SHOULD be reported.



\---



\## WR-059



Terminal States SHOULD be clearly identifiable.



A reviewer SHOULD be able to determine when the workflow has successfully completed or terminated.



\---



\## WR-060



Workflow Review MUST evaluate State consistency as a whole.



Individual States MAY appear valid in isolation while producing an inconsistent workflow progression.



Review SHALL prioritize overall workflow coherence.



\---



\# 7. Boundary Quality Specification



Workflow Review evaluates whether Boundaries accurately represent meaningful architectural transitions within the workflow.



Boundaries separate areas of differing responsibility, ownership, trust, execution context, or lifecycle.



The objective is to ensure that architectural boundaries improve workflow understanding without introducing unnecessary complexity.



\---



\## WR-061



Every Boundary SHOULD represent a meaningful architectural separation.



Boundaries SHOULD NOT be introduced solely because implementation files or modules differ.



\---



\## WR-062



Boundaries SHOULD separate distinct responsibilities.



Crossing a Boundary SHOULD indicate a meaningful change in execution context, ownership, trust, or lifecycle.



\---



\## WR-063



Boundary placement SHOULD improve workflow understanding.



Excessive fragmentation SHOULD be reported as a Recommendation.



Insufficient separation SHOULD also be reviewed.



\---



\## WR-064



Responsibilities on opposite sides of a Boundary SHOULD interact through clearly identifiable interfaces.



Hidden dependencies crossing Boundaries SHOULD generate Findings.



\---



\## WR-065



Boundaries SHOULD minimize unnecessary coupling.



Review SHOULD identify Responsibilities that require excessive cross-boundary knowledge.



\---



\## WR-066



Boundary transitions SHOULD preserve workflow continuity.



Crossing a Boundary SHOULD NOT make the workflow difficult to follow.



\---



\## WR-067



Boundary definitions SHOULD remain stable despite implementation changes.



Technology-specific Boundaries SHOULD be avoided whenever practical.



Preferred



```

Persistence Layer

```



Less Preferred



```

DynamoDB SDK

```



\---



\## WR-068



Workflow Review SHOULD evaluate Boundary consistency across the complete workflow.



Boundary placement SHOULD follow a coherent architectural strategy.



\---



\## WR-069



Review SHOULD distinguish architectural Boundaries from deployment Boundaries.



Examples of deployment changes include:



\- Separate processes

\- Containers

\- Functions

\- Servers



Deployment changes alone do not necessarily justify architectural Boundaries.



\---



\## WR-070



Workflow Review MUST evaluate whether Boundaries improve architectural clarity.



Boundaries that neither improve understanding nor simplify reasoning SHOULD be reported as Recommendations.



\---



\# 8. External System Quality Specification



Workflow Review evaluates whether External Systems are represented accurately and sufficiently within the Workflow Report.



External Systems are architectural dependencies outside the ownership or direct control of the analyzed workflow.



Review focuses on dependency visibility, interaction clarity, and architectural significance.



\---



\## WR-071



Every major External System SHOULD represent an independently managed dependency.



Examples include:



\- Language Models

\- Databases

\- Message Queues

\- External APIs

\- Authentication Providers

\- Storage Services



Internal modules SHALL NOT be represented as External Systems.



\---



\## WR-072



Every External System SHOULD participate in one or more Responsibilities.



External Systems that are never referenced SHOULD be reviewed.



Related Rule



WD-104



\---



\## WR-073



Interactions with External Systems SHOULD be explicit.



A reviewer SHOULD be able to determine:



\- why the interaction occurs,

\- what information crosses the boundary,

\- and which Responsibility owns the interaction.



\---



\## WR-074



Workflow Review SHOULD distinguish primary dependencies from supporting dependencies.



Primary dependencies materially affect workflow behavior.



Supporting dependencies provide auxiliary capabilities.



This distinction improves architectural understanding.



\---



\## WR-075



External System interactions SHOULD remain technology-independent whenever practical.



Preferred



```

Vector Store

```



Less Preferred



```

Amazon OpenSearch Serverless

```



unless implementation-specific detail is required.



\---



\## WR-076



Workflow Review SHOULD identify unnecessary coupling to External Systems.



Responsibilities that expose implementation-specific behavior from External Systems SHOULD be reviewed.



\---



\## WR-077



External System failures SHOULD be represented where they materially affect workflow understanding.



Failure handling need not describe implementation details but SHOULD identify significant architectural behavior.



\---



\## WR-078



Workflow Review SHOULD evaluate dependency consistency.



Interactions with similar External Systems SHOULD follow consistent architectural patterns whenever practical.



\---



\## WR-079



Workflow Review SHOULD distinguish ownership from dependency.



Using an External System does not imply ownership of that system.



Workflow Reports SHOULD preserve this distinction.



\---



\## WR-080



Workflow Review MUST evaluate whether External Systems contribute to architectural understanding.



External Systems that neither explain workflow behavior nor influence workflow decisions SHOULD be reviewed for removal from the Workflow Report.



\---



\# 9. Unknown Quality Specification



Workflow Review evaluates how unknown or insufficiently specified elements affect the quality of the Workflow Report.



Unknowns represent areas where architectural understanding is incomplete or uncertain.



Review focuses on the impact of uncertainty rather than its mere existence.



\---



\## WR-081



Unknowns SHOULD be explicitly identified when they affect architectural understanding.



Hidden uncertainty SHOULD be reported as a Finding.



\---



\## WR-082



Each Unknown SHOULD describe its reason for being unknown.



Examples include:



\- Missing Evidence

\- Conflicting Evidence

\- Insufficient Context

\- Ambiguous Responsibility Ownership



Unknowns without justification SHOULD reduce review confidence.



\---



\## WR-083



Unknowns SHOULD be classified by impact level.



Suggested levels include:



\- High Impact (affects workflow correctness or architecture)

\- Medium Impact (affects clarity or reasoning)

\- Low Impact (minor ambiguity)



\---



\## WR-084



Unknowns SHOULD be distinguished from Recommendations.



Unknowns represent missing knowledge.



Recommendations represent improvement opportunities.



These SHALL NOT be conflated.



\---



\## WR-085



Unknowns SHOULD be evaluated in relation to Responsibilities and Guarantees.



Unknowns affecting core Guarantees SHOULD be prioritized.



\---



\## WR-086



Workflow Review SHOULD minimize unnecessary Unknowns by clarifying whether uncertainty is meaningful or incidental.



However, Review SHALL NOT attempt to resolve Unknowns unless supported by Evidence.



\---



\## WR-087



Unknowns SHOULD be traceable to specific Workflow Report elements.



Vague Unknowns SHOULD be reported.



\---



\## WR-088



Workflow Review SHOULD consider cumulative impact of Unknowns.



Multiple Low Impact Unknowns MAY collectively indicate a High Impact structural issue.



\---



\## WR-089



Unknowns SHOULD NOT be treated as errors by default.



Unknowns represent incomplete understanding, not incorrect modeling.



\---



\## WR-090



Workflow Review MUST ensure that Unknowns are explicitly visible and do not remain implicit in the analysis.





\---



\# 10. Review Findings Specification



Workflow Review produces Findings as its primary output.



Findings represent structured engineering evaluations derived from the Workflow Report and supporting Evidence.



Findings do not modify the Workflow Report but provide authoritative assessment results.



\---



\## WR-091



Every Finding MUST be derived from one or more elements in the Workflow Report.



Findings SHALL NOT be based on external speculation.



\---



\## WR-092



Each Finding MUST be classified as either:



\- Violation

\- Recommendation



Violations represent breaches of WES specifications.



Recommendations represent non-mandatory improvements.



\---



\## WR-093



Every Violation MUST reference one or more specific WES rules.



Example:



```

Related Rule: WR-022, WD-051

```



\---



\## WR-094



Each Finding SHOULD include:



\- Identifier

\- Classification

\- Severity

\- Description

\- Affected Workflow Elements

\- Supporting Evidence (if available)



\---



\## WR-095



Findings SHOULD clearly separate issue description from reasoning.



Description explains what is wrong or improvable.



Reasoning explains why it is considered a Violation or Recommendation.



\---



\## WR-096



Findings SHOULD be traceable to both Workflow Report elements and Evidence where possible.



Untraceable Findings SHOULD reduce review confidence.



\---



\## WR-097



Findings SHOULD be deduplicated.



Multiple observations of the same underlying issue SHOULD be consolidated into a single Finding.



\---



\## WR-098



Findings SHOULD prioritize architectural significance.



High-impact structural issues SHOULD be prioritized over minor inconsistencies.



\---



\## WR-099



Findings MUST NOT alter the Workflow Report.



Findings are strictly evaluative and SHALL remain separate from Discovery outputs.



\---



\## WR-100



Findings SHOULD remain reproducible.



Given the same Workflow Report and identical WES version, independent reviewers SHOULD produce substantially equivalent Findings.



Minor differences in wording are acceptable.



Material differences SHOULD indicate ambiguity in the Workflow Report or specification.



\---



\# 11. Review Quality Gates



Workflow Review MUST satisfy all applicable Quality Gates before being considered complete.



Quality Gates define the minimum conditions required to conclude a valid Review.



Failure to satisfy a Quality Gate does not invalidate the Review but SHALL be explicitly reported.



\---



\## WR-101



A Review MUST produce at least one Finding, or explicitly state that no Findings were identified.



An empty Review without justification SHALL be considered incomplete.



\---



\## WR-102



All major Responsibilities SHOULD be evaluated.



Responsibilities not evaluated SHALL be explicitly listed as Unknown or Out of Scope.



\---



\## WR-103



All major Guarantees SHOULD be assessed for correctness and clarity.



Guarantees lacking evaluation SHALL be reported.



\---



\## WR-104



Evidence SHOULD be sufficient to support all Violation Findings.



Findings without supporting Evidence SHOULD be flagged for review confidence reduction.



\---



\## WR-105



Unknowns MUST be explicitly accounted for.



Hidden uncertainty SHALL NOT exist in a valid Review.



\---



\## WR-106



All Findings MUST reference at least one Workflow Report element.



Unlinked Findings SHALL be considered invalid.



\---



\## WR-107



Violation Findings MUST reference at least one WES rule.



Findings without rule reference SHALL be considered incomplete.



\---



\## WR-108



Review SHOULD evaluate structural consistency across:



\- Responsibilities

\- Guarantees

\- States

\- Boundaries

\- External Systems



Inconsistencies SHOULD be reflected in Findings.



\---



\## WR-109



Review MUST maintain separation of concerns:



\- Discovery defines the Workflow Report

\- Review evaluates the Workflow Report

\- Review MUST NOT modify the Workflow Report



\---



\## WR-110



A Review SHOULD be considered complete when:



\- All major Workflow Report elements have been evaluated

\- Findings have been generated or explicitly determined unnecessary

\- Unknowns have been identified and assessed

\- No additional Evidence is expected to materially change Findings

