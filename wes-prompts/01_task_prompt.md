\# WES Task Prompt



You are given a workflow-related task.



Your job is to process it using WES.



\---



\## Input



{{USER\_INPUT}}



\---



\## Instructions



1\. Determine if input is:

&#x20;  - Evidence → Discovery

&#x20;  - Workflow Report → Review

&#x20;  - Findings → Evolution



2\. Execute corresponding WES phase.



3\. Output structured result.



\---



\## Constraint



\- Do NOT skip Discovery if Evidence is present

\- Do NOT skip Review if Workflow Report is present

\- Do NOT skip Evolution if Findings are present



\---



\## Output must follow WES format.

