WES Full Example v1.0



対象ケースはシンプルにします：



AIチャットシステムでユーザーのメッセージを処理し、LLM＋Toolを使って応答を生成する



1\. Evidence（入力）

\- Frontend sends chat request (user message)

\- Backend receives request via API Gateway

\- Conversation history is stored in DynamoDB

\- LLM (OpenAI / Bedrock) is called with prompt + history

\- Tool execution (MCP tool) may be triggered

\- Tool results are returned and merged into LLM context

\- Final response is returned to frontend

2\. Discovery Output → Workflow Report

Responsibilities

R-01: Receive Chat Request

R-02: Load Conversation History

R-03: Prepare LLM Input Context

R-04: Invoke LLM

R-05: Execute Tools (if required)

R-06: Merge Tool Results

R-07: Generate Final Response

R-08: Persist Updated Conversation

Guarantees

G-01: User message is received and validated

G-02: Conversation history is retrieved successfully

G-03: LLM input context is constructed

G-04: LLM response is generated

G-05: Tool execution completes when triggered

G-06: Final response is returned to frontend

G-07: Conversation state is persisted

States

S-01: Request Received

S-02: History Loaded

S-03: Context Prepared

S-04: LLM Executed

S-05: Tool Executed (optional)

S-06: Response Finalized

S-07: Persisted

Boundaries

B-01: Frontend / Backend boundary

B-02: Backend / LLM boundary

B-03: Backend / Tool System boundary

B-04: Backend / Database boundary

External Systems

X-01: LLM Provider (OpenAI / Bedrock)

X-02: DynamoDB

X-03: MCP Tool System

X-04: API Gateway / Frontend Client

Unknowns

U-01: Tool execution latency variability

U-02: LLM response consistency under load

3\. Review → Findings

Finding F-01

Classification: Violation

Severity: Major

Related Rule: WR-022

Description



R-04 (Invoke LLM) does not explicitly define Guarantee for failure cases.



Reasoning



LLM invocation lacks explicit guarantee for timeout/error handling.



Affected

Responsibility R-04

Guarantee G-04

Finding F-02

Classification: Recommendation

Severity: Minor

Description



Tool execution Responsibility (R-05) mixes optional logic with execution logic.



Reasoning



Optional branching is not explicit in Responsibility definition.



Finding F-03

Classification: Violation

Severity: Major

Related Rule: WR-051

Description



State S-05 (Tool Executed) is optional but modeled as a full State.



Reasoning



Optional state breaks state transition consistency.



Finding F-04

Classification: Recommendation

Severity: Medium

Description



Boundary definitions do not distinguish architectural vs deployment boundaries.



Confidence (Review)

R-04: Medium Confidence

S-05 inconsistency: High Confidence

Tool system interaction: Medium Confidence

4\. Evolution Plan

EP-01: Split Tool Execution Responsibility



From:



R-05 Execute Tools



To:



R-05 Detect Tool Need

R-06 Execute Tool

R-07 Normalize Tool Output

EP-02: Clarify LLM Failure Guarantee



Add:



Timeout handling guarantee

Retry strategy definition

EP-03: Refactor State Model



Remove optional state S-05

Replace with:



Tool Execution Phase (conditional transition, not a state)

EP-04: Boundary Refinement



Split Boundary types:



Architectural Boundary (LLM / Tool / DB)

Interface Boundary (Frontend / Backend)

EP-05: Improve Guarantee Consistency



Ensure every Responsibility has:



Success Guarantee

Failure Handling Guarantee

5\. Final WES Flow (This Example)

Evidence

&#x20; ↓

Discovery → Workflow Report

&#x20; ↓

Review → Findings

&#x20; ↓

Evolution → Plan

6\. What this Example demonstrates

1\. Discovery is structural

What exists in workflow

2\. Review is evaluative

What is wrong / weak / inconsistent

3\. Evolution is transformational

How to improve structure

7\. Key Insight from Example



この例で一番重要なのはこれです：



Tool handling is NOT a Responsibility problem alone

It becomes a State + Guarantee + Boundary consistency problem



つまりWESは



👉 「局所修正の集合」ではなく

👉 「構造整合性システム」



です。

