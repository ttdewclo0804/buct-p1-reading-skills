---
name: nanopublication-builder
description: Nanopublication 构建工作流：把论文结论拆成单一可验证断言、绑定最小充分证据与原文位置、补齐来源元数据、质量检查并导出机器可读结构。
---

# Nanopublication 构建（阅读14）

## 用途与适用条件
把真实论文关键结论拆解为“各自可判断真假”的最小断言，每条绑定证据、原文位置与来源元数据，输出机器可读的 Nanopub 结构（JSON/RDF-ready）。
**不适用**：不把整段塞进一个断言；不把间接推论写成直接证据；不自行补造来源。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`、目标序列化格式）、`/input/task.md`；材料为实际论文。
- 先解析并取得页码/段落/图表/公式锚点。

## 核心概念
一条 nanopublication = `assertion`（断言）+ `provenance`（来源）+ `pubinfo`（发布元数据）。本 Skill 输出 `assertion`、`evidence`、`source_metadata`、`checks` 四组结构。

## 工作流（必须按序执行）

### 第 1 步：断言拆解（拆得细）
1. 从论文结论段/摘要/结果中抽取可判断真假的陈述。
2. 复合句拆为单一句：并列拆开、因果拆为“前提 + 结论”、条件与限定范围写入断言本身。
3. 每条 `assertion_id`、`statement`（单一命题）、`predicate_type`（claims / supports / contradicts / proposes / reports）、`conditions`（适用条件）、`scope`（对象/样本范围）。
4. **避免**：主体混用、把“建议/推测”写成“已证实”。

### 第 2 步：证据绑定（对得上）
1. 为每条断言找**最小充分证据片段**：能单独支撑该断言的最短原文区间。
2. 记录 `evidence_id`、`assertion_id`、`quote`（原文）、`location`（页码/段落/图/表/公式）、`evidence_type`（direct / indirect）。
3. 区分直接证据与间接推论：间接推论必须 `evidence_type="indirect"` 并说明推理链。

### 第 3 步：来源元数据（追得回）
每条断言记录：论文标识（title/DOI/arXiv/URL）、作者、年份、版本、数据集或数据来源、章节位置，支持回溯与去重。

### 第 4 步：质量检查（读得懂、判得清）
逐条自检并写入 `checks`：
- 断言是否单一可验证、是否过宽；
- 证据是否最小充分、是否真正支撑；
- 关系类型是否正确、主体是否混淆；
- 来源是否缺失、间接推论是否被误标为直接；
- 导出结构是否符合约定字段与序列化形态（下游可直接解析）。

### 第 5 步：结构化导出
按 `output_contract` 要求导出 JSON（必要时给出 RDF/N-Quads 转换说明），每条断言可回原文。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "status": "success|partial|failed",
  "task_type": "nanopublication",
  "result": {
    "assertions": [{"assertion_id": "", "statement": "", "predicate_type": "", "conditions": "", "scope": ""}],
    "evidence": [{"evidence_id": "", "assertion_id": "", "quote": "", "location": "", "evidence_type": "direct|indirect"}],
    "source_metadata": [{"assertion_id": "", "title": "", "doi": "", "authors": [], "year": 0, "version": "", "section": ""}]
  },
  "sources": [{"location": "p.<n>/para.<k>", "quote": "", "confidence": "high|medium|low"}],
  "uncertainty": ["<证据不足/主体混淆/来源缺失项>"],
  "change_records": [{"assertion_id": "", "change": "", "reason": ""}],
  "checks": {"single_verifiable": true, "evidence_minimal": true, "relation_correct": true, "source_complete": true}
}
```
保留 `output_contract` 全部字段；导出文件另存 `/app/output/nanopubs.json`（或 `.nq`）。

## 异常处理
- 无法找到证据的断言：`status=partial`，断言保留但 `evidence_type="unavailable"` 并进 `uncertainty`，不删断言、不补证据。
- 作者自述与他引转述混淆：来源元数据标注 `self_report` vs `cited_claim`。
- 扫描件/公式缺失：证据引图/公式编号，`uncertainty` 说明。
- 超预算：先导出已完成断言，增量补充。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料为含结论段的论文。
执行：拆断言 → 绑证据 → 补元数据 → 质检 → 导出 nanopubs.json。
示意输出：一条复合结论拆为 3 条断言，各自有 direct 证据与页码；间接推论明确标注 indirect。
```
