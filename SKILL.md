---
name: ga-abstract
description: 面向「Graphical Abstract（图形摘要）」任务的 Agent Skill：依据论文材料把核心问题—方法—结果—结论浓缩成一眼可读、元素可溯源、可编辑、可合规导出的图形摘要。当用户要求Graphical Abstract（图形摘要）、需要可编辑源文件与合规导出件、并要求每个关键元素/每页可回溯来源时使用。输出含核心账本、可编辑主产物、导出检查与自检结果。
version: 6.0.0
license: MIT
---

# Graphical Abstract（GAE）

> **执行铁律**：图中/页中每个科学实体、数值、单位、引用都必须来自 `/input/case.json` 与材料原文；禁止补造。你的工作是**抽取真实内容**，布局/渲染/导出交给随 Skill 提供的确定性构建器。
> **本题焦点**：单页内研究问题/方法/核心结果/结论自洽；对象空间因果位置、箭头方向、颜色长度面积编码、比例尺单位条件标签均可回查。

## 0. 组织方冻结工作单（v20，最高优先）

本题固定工作单 = `graphical_abstract`。先锁定下列硬约束，再执行 §1：
1. 从材料抽 **四要素—面板账本**：研究问题、方法路线、核心结果、结论各占明确面板；每个面板的实体、数值、单位、图例和视觉通道（颜色/长度/面积/亮度）逐条带 `source_anchor`（图号/段落/表行）。
2. 交付 `graphical_abstract.svg`（分层 `<g>`、文字与图例可编辑）+ PDF/PNG 真实预览；若 case.json 提供起始图，必须就地编辑、保留原图层。若随包构建器/参考文件缺失，直接手写 SVG，不得停摆。
3. 硬检查：阅读顺序为问题→方法→结果→结论；颜色/长度/面积与数据逐项对应且灰度可读；图例、比例尺、单位、条件齐全；不得出现材料外实体或数值；导出检查只写实测参数。
4. `result.json` 的 `evidence_map` 逐条指向面板/图元与来源，`status` 如实；本节优先于信息图式装饰。

### v21 交付闸（§0 之后、交付前执行）

1. `result.json` 取 `output_contract` 与本节字段并集，新增 `workorder_checks`：键为本工作单每条硬检查，值为 `{"passed": true|false, "evidence": "<产物文件/图层/页码/表行>"}`；任一 false 同时写入 `uncertainties`，禁止空对象或全 true 无证据。
2. 主产物与 `evidence_map` 一一对应：每个关键图元/面板/页在映射表中恰好一条。四面板（问题/方法/结果/结论）齐全，每面板至少一条来源证据；图例与数据编码逐项对应。 PPTX 类另写 `preserved_elements`（起始 deck 的母版/版式/占位符/页脚逐项列出；无起始 deck 写 `not_provided`）。
3. 先落盘 `result.json` + 主产物，再补检查；预算不足保留诚实 `partial`，不得因补检查把已有文件覆盖成空文件。
4. 导出件只写实测参数；未实测项标 `not_measured`，不得照抄示例值。

### v22 严谨性与增益证据链（交付前执行，务实不堆砌）

评委反馈恒为 "more complete and rigorous"（通用模板）；真正拉开差距的是评分中「使用增益 25」「创新增益 15」。在 `result.json` 增加 `rigor_evidence`，五项只对真实产物计数/定位，禁止编造 benchmark 或空话：
1. `anchor_coverage` = 带 `source_anchor` 的关键元素数 / 关键元素总数（记为 "a/b" 形式（a、b 均为实测整数，如 3/5）），取 `build_report.json` 实测；无起始产物写 0 并列入 `uncertainties`。
2. `claim_evidence_rate` = 有 `evidence_map`/`page_evidence_map` 条目的主张数 / 主张总数；PPTX 类按页计。
3. `preserved_count` = 起始文件就地保留的可编辑元素数（母版/版式/占位符/图层/文字）；无起始文件写 `not_applicable`，不得伪造。
4. `baseline_contrast` = 一句可核验对照：四面板账本 + 视觉通道—数据对应相对直接拼信息图，多产出了每面板一条来源证据与图例逐项对应；指向 build_report.json 的面板/锚点计数。 无真实差异写 `not_observed`。
5. `innovation` = 相对朴素做法的一项可验证机制（账本驱动重绘 / 源保留就地编辑 / 逐元素证据锚定 / 逐页主张—证据映射），并指向产物中可见的字段或图层名。

任一计数为 0 或字段缺失必须在 `uncertainties` 写明原因；本节不为凑字段新增空产物，也不覆盖已落盘的主产物。

### v24 真实产物完成度锚点（务实优先，追求 complete & rigorous）
交付前实测三项写入 `result.json`：① 图形摘要含背景/方法/结果/结论四要素，每要素指向源材料；② 每个视觉元素（图示/箭头/文字）带 `source_anchor`，无科学实体臆造；③ 导出矢量 PDF + PNG，分辨率/字体/色彩空间实测填写。任一未达标记 `partial`，禁止用装饰元素替代科学内容。

### v25 交付前语义一致性自检
落盘前回读 `result.json`：确认图形摘要四要素（背景/方法/结果/结论）齐全且各有源材料指向，导出件参数与实测一致；不写与产物矛盾的要素说明。

