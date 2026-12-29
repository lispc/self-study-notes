# AGENTS.md

QFT/量子力学/凝聚态/广义相对论/数字电路/数学自学讲义仓库（"学习仓库"）。主要内容：根 `README.md`（书库入口）+ 十七本书各自一个顶层目录（数学线：`abstract-algebra/`、`topology/`、`analysis-pde/`、`algebraic-geometry/`、`number-theory/`、`logic-set-theory/`；物理线：`classical-mechanics/`、`electrodynamics/`、`general-relativity/`、`quantum-mechanics/`、`thermal-physics/`、`qft-sm/`、`condensed-matter/`、`computational-many-body/`、`quantum-gravity/`、`string-twistor/`；计算机线：`digital-design/`；各含 `README.md` 路线图与 `docs/` 笔记）+ 论文阅读专栏 `paper-reading/`（`README.md` 是论文索引，`docs/` 是逐篇思路摘要）+ `serve.py`（本地预览服务器）。笔记为简体中文，含 LaTeX 公式。

## 目录与文件约定

- 仓库 = 多本"书"并列：`<书名>/README.md` 是该书的路线图/目录，`<书名>/docs/` 是笔记。
- 量子力学书笔记路径：`quantum-mechanics/docs/NN-文档名.md`，平铺编号，与凝聚态书同风格，编号对应该书 README 目录的章号，留空位；氢原子一族为 06/06s/06s2/06s3。本书是 QFT 书与凝聚态书的共同上游。
- QFT 书笔记路径：`qft-sm/docs/stage-XX-主题/NN-文档名.md`，编号按阶段内的学习顺序，留空位便于插入。原 stage-00-math 与 stage-02-quantum-mechanics 已独立成量子力学书，原 stage-08-quantum-gravity 与 stage-09-algebraic-quantum-gravity 已独立成量子引力书（`quantum-gravity/`），这四个 stage 目录不再存在。
- 凝聚态书笔记路径：`condensed-matter/docs/NN-文档名.md`，编号对应该书 README 目录的章号，留空位（原第四部分 14–23 章已独立成 `computational-many-body/`）。
- 计算多体物理与量子化学书笔记路径：`computational-many-body/docs/NN-文档名.md`（01–10 含 01s），平铺编号，对应该书 README 目录章号；上游是量子力学书与凝聚态书。
- 量子引力书笔记路径：`quantum-gravity/docs/NN-文档名.md`（01–06），平铺编号，对应该书 README 目录章号；上游是广义相对论书、理论力学书、量子力学书与 QFT 书，直接伴读 `paper-reading/` 首篇。
- 数字电路书笔记路径：`digital-design/docs/NN-文档名.md`，编号对应该书 README 目录的章号，留空位；含 ```verilog / ```bash 代码块。物理书的单位/度规约定不适用于本书。
- 热统书笔记路径：`thermal-physics/docs/NN-文档名.md`，编号对应该书 README 目录的章号，留空位。本书 $k_B$ 默认显式保留（不取自然单位），熵、温度公式以含 $k_B$ 的形式书写，首次出现说明；上游是量子力学书，下游是凝聚态书与 QFT 书。
- 理论力学书笔记路径：`classical-mechanics/docs/NN-文档名.md`，编号对应该书 README 目录的章号，留空位。本书是仓库物理线的起点书（下游链：电动力学 → 量子力学 → 热统 → QFT/凝聚态）。
- 电动力学书笔记路径：`electrodynamics/docs/NN-文档名.md`，编号对应该书 README 目录的章号，留空位。**单位制：高斯制主线**（Maxwell 方程组的无 $4\pi\varepsilon_0$ 形式，首次出现说明），SI 对照收进附录章；狭义相对论收官章与 QFT 书 stage-03 的协变电磁学笔记衔接，注意内容不重复。
- 广义相对论书笔记路径：`general-relativity/docs/NN-文档名.md`，编号对应该书 README 目录的章号，留空位（补充材料用 `NNs`，如 `05s`）。度规号差 $\eta=\mathrm{diag}(-,+,+,+)$（Wald/Carroll 惯例，与 QFT 书相反，首次出现处给出对照），默认 $c=1$、显式保留 $G_N$。本书上游是理论力学书与电动力学书，下游是量子引力书（`quantum-gravity/`）与弦论书（`string-twistor/`）。
- 论文阅读专栏笔记路径：`paper-reading/docs/NN-论文短名.md`，编号是篇目序号。每篇按"问题 → 关键想法 → 论证链 → 结论 → 前置清单"组织，概念首次出现时给仓库内相对路径链接（`../general-relativity/docs/...` 这类），不复制论文的完整推导。`paper-reading/README.md` 是论文索引，新增篇目要同步挂链接。
- 数学六书笔记路径：`abstract-algebra/docs/NN-文档名.md`、`topology/docs/NN-文档名.md`、`analysis-pde/docs/NN-文档名.md`、`algebraic-geometry/docs/NN-文档名.md`、`number-theory/docs/NN-文档名.md`、`logic-set-theory/docs/NN-文档名.md`，平铺编号，对应该书 README 目录的章号，留空位便于后续随 Post-Millennium Problems 系列持续增补（补充章节用 `NNs`，如 `02s`）。物理书的自然单位/度规约定不适用于数学书，但笔记格式模板与 8 条数学渲染规避规则完全适用。
- 弦论/扭量书笔记路径：`string-twistor/docs/NN-文档名.md`，平铺编号，对应该书 README 目录的章号，留空位。第一部分（CFT/SUSY）与第三部分（弦-膜/AdS-CFT）采用 $\eta=\mathrm{diag}(-,+,\dots,+)$；第二部分（扭量理论）对接 QFT 书第 7 阶段旋量螺旋度采用 $(+,-,-,-)$（复化后等价）。上游是 `topology/`（第 5–6 章）、`algebraic-geometry/`（第 9–11 章）、`number-theory/`（第 2、7、21 章）、`qft-sm/`（第 4–8 阶段）与 `general-relativity/`（第 1–5、7、13 章）。
- 新增笔记后必须同步该书 README：十七本书统一把目录条目改为链接；论文阅读专栏同步 `paper-reading/README.md` 的篇目列表。`/<书>/` 目录页就是 README 渲染出来的，漏同步的笔记会出现在目录页底部的"README 未收录的笔记"清单里。
- 跨书引用用相对路径（如凝聚态笔记引用 QFT 笔记：`../../qft-sm/docs/stage-XX/...`）。
- `serve.py` 是两层结构：`/` 书库首页按类别列书（`BOOKS` 字典现有十八项：十七本书 + 论文阅读；分类在 `CATEGORIES`，未归类的落到"其他"）；`/<书>/` 目录页直接渲染该书的 `README.md`（目录单源维护，不另做自动文件罗列），页尾自动附"README 未收录的笔记"兜底清单；新增书时在 `BOOKS` 加一行、在 `CATEGORIES` 对应类别里加 slug 即可。另外：`/<书>`（无尾斜杠）会 301 到 `/<书>/`，README 里的相对链接依赖这个尾斜杠。

