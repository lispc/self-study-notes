# 学习仓库

自学讲义仓库，目前十七本书加一个论文阅读专栏（持续写作中），分四类：

## 数学

现代数学主线六本，从工科本科数学（微积分、线性代数、复变函数）出发，覆盖 John Baez *Post-Millennium Problems* 系列、魔群月光、复几何与现代集合论基础：

- **[抽象代数](abstract-algebra/README.md)** — 群、环、域、有限域 $\mathbb{F}_{p^n}$、伽罗瓦理论、群表示、散在单群，以及同调代数、群上同调与谱序列，数学线的共同代数地基。
- **[拓扑学](topology/README.md)** — 点集拓扑、基本群、同调与上同调、纤维丛与示性类、高阶同伦群与 Eilenberg–MacLane 空间 $K(G,q)$，以及 2D/3D/4D 低维流形拓扑（含光滑四维地理学 $11/8$ 与植物学 Kirby/纽结手术）。
- **[分析与偏微分方程](analysis-pde/README.md)** — 测度与 $L^p$ 空间、Hilbert 空间谱理论、积分核算子、复分析与对数位势理论，以及 Sobolev 空间、椭圆与 Stokes 算子谱、Navier–Stokes 数学理论、湍流反常耗散、Ricci 流与 Monge–Ampère 几何分析。
- **[代数几何](algebraic-geometry/README.md)** — 从仿射/射影簇、椭圆曲线与阿贝尔簇，走到概形与点函子、Hasse–Weil Zeta 函数、Weil 猜想、$\ell$-进平展上同调与 Grothendieck 动机。
- **[数论与自守形式](number-theory/README.md)** — 从黎曼 $\zeta$ 函数、Dirichlet / Dedekind / Artin $L$-函数，经 $p$-进数、阿代尔环与模形式，合龙到尖点自守表示、朗兰兹互反律与大黎曼猜想。
- **[数理逻辑与公理集合论](logic-set-theory/README.md)** — 从 ZFC、选择公理光谱、哥德尔可构造宇宙 $L$ 与 Cohen 力迫法出发，攀登大基数天梯与决定性公理（$\mathrm{AD}$），通向平稳塔、$\mathrm{HOD}$ 二分与 $\mathbb{P}_{\max}$ 内模型前沿。

## 物理

物理线十本，按依赖顺序排列：

- **[理论力学](classical-mechanics/README.md)** — 对称性推出作用量、几何化收尾到混沌、KAM、经典场与流体力学，是量子理论与连续介质力学的共同起点。
- **[电动力学](electrodynamics/README.md)** — 场概念与狭义相对论的诞生地，高斯制主线，通向 QFT 的第一座桥。
- **[广义相对论](general-relativity/README.md)** — 时空几何即引力：微分几何、Einstein 方程、零超曲面与带边界的作用量——量子引力书的几何前置（与量子力学并行读）。
- **[量子力学](quantum-mechanics/README.md)** — 从旧量子论到多体语言，是热统、QFT 与凝聚态三本书的共同上游。
- **[热力学与统计力学](thermal-physics/README.md)** — 宏观唯象薄层开路、微观统计为主体、公理化与基础问题封顶，并延伸至 Bethe Ansatz、Yang–Baxter 方程、弦假设、TBA 与量子传递矩阵，是凝聚态与 QFT 两本书里统计工具的源头。
- **[量子场论与标准模型](qft-sm/README.md)** — 从经典场论、费曼图与重整化走到标准模型拉氏量，含构造性场论与现代散射振幅支线。
- **[凝聚态物理入门导论](condensed-matter/README.md)** — 从晶格振动到拓扑物态、强关联，以及 FDQC/QCA、SPT 群上同调、格点 't Hooft 反常与高阶广义对称性分类，与场论及代数拓扑笔记大量互相引用。
- **[计算多体物理与量子化学](computational-many-body/README.md)** — 从 FCI/ED 与高斯基组到 MP2/CCSD(T)、DFT、GW/DMFT、CASSCF、DMRG、QMC 与机器学习势的从头算电子结构全阶梯。
- **[量子引力与代数量子引力](quantum-gravity/README.md)** — 从量子引力验收标准与候选路线，到弯曲时空 QFT、算子代数、JT 引力时钟与零锥黑洞熵。
- **[弦论、共形场论与扭量几何](string-twistor/README.md)** — 从二维 CFT 与高维超对称出发，并行展开扭量理论（Penrose 变换、Ward/ADHM、扭量弦论、天球全息）与弦-膜理论（玻色弦、超弦、D-膜、M-理论与 AdS/CFT）。

## 计算机

- **[数字电路设计](digital-design/README.md)** — 从逻辑门到一颗五级流水 RISC-V 核，例子用开源工具链真跑。

## 论文阅读

- **[论文阅读](paper-reading/README.md)** — 逐篇拆解前沿论文的论证链：每一步用到什么概念、这个概念在仓库哪本书哪一章有推导、哪些是论文自己的新东西。首篇是 Chandrasekaran《An algebraic quantization of gravity from the null cone》（arXiv:2611.34924）。

十七本书共享同一套笔记模板（一句话总结、编号小节、5 道带折叠答案的自检题）和同一个本地预览服务器；论文阅读专栏沿用同一套模板。

- **全书库进度评估**：见 [数学与物理讲义对照评估（与典型研究生教材的 Diff）](CURRICULUM-DIFF.md)。

## 本地预览

```bash
python3 -m venv .venv
.venv/bin/pip install markdown pymdown-extensions   # 若 pip 报 --user 错误，加 --isolated
.venv/bin/python serve.py                           # 打开 http://localhost:9000
```

首页 `http://localhost:9000` 列全部书，点进每本书的目录页按"阶段/章节"分节列出笔记，LaTeX 公式由 MathJax 渲染。
