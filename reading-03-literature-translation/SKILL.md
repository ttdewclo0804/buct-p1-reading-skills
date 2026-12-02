---
name: literature-translation
description: 科研文献翻译工作流：术语表强制一致、长文分段续译、段落级双语对照、译文核验清单，全部译文回链原文位置并可复核。
---

# 文献翻译（阅读03）

## 用途与适用条件
把真实科研论文（或指定段落区间）翻译为目标语言并输出段落级双语对照，确保术语一致、段落完整、指代/否定/限定/数字/单位/公式/文献编号不失真。
**不适用**：不润色改写原意、不省略未译部分、不对扫描模糊处猜测。

## 输入契约（运行时固定）
- `/input/case.json`（`case_id`、`output_contract`、目标语言 `target_language`）、`/input/task.md`。
- 材料为实际 PDF/文档；先解析（必要时参考 `pdf-document-parsing` 流程），以实际文件为准。

## 工作流（必须按序执行）

### 第 1 步：边界与术语准备
1. 读取 `case_id`、任务要求与目标语言；确定翻译范围（全文或指定段落区间）。
2. **建立术语表** `glossary.json`：从标题/摘要/关键词/正文高频名词抽取术语，逐条给 `source`、`target`、`first_appearance`（页码/段）、`notes`。同一术语全篇只允许一个译名。
3. 抽取对象包含：领域术语、缩写（首次出现给全称+缩写）、材料/方法/指标名、专有名词。

### 第 2 步：语义分段（先分段后翻译）
1. 按语义边界切分段落，处理跨页、跨栏、跨章节续接；每段给 `segment_id`、`page`、`source_text`、`段号`。
2. 携带上文已定术语与必要上下文逐段翻译；**每段译文必须与原文段一一对应**，不漏段、不重复、不错位。

### 第 3 步：逐段翻译与保护项
1. 逐段翻译，目标语言通顺但**信息优先**，不做脱离原文的改写。
2. 保护项（翻译中必须原样或等价保留）：数字与单位、公式与编号、图表编号、文献引用标记、否定与限定条件、因果/让步关系、指代对象。
3. 每段输出：`source_text`、`target_text`、`译法依据`（术语依据 / 语法依据）、`status`（translated / partial / untranslated）。

### 第 4 步：双语对照与译后核验
生成 `bilingual_alignment`（段落级原文—译文对齐），并逐项自检：
- **术语一致性**：标题/摘要/正文/图注/结论中同一术语译名是否统一；
- **完整性**：段号是否与原文一一对应，跨页/跨栏是否接续正确；
- **关系准确性**：指代、否定、限定、因果/让步、数字单位、公式与文献编号是否一致；
- **未译/不确定**：模糊或扫描不清处是否显式标注，不擅自定义。

### 第 5 步：产出
写 `/app/output/result.json` 与 `/app/output/translation.md`（双语对照，含段号与页码）。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "status": "success|partial|failed",
  "task_type": "literature-translation",
  "result": {
    "target_language": "",
    "glossary": [{"source": "", "target": "", "first_appearance": "", "notes": ""}],
    "segments": [{"segment_id": "", "page": 0, "source_text": "", "target_text": "", "status": "", "basis": ""}]
  },
  "sources": [{"location": "p.<n> para.<k>", "quote": "<原文>", "confidence": "high|medium|low"}],
  "uncertainty": ["<未译/不确定/扫描模糊项>"],
  "change_records": [{"segment_id": "", "change": "", "reason": ""}],
  "checks": {"term_consistency": true, "segment_completeness": true, "relation_fidelity": true}
}
```
保留 `output_contract` 全部原始字段。

## 异常处理
- 文字层缺失/扫描件：先 OCR，识别不清处 `status=partial` 并逐段标注。
- 公式/表格为图片：原文保留公式编号与图编号，译文处标注“见原文 Eq.(n)/Table n”。
- 参考文献无法解析：保留文献标记，`uncertainty` 说明。
- 语言混杂（中英混排）：先按句子边界切分，仅翻译需翻译部分，保留专有名词原样。
- 超预算：先保存已完成段落为 `partial`。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，target_language="中文"，材料为英文论文第2–4节。
执行：建术语表 → 分段 → 翻译 → 核验 → 输出双语对照。
示意输出：segments 段号与原文一致；glossary 中 "ab initio molecular dynamics" 全篇统一译为"从头算分子动力学"。
```
