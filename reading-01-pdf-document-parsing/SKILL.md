---
name: pdf-document-parsing
description: 科研 PDF 结构化解析工作流：多栏阅读顺序还原、章节层级、表格结构、公式与特殊字符保真、扫描件 OCR，全部结果回链原文页码与区块，输出可复核的 result.json。
---

# PDF 文档结构化解析（阅读01）

## 用途与适用条件
将科研 PDF（单栏/双栏/多栏、含表格/公式/图表、可能为扫描件）解析为结构化 JSON 与可编辑 Markdown。适用于文献问答、翻译、笔记、图谱构建的前置解析。
**不适用**：不负责理解公式或图表科学含义，只按结构元素识别；不解析加密且无法解锁的 PDF（见异常处理）。

## 输入契约（运行时固定）
- 原始输入：`/input/case.json`（含 `case_id` 与 `output_contract`）与 `/input/task.md`。
- 材料：`/input` 下实际提供的 PDF 文件；**以实际文件为准，禁止依据文件名/标签脑补内容**。
- 工作目录：`/app/work`（中间产物）；最终产物：`/app/output`（含 `result.json` 与可编辑 Markdown）。

## 可用工具
`pdf-text-tool`（文字层提取）、`pdf-render-tool`（页面渲染/版面图）、`ocr-tool`（扫描件识别）、`scientific-python`（脚本后处理）、`font-discovery`（字体/字符诊断）。

## 工作流（必须按序执行）

### 第 1 步：盘点与分级
1. 读取 `/input/case.json` 记录 `case_id` 与 `output_contract` 全部字段；读取 `task.md` 明确任务边界。
2. 列出 `/input` 下全部 PDF；对每个 PDF 用 `pdf-text-tool` 快速抽取第 1 页与末页，判断：
   - 是否有文字层（`has_text_layer`）；
   - 版面是单栏/双栏/多栏（`layout`）；
   - 是否扫描件（文字层几乎为空 → `needs_ocr=true`）；
   - 是否加密/受限（`encrypted`）。
3. 把这些判断写入 `inventory.json`，作为后续策略依据。

### 第 2 步：版面分析（先于文字提取）
1. 对每一页用 `pdf-render-tool` 渲染出页图，识别：正文区、栏（左右栏）、页眉、页脚、页码、脚注、边注、图表与题注块。
2. 建立 `page_blocks`：每页记录 `page`、`block_id`、`bbox`（归一化坐标）、`kind`（header/footer/body_column/table/figure/caption/footnote/reference/equation）、`reading_index`。
3. **阅读顺序规则**：双栏按“左栏上→左栏下→右栏上→右栏下”，跨栏元素（整页宽表格/图）按版面视觉位置插入；跨页续接段落以“段末无标点且下页开头小写/无缩进”为线索合并。页眉页脚与页码单独归位，绝不混入正文。

### 第 3 步：文字与结构提取
1. 用 `pdf-text-tool` 逐页提取文字层；**禁止**直接拼接裸文本。
2. 按 `page_blocks` 的 `reading_index` 重排为 `reading_order_text`，逐块标注 `page` 与 `block_id`。
3. 章节层级：识别标题/摘要/章节/参考文献的多级编号与字体大小，输出 `sections[]`（`level`、`number`、`title`、`start_page`、`block_id`）。
4. 表格：对 `kind=table` 块做行列重建，处理跨行跨列/合并单元格/多层表头/跨页续表，输出 `tables[]`（`page`、`block_id`、`matrix`、`caption`）。跨页续表用 `continuation_of` 关联。
5. 公式与特殊字符：提取公式及编号，保留上下标/希腊字母/运算符的 Unicode 或 LaTeX 形式，输出 `equations[]`（`page`、`block_id`、`number`、`latex`、`raw_text`）。**符号不明时标注 `[?]`，不得猜测**。
6. 图表题注与参考文献：单独归入 `figures[]` 与 `references[]`，每条带 `page`/`block_id`。

### 第 4 步：扫描件与低质量页
1. `needs_ocr=true` 的页用 `ocr-tool` 识别；识别前可做去噪/纠偏，识别后用“常见错字→术语词典”与字符置信度校验。
2. OCR 结果明确标注 `ocr_confidence` 与 `ocr=true`；低置信片段进 `uncertainty`，不擅自补全。

### 第 5 步：可核验性校验（提交前必做）
逐项自检并写入 `result.checks`：
- 提取文本是否与原文逐字一致（抽样比对 ≥3 处/页）；
- 阅读顺序是否还原原版面（重点检查栏边界、跨栏图、跨页段）；
- 表格行列/合并单元格是否正确；
- 公式上下标/希腊字母是否失真；
- 每段/每表/每公式是否都带 `page` 与 `block_id`；
- 读不出的部分是否如实标注而非猜补。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "status": "success|partial|failed",
  "task_type": "pdf-document-parsing",
  "result": {
    "inventory": {},
    "sections": [],
    "paragraphs": [{"page": 0, "block_id": "", "text": ""}],
    "tables": [],
    "equations": [],
    "figures": [],
    "references": [],
    "reading_order_text": ""
  },
  "sources": [{"location": "p.<n> / <block_id>", "quote": "<原文片段>", "confidence": "high|medium|low"}],
  "uncertainty": ["<未报告/无法判断/OCR低置信项，逐条列明>"],
  "change_records": [{"step": "", "change": "", "reason": ""}],
  "checks": {}
}
```
同时把可编辑解析结果写入 `/app/output/parsed.md`（保留页码与区块标注）。
**所有 `output_contract` 原始字段必须原样保留**；缺失字段写 `null` 并进 `uncertainty`。

## 异常处理
- 加密 PDF：尝试合法解密失败则 `status=failed`，`uncertainty` 说明，不得绕过 DRM。
- 无文字层且 OCR 不可用：`status=partial`，逐页说明哪些页未识别。
- 图片型表格/乱码字体：用 `pdf-render-tool` 出图 + `font-discovery` 诊断，结果进 `uncertainty`。
- 页码错乱：以 `page_blocks` 的视觉顺序为准，`uncertainty` 注明原页码异常。
- 超预算（64 次模型请求 / 900 秒 / 16384 tokens）：**先保存已完成部分**为 `partial`，再增量补充，禁止空手返回。

## 最小调用示例（示例，非正式案例结果）
```text
输入：/input/case.json 指定 case_id="demo"，材料为双栏论文 demo.pdf（8 页）。
执行：按第1–5步解析 → 产出 result.json 与 parsed.md。
示意输出：result.status="success"，sections 含摘要/引言/方法/结果/结论，
   paragraphs[0].location="p.1 / col-l / para-1"，tables[0] 保留合并单元格。
```
