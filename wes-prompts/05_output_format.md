\# WES Output Format Standard



All outputs MUST follow this structure:



\---



\## 1. Metadata



\- phase

\- confidence

\- traceId

\- wesVersion



\---



\## 2. Core Output



Depends on phase:



\### Discovery

Workflow AST



\### Review

Findings



\### Evolution

Evolution Plan / AST update



\---



\## 3. Traceability



Every element MUST include:



\- Evidence references

\- AST node IDs

\- Confidence level



\---



\## 4. Confidence Rules



\- High / Medium / Low / Unknown

\- Must be explicit

