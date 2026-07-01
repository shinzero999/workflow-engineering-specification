WES AST / JSON Schema 設計（v1.0）



まず結論からいきます：



WES ASTは「Workflow Report + Execution Trace + Meta Judgment」を統一した構造体です



1\. 目的



WES ASTの目的はこれです：



Evidence → AST → (Discovery / Review / Evolution 実行可能化)



つまり：



Discoveryの出力を“構造化データ”にする

Reviewを“ルール適用エンジン”にする

Evolutionを“変換パイプライン”にする

2\. 設計思想（重要）



WES ASTは普通のJSONではありません。



特徴は3つ：



① Declarative + Traceable

すべてのノードはEvidenceに紐づく

推論は必ずtraceable

② Phase-Agnostic Core



ASTは3フェーズ共通：



Discovery

Review

Evolution



すべて同じ構造を使う



③ Graph-based Model



WESはツリーではなくグラフ：



Responsibility → Guarantee → State → Responsibility

3\. WES AST Root Schema

{

&#x20; "wesVersion": "1.0.0",

&#x20; "traceId": "string",

&#x20; "evidence": \[],

&#x20; "workflow": {

&#x20;   "responsibilities": \[],

&#x20;   "states": \[],

&#x20;   "boundaries": \[],

&#x20;   "externalSystems": \[],

&#x20;   "unknowns": \[]

&#x20; },

&#x20; "links": \[],

&#x20; "metadata": {}

}

4\. Core Node Definitions

4.1 Responsibility Node

{

&#x20; "id": "R-01",

&#x20; "type": "Responsibility",

&#x20; "name": "Receive Chat Request",

&#x20; "description": "Handles incoming user message",

&#x20; "confidence": "High",

&#x20; "guarantees": \["G-01"],

&#x20; "producesStates": \["S-01"],

&#x20; "evidenceRefs": \["E-01"],

&#x20; "externalSystems": \["X-API"],

&#x20; "unknownRefs": \[]

}

4.2 Guarantee Node

{

&#x20; "id": "G-01",

&#x20; "type": "Guarantee",

&#x20; "description": "User message is received and validated",

&#x20; "confidence": "High",

&#x20; "supportedBy": \["R-01"],

&#x20; "evidenceRefs": \["E-01"]

}

4.3 State Node

{

&#x20; "id": "S-01",

&#x20; "type": "State",

&#x20; "name": "Request Received",

&#x20; "confidence": "High",

&#x20; "enteredBy": "R-01",

&#x20; "transitionsTo": \["S-02"],

&#x20; "evidenceRefs": \["E-01"]

}

4.4 Boundary Node

{

&#x20; "id": "B-01",

&#x20; "type": "Boundary",

&#x20; "name": "Frontend / Backend",

&#x20; "confidence": "High",

&#x20; "separates": \["Frontend", "Backend"],

&#x20; "evidenceRefs": \["E-01"]

}

4.5 External System Node

{

&#x20; "id": "X-LLM",

&#x20; "type": "ExternalSystem",

&#x20; "name": "Language Model",

&#x20; "vendor": "abstracted",

&#x20; "confidence": "High",

&#x20; "usedBy": \["R-03", "R-04"],

&#x20; "evidenceRefs": \["E-02"]

}

4.6 Unknown Node

{

&#x20; "id": "U-01",

&#x20; "type": "Unknown",

&#x20; "description": "Tool latency variability",

&#x20; "impact": "Medium",

&#x20; "relatedTo": \["R-05"],

&#x20; "confidence": "Medium"

}

5\. Evidence Model

{

&#x20; "id": "E-01",

&#x20; "type": "Evidence",

&#x20; "sourceType": "runtime | code | log | doc",

&#x20; "description": "API request received in Lambda handler",

&#x20; "strength": "Primary",

&#x20; "confidence": "High"

}

6\. Links (Graph Edges)

{

&#x20; "from": "R-01",

&#x20; "to": "G-01",

&#x20; "type": "produces"

}

{

&#x20; "from": "G-01",

&#x20; "to": "S-01",

&#x20; "type": "establishes"

}

{

&#x20; "from": "S-01",

&#x20; "to": "S-02",

&#x20; "type": "transitionsTo"

}

7\. Phase Extensions



ASTはフェーズごとに拡張される：



7.1 Discovery Layer



追加：



{

&#x20; "phase": "discovery",

&#x20; "output": "workflow-report"

}

7.2 Review Layer



追加：



{

&#x20; "findings": \[

&#x20;   {

&#x20;     "id": "F-01",

&#x20;     "type": "Violation",

&#x20;     "severity": "Major",

&#x20;     "relatedNodes": \["R-04", "G-04"],

&#x20;     "ruleRefs": \["WR-022"],

&#x20;     "confidence": "High"

&#x20;   }

&#x20; ]

}

7.3 Evolution Layer

{

&#x20; "evolutionPlans": \[

&#x20;   {

&#x20;     "id": "EP-01",

&#x20;     "type": "Refactor",

&#x20;     "basedOnFindings": \["F-01"],

&#x20;     "changes": \[

&#x20;       "Split Responsibility R-05",

&#x20;       "Add failure handling to R-04"

&#x20;     ]

&#x20;   }

&#x20; ]

}

8\. Key Design Rules

AR-001



AST MUST be fully traceable to Evidence.



AR-002



AST MUST NOT contain unlinked nodes.



AR-003



AST MUST preserve phase separation:



Discovery constructs

Review evaluates

Evolution transforms

AR-004



AST SHOULD be valid JSON without semantic loss.



AR-005



AST MAY be used as input to:



AI agents

rule engines

visualization tools

code generators

9\. Critical Insight



ここが一番重要です：



WES AST is NOT a representation of workflow

WES AST is a representation of reasoning about workflow



10\. Why this matters



これでWESはこうなります：



Evidence

&#x20; ↓

AST (unified model)

&#x20; ↓

Discovery Engine

&#x20; ↓

Review Engine

&#x20; ↓

Evolution Engine

&#x20; ↓

Improved AST

