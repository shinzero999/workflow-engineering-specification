\# Workflow Discovery Guide



Version: 1.0.0



\---



\# 1. Purpose



This guide defines the practical reasoning process for performing Workflow Discovery under WES.



Workflow Discovery transforms raw Evidence into a structured Workflow Report.



This guide describes \*\*how to think\*\*, not what to define.



It is intentionally implementation-agnostic and may be used by humans or AI systems.



\---



\# 2. Core Principle



Workflow Discovery is a decomposition process.



It converts unstructured workflow behavior into structured architectural entities:



\- Responsibilities

\- Guarantees

\- States

\- Boundaries

\- External Systems

\- Unknowns

\- Evidence mapping



Discovery MUST prioritize structure over implementation.



\---



\# 3. Discovery Flow



Workflow Discovery SHOULD follow this iterative process:



\## Step 1: Understand Evidence



\- Read all available Evidence

\- Identify observable workflow behavior

\- Avoid interpretation at this stage



\---



\## Step 2: Identify Workflow Boundaries



\- Detect major transitions in execution context

\- Identify external system interactions

\- Separate internal vs external responsibility areas



Boundaries SHOULD be identified early to prevent over-grouping.



\---



\## Step 3: Extract Responsibilities



\- Identify atomic units of work

\- Each Responsibility SHOULD represent one primary purpose

\- Avoid combining unrelated operations



If a Responsibility contains multiple purposes, split it.



\---



\## Step 4: Derive Guarantees



\- For each Responsibility, identify observable outcomes

\- Guarantees MUST be externally verifiable

\- Avoid implementation-level descriptions



\---



\## Step 5: Identify States



\- Identify meaningful workflow conditions

\- States SHOULD represent observable system progression

\- Avoid temporary implementation states



States MUST align with Responsibilities and Guarantees.



\---



\## Step 6: Map External Systems



\- Identify all external dependencies

\- Classify systems by role, not vendor

&#x20; (e.g., "LLM", not "OpenAI")



\- Ensure each External System is referenced by at least one Responsibility



\---



\## Step 7: Identify Unknowns



\- Detect missing or ambiguous information

\- Explicitly record uncertainty

\- Do not attempt to resolve Unknowns during Discovery



Unknowns MUST remain visible.



\---



\## Step 8: Validate Consistency



\- Ensure Responsibilities align with Guarantees

\- Ensure States transition logically

\- Ensure Boundaries are meaningful and not arbitrary

\- Ensure External Systems are correctly classified



\---



\## Step 9: Refine Abstraction



\- Remove implementation leakage

\- Normalize naming consistency

\- Ensure uniform abstraction level across Responsibilities



\---



\## Step 10: Finalize Workflow Report



\- Ensure all core elements are included

\- Ensure traceability from Evidence → Report

\- Ensure no hidden assumptions remain

\- Ensure structural completeness



\---



\# 4. Key Heuristics



\## H-01: Prefer Structure over Detail



If unsure, choose higher-level abstraction.



\---



\## H-02: Prefer Separation over Merging



If two Responsibilities feel “related”, keep them separate unless identical in purpose.



\---



\## H-03: Evidence First



Do not infer structure not supported by Evidence.



\---



\## H-04: Avoid Implementation Leakage



Do not encode technology details unless they define architectural behavior.



\---



\## H-05: Stability over Optimization



Prefer stable workflow structure over optimized execution flow.



\---



\# 5. Common Mistakes



\- Treating code structure as workflow structure

\- Mixing States with implementation steps

\- Embedding External System internals into Responsibilities

\- Skipping Unknowns

\- Over-aggregating Responsibilities



\---



\# 6. Output Expectation



The output of Workflow Discovery is NOT:



\- a design document

\- a system architecture

\- a refactoring plan



It is:



> a structured representation of observed workflow behavior



\---



\# 7. Relationship to Other WES Phases



Workflow Discovery is upstream of:



\- Workflow Review (evaluation)

\- Workflow Evolution (transformation)



Discovery MUST NOT consider future Review or Evolution outcomes during construction.



\---



\# 8. Final Rule



Workflow Discovery is successful when:



\- The workflow can be understood without reading the original implementation

\- Responsibilities are clearly separated

\- Guarantees are explicit and verifiable

\- States form a coherent progression

\- Boundaries are meaningful and justified

