WES Execution Architecture（v1.0）



ここでやることはシンプルです：



ASTをどう動かすかを定義する



1\. 全体アーキテクチャ



まず構造です：



&#x20;           ┌──────────────────────┐

&#x20;           │     Evidence         │

&#x20;           └─────────┬────────────┘

&#x20;                     ↓

&#x20;           ┌──────────────────────┐

&#x20;           │   Discovery Engine   │

&#x20;           │ (AST Builder)        │

&#x20;           └─────────┬────────────┘

&#x20;                     ↓

&#x20;           ┌──────────────────────┐

&#x20;           │   WES AST Model      │

&#x20;           └─────────┬────────────┘

&#x20;                     ↓

&#x20;       ┌─────────────┼─────────────┐

&#x20;       ↓             ↓             ↓

┌────────────┐ ┌────────────┐ ┌──────────────┐

│ Review     │ │ Evolution  │ │ Visualization │

│ Engine     │ │ Engine     │ │ Engine        │

└────────────┘ └────────────┘ └──────────────┘

&#x20;       ↓             ↓

&#x20;  Findings     Evolution Plan

2\. コア思想



WES Executionはこういう設計です：



① Single Source of Truth = AST



すべてのエンジンはASTだけを見る



② Engines are stateless



各Engineは状態を持たない



Input: AST

Output: Result

③ Phase separation is strict

Discovery → AST生成

Review → AST評価

Evolution → AST変換

3\. Engine Definitions

3.1 Discovery Engine

Evidence → Workflow AST

役割

Evidenceを解析

AST構築

Responsibility / State / Boundary抽出

ルール

推論しても良いがEvidenceベースのみ

Review知識は使わない

3.2 Review Engine

AST → Findings

役割

AST構造評価

WESルール適用

Violation / Recommendation生成

重要

ASTは変更しない

評価のみ行う

3.3 Evolution Engine

(AST + Findings) → New AST

役割

Findingsをもとに構造改善

Responsibility分割

Guarantee修正

State最適化

重要

ASTを“改変する唯一の層”

4\. Execution Contract

EC-001



All engines MUST accept AST as input.



EC-002



Discovery Engine MUST NOT consume Findings.



EC-003



Review Engine MUST NOT modify AST.



EC-004



Evolution Engine MUST use Findings as primary input.



EC-005



All outputs MUST remain traceable to AST nodes.



5\. Execution Lifecycle

\[1] Evidence

&#x20;    ↓

\[2] Discovery Engine

&#x20;    ↓

\[3] AST

&#x20;    ↓

\[4] Review Engine

&#x20;    ↓

&#x20;    Findings

&#x20;    ↓

\[5] Evolution Engine

&#x20;    ↓

\[6] Updated AST

6\. Key Insight（かなり重要）



ここでWESは完全に“言語化”されています：



WES is now a compiler pipeline

Evidence → AST → Analysis → Transformation → New AST

7\. Execution Modes（重要）



WES Engineは3つのモードで動きます：



7.1 Batch Mode

全体解析

CI / CI-like用途

7.2 Incremental Mode

変更差分のみ処理

AI agent向き

7.3 Interactive Mode

ユーザー対話型

Debug / exploration

8\. Error Model

EM-001



Invalid AST MUST fail Review Engine first.



EM-002



Missing Evidence MUST degrade Confidence, not crash execution.



EM-003



Evolution conflicts MUST generate multiple Evolution paths.



9\. Critical Design Insight



ここが一番重要です：



WES Execution is NOT a workflow system



ではなく



WES Execution is a reasoning compiler



10\. Final Mental Model

WES Language

&#x20;   ↓

AST (Intermediate Representation)

&#x20;   ↓

WES Engine (Compiler)

&#x20;   ↓

Findings / Evolution

