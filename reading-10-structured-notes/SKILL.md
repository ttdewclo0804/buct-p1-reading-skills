---
name: literature-structured-notes
description: 文献总结与结构化笔记工作流：章节对齐、字段化论文卡片、知识点条目、来源锚点回链，输出可检索可复用笔记与 result.json。
---

# 文献总结与结构化笔记（阅读10）

## 用途与适用条件
把一篇真实论文整理为“与论文自身章节对齐、字段齐备、每条可回原文、可继续使用”的结构化笔记。适用于单篇精读、多篇横向比较与后续写作引用。
**不适用**：不做脱离原文结构的通篇摘要，不把“作者结论”与“作者引用他人结论”混淆。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`）、`/input/task.md`；材料为实际论文文件。
- 先完成解析（可复用 `pdf-document-parsing`），取得页码/段落/图表锚点。

## 工作流（必须按序执行）

### 第 1 步：建立章节骨架
1. 识别论文自身章节（摘要/引言/方法/结果/讨论/结论/参考文献等）及层级。
2. 骨架必须与论文章节顺序一致，**禁止套用通用摘要模板**；每章记录 `section_id`、`title`、`start_page`。

### 第 2 步：字段化论文卡片
按统一字段抽取，每字段带锚点：
- `research_question`（研究问题/假设）、`gap`（空白）、`data`（数据/对象）、`method`（方法与条件）、`main_findings`（主要发现）、`conclusions`、`limitations`（局限与前提条件）、`keywords`。
- **前提条件必须与结论绑定**：只记录“在 XX 条件下”成立的内容，去掉条件即篡改。

### 第 3 步：章节摘要 + 知识点条目
1. 按章节写“目的—方法—结果—结论”摘要，保留章节间承接关系。
2. 拆出 `knowledge_points[]`：重要概念、变量、方法、结论，每条 `kp_id`、`claim`、`section_id`、`anchor`（页码/段落/图表/公式）、`evidence_quote`、`type`（定义/方法/结果/结论/局限）。
3. 术语/缩写/同义表述归一：同一概念给唯一 `concept_id`，标注别名，避免条目重复或自相矛盾。

### 第 4 步：来源锚点与冲突标注
1. 每条笔记必须能回到原文位置（`page`+`paragraph`/`table`/`figure`/`equation`）。
2. 区分 `直接证据` 与 `间接推论`；对“未报告 / 无法判断 / 材料冲突”逐条写入 `uncertainty`。
3. 多篇比较场景：字段对齐后可并排比较，冲突结论显式标注 `conflicting`。

### 第 5 步：可核验性校验
- 骨架是否与原文章节一一对应；
- 每个字段/知识点是否都有锚点；
- 数值/变量/条件是否与原文一致；
- 是否区分作者结论与他引结论；
- 局限是否落到具体条件而非套话。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "status": "success|partial|failed",
  "task_type": "literature-structured-notes",
  "result": {
    "paper_card": {"research_question": "", "gap": "", "data": "", "method": "", "main_findings": [], "conclusions": "", "limitations": [], "keywords": []},
    "sections": [{"section_id": "", "title": "", "summary": "", "anchor": ""}],
    "knowledge_points": [{"kp_id": "", "concept_id": "", "claim": "", "anchor": "", "evidence_quote": "", "type": ""}],
    "concepts": [{"concept_id": "", "preferred": "", "aliases": []}]
  },
  "sources": [{"location": "p.<n>/<block>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<未报告/无法判断/冲突项>"],
  "change_records": [{"kp_id": "", "change": "", "reason": ""}],
  "checks": {"section_aligned": true, "anchors_complete": true, "facts_consistent": true}
}
```
另写 `/app/output/notes.md`（可检索 Markdown，含锚点）。保留 `output_contract` 全部字段。

## 异常处理
- 双栏错序/扫描件：先修正解析，锚点仍以页面为准。
- 图表公式缺失：笔记标注“未见”，不编造。
- 超长文：按章节分批处理，先保存已完成章节。
- 非中文论文：术语保留原文并给中文解释，避免误译歧义。
- 超预算：保存 `partial` 已完成章节，绝不返回空骨架。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料为一篇 12 页实验论文。
执行：建骨架 → 填论文卡片 → 拆知识点 → 锚点校验 → 输出 notes.md。
示意输出：paper_card.limitations 含“仅在 300 K、1 atm 下测得”，knowledge_points 每条 anchor 可回原文。
```
