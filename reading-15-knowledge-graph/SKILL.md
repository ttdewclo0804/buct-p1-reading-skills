---
name: literature-knowledge-graph
description: 文献知识图谱构建工作流：实体识别、别名归一、关系抽取（仅建有证据支持的关系）、来源绑定、图谱查询与可读导出，节点边均回原文。
---

# 文献知识图谱构建（阅读15）

## 用途与适用条件
从论文抽取科研实体与关系，构建可查询、可回原文的知识图谱，支持别名归一、来源绑定与增量更新。
**不适用**：不抽取模型凭常识补全的“想象实体”；不把共现/转述/推测当成直接关系。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为实际论文。
- 先解析取得页码/段落/图表锚点。

## 实体与关系类型（按实际抽取，不预设结论）
- 实体：研究者、材料、方法、任务、指标、结论、数据集等；每实体记录 `entity_id`、`name`、`type`、`source_text`、`location`、`stance`（作者自述/他人转述）。
- 关系：`uses`、`compares`、`outperforms`、`supports`、`contradicts`、`derives`、`evaluates` 等；方向与适用条件必须与原文一致。

## 工作流（必须按序执行）

### 第 1 步：实体识别（抽得准）
1. 从正文/图表题注/表格抽取真实出现的科研对象；每条保留 `source_text` 原文与 `location`。
2. 标注 `stance`：作者自述的实体 vs 引用他人工作的转述，避免张冠李戴。

### 第 2 步：别名归一与实体对齐（对得齐）
1. 处理缩写、大小写、全称/简称、同义表述；同名冲突区分。
2. 建立 `canonical_id` + `aliases[]`，记录 `merge_evidence`（合并依据原文位置）；不确定时**宁可不合并**并标注 `ambiguous`。

### 第 3 步：关系抽取（连得对）
1. 只建立有证据支持的关系；明确 `relation_type`、`direction`（from→to）、`conditions`、`evidence`（引原文）、`evidence_strength`（direct/indirect）。
2. 禁止把共现、综述转述或推测当直接关系；综述转述标注 `source=survey`。

### 第 4 步：来源绑定与查询验证（查得到、回得去）
1. 每个节点与每条边保存 `paper_id`、`location`、`evidence_quote`。
2. 至少完成 3 个真实查询，输出结果子图 + 支撑证据 + 无法确定的关系。

### 第 5 步：增量更新与导出
1. 加入新论文时保留既有节点/编号，说明新增、合并、冲突关系处置。
2. 导出可读图谱文件（JSON / GraphML / DOT 说明），每节点边可回原文。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "status": "success|partial|failed",
  "task_type": "literature-knowledge-graph",
  "result": {
    "nodes": [{"node_id": "", "canonical_id": "", "name": "", "type": "", "source_text": "", "location": "", "stance": ""}],
    "aliases": [{"canonical_id": "", "alias": "", "merge_evidence": ""}],
    "edges": [{"edge_id": "", "from": "", "to": "", "relation_type": "", "conditions": "", "evidence": "", "evidence_strength": "direct|indirect", "location": ""}],
    "queries": [{"query": "", "result_subgraph": [], "evidence": [], "unresolved": []}]
  },
  "sources": [{"location": "p.<n>/<block>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<无法确定的关系/歧义实体/冲突项>"],
  "change_records": [{"element": "", "change": "", "reason": ""}],
  "checks": {"entities_real": true, "relations_evidenced": true, "aliases_aligned": true, "anchors_complete": true}
}
```
另写 `/app/output/graph.json`（可读图谱）。保留 `output_contract` 全部字段。

## 异常处理
- 共现/转述关系：不建边，进 `unresolved`。
- 同名实体冲突：建两个 node，`ambiguous` 标注。
- 证据不足：`status=partial`，边标 `evidence_strength=indirect` 或 `unresolved`。
- 超预算：先导出节点与已确认边。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料为两篇相关论文。
执行：抽实体 → 别名归一 → 抽关系 → 查询验证 → 导出 graph.json。
示意输出：材料 "CH3NH3PbI3" 与 "MAPbI3" 合并为同一节点；"outperforms" 边带原文证据与页码。
```
