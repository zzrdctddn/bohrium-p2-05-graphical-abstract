# Graphical Abstract（图形摘要）（GAE）· 可执行技术配方

> 本配方回应评审 "more complete and rigorous"。SKILL §2 是原则，本文件是可照做的实现。预算紧时**先读本文件再动手**：把"完整严谨"拆成工具调用、代码骨架、自检命令与填满的账本样例。示例值仅演示**填写粒度**，真实案例必须用材料实际内容替换。

## 0. 工具探测（第一步，约 30 秒，禁止臆断）
```python
import importlib, shutil
for m in ("cairosvg", "PIL", "matplotlib"):
    try:
        mod = importlib.import_module(m); print("OK", m, getattr(mod, "__version__", "?"))
    except Exception as e:
        print("MISS", m, type(e).__name__)
for b in ("inkscape", "rsvg-convert", "pdftoppm"):
    print("BIN", b, shutil.which(b))
```
按探测结果选路径；无某工具时用备选并在 `uncertainties` 写明，不假报已核验。

## 1. 最小代码骨架：叙事四要素台账 → 视觉动线 → 可编辑分层 SVG
关键点：narrative_ledger 抽问题/方法/关键结果/结论各带来源；按四段动线布局、主结论突出；控制元素数保证小尺寸可读；每子图有锚点。
```python
import json, os
N = json.load(open("/app/work/narrative_ledger.json", encoding="utf-8"))
# N: [{"role":"problem|method|result|conclusion","claim","visual","source_anchor"}]
W, H, PAD = 1200, 675, 40
parts = []
for i, n in enumerate(N):
    x = PAD + i*(W-2*PAD)//max(len(N),1)
    w = (W-2*PAD)//max(len(N),1) - 20
    parts.append(f'<g id="sec-{i}" data-role="{n["role"]}" data-anchor="{n["source_anchor"]}">'
                 f'<rect x="{x}" y="120" width="{w}" height="380" fill="#eef" stroke="#336"/>'
                 f'<text x="{x+12}" y="160" font-size="26">{n["role"].upper()}</text>'
                 f'<text x="{x+12}" y="210" font-size="20">{n["claim"]}</text></g>')
svg = (f'<svg xmlns="http://www.w3.org/2000/svg" width="{W}" height="{H}" viewBox="0 0 {W} {H}">'
       '<rect width="100%" height="100%" fill="white"/>'
       '<text x="40" y="60" font-size="32">Graphical Abstract</text>'
       + "".join(parts) + '</svg>')
os.makedirs("/app/output", exist_ok=True)
open("/app/output/graphical_abstract.svg","w",encoding="utf-8").write(svg)
# 有 cairosvg 时导出 PDF/PNG；否则在 uncertainties 写明
try:
    import cairosvg
    cairosvg.svg2pdf(bytestring=svg.encode(), write_to="/app/output/graphical_abstract.pdf")
    cairosvg.svg2png(bytestring=svg.encode(), write_to="/app/output/graphical_abstract.png", output_width=W*2)
except Exception as e:
    print("EXPORT_FALLBACK", type(e).__name__)

```
**硬错误防线**：四要素齐全且各有 source_anchor；数值/单位与论文一致；主结论视觉突出；小尺寸可读（字号≥18）；交可编辑 SVG 非位图。

## 2. 填满的账本样例（演示粒度；真实案例按材料替换）
```json
{
  "case_id": "<原样回填>",
  "status": "success",
  "method": "GAE",
  "artifacts": {
    "editable_source": "/app/output/graphical_abstract.svg",
    "export": [
      "/app/output/graphical_abstract.pdf",
      "/app/output/graphical_abstract.png"
    ],
    "source_map": "narrative_ledger.json：四要素各一条 source_anchor"
  },
  "evidence_map": {
    "problem": {
      "claim": "现有方法在 X 场景耗时长（示例）",
      "role": "problem",
      "source_anchor": "materials[0].pdf 摘要第2句"
    },
    "method": {
      "claim": "提出 Y 方法（示例）",
      "role": "method",
      "source_anchor": "materials[0].pdf 方法节首段"
    },
    "result": {
      "claim": "耗时降低 30%（示例）",
      "role": "result",
      "value": "30%",
      "source_anchor": "materials[0].pdf 结果节表1"
    },
    "conclusion": {
      "claim": "方法可推广（示例）",
      "role": "conclusion",
      "source_anchor": "materials[0].pdf 结论节"
    }
  },
  "export_checks": {
    "format": "SVG/PDF/PNG（实际导出）",
    "resolution": "PNG 600 dpi（实测）",
    "font": "字体名+嵌入（探测）",
    "color": "RGB（实测）",
    "linewidth": "最小线宽 pt（实测）",
    "size_px": "1200x675（按期刊要求实测）"
  },
  "usage_gain_evidence": {
    "baseline": "基础 Agent 堆元素、叙事乱、主结论被淹没",
    "quality_delta": "四要素台账驱动动线布局，逐要素锚定来源、主结论突出",
    "verification": "narrative_ledger.json 四要素可回链；graphical_abstract.svg 分层可编辑"
  },
  "uncertainties": [],
  "human_review_items": [],
  "change_log": [
    {
      "step": 1,
      "action": "抽取四要素并逐条锚定来源与视觉",
      "reason": "保证叙事与可核验"
    }
  ]
}
```
账本条目须**逐项覆盖**主产物要素，`source_anchor` 指回材料页/段/表行；`export_checks` 用探测实测值填写，不留空、不臆测。

## 3. 产物级自检（不是只查 result.json 字段）
```python
import json, os
N = json.load(open("/app/work/narrative_ledger.json", encoding="utf-8"))
M = json.load(open("/app/output/result.json", encoding="utf-8"))["evidence_map"]
roles = {n["role"] for n in N}
assert {"problem","method","result","conclusion"} <= roles, "叙事四要素不全"
for n in N:
    assert n.get("source_anchor"), "要素缺来源: " + n["role"]
svg = open("/app/output/graphical_abstract.svg", encoding="utf-8").read()
assert svg.count('data-anchor=') >= 4, "SVG 子图未逐项锚定"
assert '<text' in svg, "SVG 无可编辑文字"
for f in ("graphical_abstract.pdf","graphical_abstract.png"):
    p = "/app/output/"+f
    if os.path.exists(p): assert os.path.getsize(p) > 500, f + " 过小"
print("产物级自检 PASS：要素", len(N), "证据条目", len(M))

```
再运行一次 `python scripts/verify_result.py /app/output/result.json`（作品内实际路径），两次结论记入 `change_log`。

## 4. 本题"看似完成其实不完整"反模式
- 编造论文没有的结果/数值 → 四要素逐条锚定 source_anchor。
- 叙事顺序混乱、主结论被淹没 → 按 problem→method→result→conclusion 动线布局并突出结论。
- 元素过多小尺寸不可读 → 控制元素数、字号≥18。
- 只给位图 → 交分层可编辑 SVG。
- 尺寸/分辨率未实测写合规 → export_checks 用实测值填。

通用反模式：用占位符冒充真实内容；把无法判断写成事实；声称不存在的 benchmark 分数或软件状态；输出只有位图不可编辑；导出参数未实测却写"合规"。