## 笔记格式模板

每篇固定结构：`# 标题` + `>` 引用块（路线图位置/前置知识/学习目标）→ `## 1. 一句话总结` → 编号小节 → `## 小结` → `## 自检问题`（恰好 5 题，每题带 `<details markdown="1"><summary>点击显示答案</summary>` 折叠答案，答案要有真实推导）→ `## 参考`（指向具体教材章节）。约定：自然单位 $\hbar=c=1$（首次出现说明）、度规 $\eta=\mathrm{diag}(+1,-1,-1,-1)$、不用图片/emoji。

## 本地预览

```bash
python3 -m venv .venv
.venv/bin/pip install markdown pymdown-extensions   # 若 pip 报 --user 错误，加 --isolated
.venv/bin/python serve.py                           # http://localhost:9000
```

技术栈：Python-Markdown + `md_in_html` + `pymdownx.arithmatex`（generic 模式）+ MathJax 3（CDN）。

## 数学渲染已知坑（都踩过，写作时规避）

1. **相邻 `$$...$$` 块之间必须有空行**。两个独立显示公式紧挨着会被 arithmatex 吞并成一个块，中间的 `$$ $$` 变成公式里的字面字符。
2. **表格单元格内数学不能含裸 `|`**。`|` 被当作列分隔符，会切烂 `$|0\rangle$`、`$|\mathcal M|^2$` 这类记号。用 `\lvert`、`\rvert`、`\lVert`、`\rVert` 代替。若原文是 `\left. ... \right|` 结构（如求值竖线），改 `\right|` 为 `\rvert` 时必须把配对的 `\left.` 一并删掉，否则 MathJax 报 "Extra \left or missing \right"。
3. **`\slashed` 可用**（在 serve.py 的 MathJax 配置里定义为 `\not` 宏）。其他冷门宏不要用，需要时先加进 serve.py 的 `macros`。
4. **正规序记号写 `\colon\!H\!\colon`，不要写 `:H:`**。数学模式里裸冒号是关系符，`:H:=` 会渲染成松散奇怪的间距。
5. **`<summary>` 标签内不要放 `$...$`**：arithmatex 不处理 summary 里的数学，保持纯文字标题。
6. **`<details>` 折叠块**：标签写作 `<details markdown="1">`（默认展开用 `<details open markdown="1">`），内部 Markdown 才能渲染；内容首尾留空行。
7. **数学里的比较符号写 `\lt`、`\gt`，不要写裸 `<`/`>` 紧跟字母**（如 `$k<k_F$`）。HTML 块提取器会把 `<k` 误认成标签开头；单个块偶尔幸存，多个含此模式的折叠块叠加时整页后半截被吞掉（症状：页面在自检问题中间截断、`<details>` 数量对不上）。`\ll`、`\gg` 本来就安全。
8. **显示公式 `$$...$$` 必须独立成段：零缩进、前后各留空行、结尾 `$$` 后无尾随空格**。在 Python-Markdown 里，列表内 4 空格缩进的 `$$...$$` 会被误解析为 `<pre><code>` 代码块导致公式完全不渲染；紧贴正文缺少前导空行的 `$$...$$`（或在 `>` 引用块内缺少纯 `>` 空行）会被降级为行内 `<span class="arithmatex">\(...\)</span>`。若列表项需要带独立显示公式，把列表改写为 `**1.** ...` 段落形式，或在列表项结束段落后另起零缩进的 `$$...$$` 块。

## 修改后验证

服务器实时渲染 `docs/`，改文件无需重启；改 `serve.py` 才需重启。验证步骤：

```bash
# 必须加 --noproxy '*'：shell 有 http_proxy 环境变量，否则 localhost 被送进代理报 502
curl -s --noproxy '*' -o /tmp/check.html -w "%{http_code}" "http://127.0.0.1:9000/<文档相对 docs 的路径>"
```

检查：返回 200；`<details` 出现次数与源文件折叠块数一致；`arithmatex` 出现几十次以上（公式被正确包裹）；正文中无残留 `**`；arithmatex 块内不含字面 `$$`（坑 1 的症状）；表格每行列数一致（坑 2 的症状）。

## Git

- 提交信息用简体中文，概述新增/修改的笔记。
- 不要主动 commit/push，等用户明确要求。