### v26 语义一致性复核（交付前执行）
图形摘要交付前复核：① 四面板（背景/方法/结果/结论）齐全且顺序正确；② 每面板核心视觉对应材料中的实证结果，无编造图像；③ 可编辑分层与导出件一致；④ 面板数、关键元素数与账本一致。

### v27 交付优先级（紧预算下先做对这件事）
本题是完整包：随包 build_artifact.py 与 references/recipe.md 真实存在，必须用构建器生成图形摘要，禁止手写替代。四面板（背景/方法/结果/结论）齐全且顺序正确，每面板核心视觉对应材料中的实证结果；先落盘 result.json 骨架再出图。

## 1. 执行流程（严格按顺序，预算 64 请求 / 900 秒）

1. **先落盘**：立即在 `/app/output/result.json` 写入 `{"case_id": "<原样回填>", "status": "partial"}`，确保预算耗尽也有文件。
2. **读真实输入**：用工具打开 `/input/case.json` 与材料文件（PDF 要真解析，不按标签臆测）。若 case.json 有 `output_contract`，`result.json` 逐字保留其每个字段键名并回填 `case_id`。
3. **抽取内容**（你唯一需要动脑的事）：从材料抽 实体、关系类型与方向、分组、图例项（每条带来源），每条带 `source_anchor`（材料文件+段落/页码/图表号）。**每条都要能在材料里指出来**。
4. **一键构建**：把抽取结果写成 `/app/work/spec.json`（格式见 §2 / `examples/spec_example.json`），运行：
   ```
   python /skills/weekly-skill/scripts/build_artifact.py --spec /app/work/spec.json --out /app/output --name deliverable
   ```
   构建器自动生成 分层可编辑 SVG（文字可选/图层可拆）+ PDF + PNG 预览。**你不需要填写任何 x/y 坐标**——布局自动完成。检查 `/app/output/build_report.json` 的 `missing_source_anchor` 必须为 0；非 0 就补 source_anchor 重跑一次。
5. **完成 result.json**：把 `status` 更新为 `success`（若材料缺失/无法完成则 `partial`/`blocked`），填入 artifacts 路径、evidence_map、export_checks、usage_gain_evidence、uncertainties、change_log。字段要求见 §3。
6. **自检一次**：运行 `python /skills/weekly-skill/scripts/verify_result.py /app/output/result.json`，修明显问题即可，不必循环到 PASS。

## 2. spec.json 格式（零坐标，只填科学内容）

**先读 `references/recipe.md` 与 `examples/spec_example.json` 获取完整字段说明。** 下面的结构示意中，尖括号 `<...>` 表示要用材料真实内容替换的占位，真实提交时不得保留占位符：

```json
{
  "mode": "svg",
  "case_id": "<回填>",
  "title": "<图标题，来自材料>",
  "elements": [
    {"id":"e1","label":"<实体名，来自材料>","kind":"gene|process|stimulus|...","group":"<分组>","source_anchor":"materials[0].txt 第2段"}
  ],
  "relations": [
    {"from":"e1","to":"e2","type":"activate|inhibit|...","label":"<关系词>","source_anchor":"materials[0].txt 第3段"}
  ],
  "legend": [{"label":"<组说明>","group":"<分组>"}]
}
```
`elements`/`relations` **不要写 x/y/w/h**，构建器按依赖深度自动分层布局。抑制/inhibit 会用 T 形端点，激活/activate 用箭头，自动区分。

## 3. result.json 最小补充集（若 case.json 带 output_contract 以其为准并取并集）

```json
{
  "case_id": "<原样回填>",
  "status": "success|partial|blocked",
  "method": "GAE",
  "artifacts": {"editable_source": "<主产物路径>", "export": ["<预览 .pdf/.png>"], "source_map": "<账本/映射表路径>"},
  "evidence_map": {"<元素/页id>": {"claim": "<结论>", "source_anchor": "<材料定位>"}},
  "export_checks": {"format": "<实际格式>", "resolution": "<实测>", "font": "<实测>", "color": "<实测>"},
  "usage_gain_evidence": {"baseline": "不用本方法会怎样", "quality_delta": "实际多做了什么", "verification": "指向产物文件/字段"},
  "uncertainties": [], "human_review_items": [],
  "change_log": [{"step": 1, "action": "<动作>", "reason": "<原因>"}]
}
```
`partial` 必须写 `uncertainties`；增益无真实差异写 `not_observed`，禁止编造量化收益或 benchmark 分数。

## 4. 本题验收焦点
核心发现可视化为单页图形摘要；关键实体/数值来自论文；分层源文件+合规导出

## 5. 异常处理
材料缺失/无法判断 → 标 `partial`/`blocked` 写明缺什么，不臆测；来源矛盾 → 并列记录各自来源进 `human_review_items`；图表无法提取 → 标不确定；构建器报错 → 看 `build_report.json.warnings`，补 source_anchor 或改用可编辑源兜底；预算将尽 → 保持已落盘的部分结果。

## 6. 生态与资源
`references/`：方法/字段字典/反例/自检清单；`assets/`：可编辑骨架与模板；`examples/`：最小调用示例（已标注示意，非真实案例答案）；`scripts/build_artifact.py`：零坐标构建器（svg/chart/pptx 三模式，依赖缺失自动降级）；`scripts/verify_result.py`：交付前自检。
