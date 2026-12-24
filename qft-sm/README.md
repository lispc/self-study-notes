# 量子场论与标准模型自学路线图

> 面向已有**本科理工科数学物理基础**（微积分、线性代数、常微分/偏微分方程、复变函数、普物）的自学者。
> 目标：达到能真正"理解"量子场论（QFT）与标准模型（SM）的水平——即能独立完成标志性计算、读懂相关论文的物理内容。
>
> **总时间预算**：全职约 1.5–2 年；业余每周 10 小时约 3–4 年。这是正常速度，不必因此沮丧。

---

## 目录

- [第 0 阶段：数学补课（与物理并行）](#第-0-阶段数学补课与物理并行)
- [第 1 阶段：分析力学 + 狭义相对论](#第-1-阶段分析力学--狭义相对论12-个月)
- [第 2 阶段：量子力学（最关键的一关）](#第-2-阶段量子力学36-个月最关键的一关)
- [第 3 阶段：经典场论 + 相对论量子力学（过渡桥梁）](#第-3-阶段经典场论--相对论量子力学12-个月过渡桥梁)
- [第 4 阶段：量子场论核心（主战场）](#第-4-阶段量子场论核心612-个月主战场)
- [第 5 阶段：对称性与群论补课](#第-5-阶段对称性与群论补课与第-4-阶段后期并行)
- [第 6 阶段：标准模型本身](#第-6-阶段标准模型本身36-个月)
- [第 7 阶段：现代振幅方法选学（前沿导览）](#第-7-阶段现代振幅方法选学前沿导览)
- [第 8 阶段：量子引力选学（前沿导览）](#第-8-阶段量子引力选学前沿导览)
- [第 9 阶段：代数量子引力专题（选学）](#第-9-阶段代数量子引力专题选学)
- [实用建议](#实用建议)
- [最小书单](#最小书单)
- [终点自测](#终点自测)

---

## 第 0 阶段：数学补课（与物理并行）

不要单独憋半年学数学，按需补：

- **群论基础**：群的定义、[SO(3)/SU(2) 与角动量的关系](../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)、李群/李代数的概念。初期只需"会用"，严格的表示论后面再补。
- **张量与指标运算**：爱因斯坦求和约定、闵可夫斯基度规 η_μν、逆变/协变指标。这是 QFT 的日常书写语言，一周就能上手。
- **变分原理**：泛函导数、欧拉–拉格朗日方程（在经典力学的拉格朗日形式里自然学到）。

## 第 1 阶段：分析力学 + 狭义相对论（1–2 个月）

内容：

- 拉格朗日/哈密顿形式
- **诺特定理**（对称性 ↔ 守恒律——这是整个标准模型的思想骨架）
- 洛伦兹变换、四维矢量、相对论性运动学

教材：Goldstein《经典力学》前几章，或朗道《力学》、梁昆淼。本阶段两块内容的完整讲义见[理论力学书](../classical-mechanics/README.md)（分析力学）与[电动力学书](../electrodynamics/README.md)（狭义相对论收官部分）。

**自检**：能从作用量推出运动方程；能说清诺特定理在讲什么。

## 第 2 阶段：量子力学（3–6 个月，最关键的一关）

QFT = 量子力学 + 狭义相对论。量子力学不过关，后面全是空中楼阁。**本阶段的笔记已独立成书《量子力学》，见 [quantum-mechanics/README.md](../quantum-mechanics/README.md)**。需要达到：

- 希尔伯特空间、算符、狄拉克记号烂熟
- 角动量理论（SU(2) 的物理化身）（[笔记](../quantum-mechanics/docs/05-angular-momentum.md)；补充材料：[氢原子与电子亚层](../quantum-mechanics/docs/06-hydrogen-and-subshells.md)、[旧量子论](../quantum-mechanics/docs/01-old-quantum-theory.md)、[矩阵力学解氢原子](../quantum-mechanics/docs/06s-hydrogen-matrix-mechanics.md)）
- 微扰论（含时微扰论、费米黄金定则——QFT 里算截面就是它的推广）（[笔记](../quantum-mechanics/docs/07-perturbation-theory.md)）
- 散射理论基本概念（[笔记](../quantum-mechanics/docs/08-scattering-theory.md)）
- 谐振子的产生/湮灭算符解法（**QFT 本质上是无穷多个谐振子**）（[笔记](../quantum-mechanics/docs/04-harmonic-oscillator-ladder.md)）

教材：Griffiths《量子力学概论》入门，之后 Shankar 或 Sakurai《现代量子力学》。

**自检**：会算氢原子；会用产生湮灭算符；会推跃迁概率。

## 第 3 阶段：经典场论 + 相对论量子力学（1–2 个月，过渡桥梁）

- 场的拉格朗日形式：从弦的振动推广到场；诺特流、能动张量（[笔记](docs/stage-03-relativistic-qm/02-lagrangian-field-theory.md)）
- Klein–Gordon 方程、Dirac 方程（作为"相对论量子力学的尝试"引入；理解它们的困难——负能量解、多粒子问题——正是 QFT 存在的理由）（[笔记](docs/stage-03-relativistic-qm/01-klein-gordon-and-dirac.md)；Dirac 方程的氢原子精确解见[量子力学书](../quantum-mechanics/docs/06s2-dirac-hydrogen.md)）
- 电磁学的协变形式（F_μν、规范势）（[笔记](docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)）

这一阶段一般已并入 QFT 教材的前几章（如 Peskin 第 2–3 章），不必单独啃书。

## 第 4 阶段：量子场论核心（6–12 个月，主战场）

主线逻辑：

1. **标量场量子化**：自由场 = 无穷多谐振子，粒子是场的激发（[笔记](docs/stage-04-qft-core/01-scalar-field-quantization.md)）
2. **传播子与因果性**：费曼传播子（[笔记](docs/stage-04-qft-core/02-propagators-and-causality.md)）
3. **相互作用 + 微扰论**：Wick 定理、**费曼图与费曼规则**（从这里开始你会"算"了）（[笔记](docs/stage-04-qft-core/03-interactions-and-feynman-rules.md)）
4. **S 矩阵与截面**：LSZ 约化公式，算出第一个真实物理量——散射截面（[笔记](docs/stage-04-qft-core/04-s-matrix-lsz-cross-sections.md)）
5. **QED**：旋量场 + 光子场 + 规范不变性；算康普顿散射、e⁺e⁻ → μ⁺μ⁻（[笔记](docs/stage-04-qft-core/05-qed.md)）
6. **一圈修正**：发散、正规化、**重整化**（QFT 思想上最深的部分；Wilson 的有效理论视角是现代的正确理解）（[笔记](docs/stage-04-qft-core/06-one-loop-renormalization.md)）
7. **路径积分表述**（可与传统算符形式平行学）（[笔记](docs/stage-04-qft-core/07-path-integral.md)；补充材料：[路径积分解氢原子](../quantum-mechanics/docs/06s3-coulomb-path-integral.md)）
8. **严格性回望（选学）**：哪些四维量子场论真的存在——构造性场论战役、四维 $\phi^4$ 的平凡性、Yang–Mills 千禧年难题的精确卡点（[笔记](docs/stage-04-qft-core/08-constructive-qft-triviality.md)）
9. **格点场论（选学）**：路径积分的另一种算法——与微扰论平行的非微扰路线；Wilson 作用量、强耦合展开与面积律、费米子 doubling、Monte Carlo 与连续极限（[笔记](docs/stage-04-qft-core/09-lattice-field-theory.md)）

补充材料：**[相空间路径积分与算符排序](docs/stage-04-qft-core/07s-phase-space-path-integral-and-ordering.md)**——$\int\mathcal{D}q\,\mathcal{D}p\;e^{i\int(p\dot q-H)}$ 的相空间形式、Weyl 排序与 Moyal 星积、Schwinger–Dyson 方程与接触项。把第 10 节"诚实声明"悬置的排序问题正面讲清，并兑现[路径积分解氢原子](../quantum-mechanics/docs/06s3-coulomb-path-integral.md)里"中点处方"两处承认引用的账；是[第 9 阶段](#第-9-阶段代数量子引力专题选学)的算符语言前置。

教材（按难度排）：

- **入门**：Schwartz《Quantum Field Theory and the Standard Model》——现代、清楚、直奔计算；或 Srednicki（结构干净）
- **标准参考**：Peskin & Schroeder——必读，但别从第一页线性死磕，配合 Schwartz 看
- **补充读物**：Zee《QFT in a Nutshell》——物理直觉极好，适合保持兴趣

**自检里程碑**：能从费曼规则出发，独立算出 e⁺e⁻ → μ⁺μ⁻ 的树图截面并与实验公式对上；能解释一圈发散为什么不可怕、重整化到底"减"掉了什么。到这一步，电子反常磁矩的一圈修正（Schwinger 项 α/2π）你也可以亲手算出来——这是标准的研究生习题。

## 第 5 阶段：对称性与群论补课（与第 4 阶段后期并行）

- [李群/李代数，SU(2)、SU(3) 的表示论](docs/stage-05-symmetry-group-theory/01-lie-groups-su2-su3.md)
- [整体对称 vs 规范对称](docs/stage-05-symmetry-group-theory/02-global-vs-gauge-symmetry.md)
- 自发对称性破缺、Goldstone 定理、Higgs 机制（[笔记](docs/stage-05-symmetry-group-theory/03-ssb-goldstone-higgs.md)）

教材：Georgi《Lie Algebras in Particle Physics》，或 Schwartz/Peskin 相关章节。

## 第 6 阶段：标准模型本身（3–6 个月）

到这里是"组装"阶段，每一块都是前面零件的组合：

1. **非阿贝尔规范理论**（Yang–Mills）：协变导数、场强、渐近自由（QCD 的招牌性质）（[笔记](docs/stage-06-standard-model/01-yang-mills.md)）
2. **电弱统一**：SU(2)×U(1)、希格斯机制、W/Z/光子质量谱、费米子质量来自 Yukawa 耦合（[笔记](docs/stage-06-standard-model/02-electroweak-unification.md)）
3. **QCD**：色 SU(3)、夸克禁闭、部分子模型、跑动耦合（[笔记](docs/stage-06-standard-model/03-qcd.md)）
4. **标准模型拉氏量**：三部分拼起来，逐项读懂那一页著名的公式（[笔记](docs/stage-06-standard-model/04-standard-model-lagrangian.md)）
5. **选学深化**：反常（anomaly）与相消、CKM 矩阵与 CP 破坏、中微子质量、超出标准模型的问题（[笔记](docs/stage-06-standard-model/05-anomalies-ckm-neutrinos-bsm.md)）

教材：Schwartz 后半本；Cheng & Li《Gauge Theory of Elementary Particle Physics》；Griffiths《Introduction to Elementary Particles》（偏现象学，可当先导读物）。

## 第 7 阶段：现代振幅方法选学（前沿导览）

主线到此已经完整。本阶段是**选学支线**：标准模型建成之后，21 世纪的场论学家在忙什么？两篇导览，不需要超对称背景，树级 + 导览级别：

1. **多胶子振幅的隐秘简单性**：为什么纯胶子树图用费曼图算会组合爆炸、用旋量螺旋度（spinor-helicity）却只有一行 Parke–Taylor 公式（[笔记](docs/stage-07-amplitudes/01-spinor-helicity-parke-taylor.md)）
2. **N=4 超对称 Yang–Mills**：为什么这个"不真实"的理论被称为 21 世纪的氢原子——严格共形、可积、正几何与 AdS/CFT 的导览（[笔记](docs/stage-07-amplitudes/02-n4-sym-hydrogen-atom.md)）

选读教材：Elvang & Huang《Scattering Amplitudes in Gauge Theory and Gravity》（第 1–3 章对应第 1 篇，第 4–5 章对应第 2 篇）；计算导向可补 Dixon 的 TASI 讲义（hep-ph/9601359）。

## 第 8 阶段：量子引力选学（前沿导览）

选学支线的继续：SM 笔记点名的三大留白里最深的一个——引力。两篇，导览级别：

1. **为什么引力难量子化**：$G$ 的量纲灾难与微扰不可重整（含一圈"缓刑"与两圈"死刑"）、有效场论视角的平反（牛顿势的量子修正）、背景独立性与时间问题、黑洞熵与信息——最后归结为四条验收标准（[笔记](docs/stage-08-quantum-gravity/01-why-quantum-gravity-is-hard.md)）
2. **候选理论地图**：弦论、圈量子引力、渐近安全、CDT/因果集/扭量——各家回答了验收标准的哪几条、卡在哪、入门钥匙是什么（[笔记](docs/stage-08-quantum-gravity/02-quantum-gravity-candidates.md)）

选读教材：Zwiebach《A First Course in String Theory》前 14 章；概念问题读 Rovelli《Quantum Gravity》；渐近安全读 Reuter & Saueressig。任何一家的系统学习都是以学期计的独立支线，不属于本书主线。

读完导览想继续深入，走[第 9 阶段](#第-9-阶段代数量子引力专题选学)专题；几何与经典前置见[广义相对论书](../general-relativity/README.md)的[第 5s 章一阶引力](../general-relativity/docs/05s-first-order-gravity.md)、[第 7 章因果结构](../general-relativity/docs/07-causal-structure.md)、[第 8 章零超曲面几何](../general-relativity/docs/08-null-hypersurface-geometry.md)、[第 10 章带边界的作用量](../general-relativity/docs/10-boundary-terms-action.md)、[第 11 章 ADM](../general-relativity/docs/11-adm-hamiltonian-constraints.md)、[第 12 章协变相空间](../general-relativity/docs/12-covariant-phase-space.md)（均已写完）。

## 第 9 阶段：代数量子引力专题（选学）

第 8 阶段是"地图"（各家回答了什么、卡在哪），本阶段是"专题"：沿其中最活跃的一条线——因果菱形/零锥上的代数量子引力——把语言补齐。**目标样例**：能读懂 Chandrasekaran《An algebraic quantization of gravity from the null cone》（arXiv:2611.34924）的正文 §1–§6 与附录 A–C 的论证逻辑（附录 D 可只看结论）。论文的读法地图见[论文阅读专栏首篇](../paper-reading/docs/01-null-cone-quantum-gravity.md)。前置：第 4 阶段路径积分及其补充材料、第 5 阶段规范对称性、第 8 阶段两篇、[广义相对论书](../general-relativity/README.md)第 [5s](../general-relativity/docs/05s-first-order-gravity.md)、[7](../general-relativity/docs/07-causal-structure.md)、[8](../general-relativity/docs/08-null-hypersurface-geometry.md)、[10](../general-relativity/docs/10-boundary-terms-action.md)、[12](../general-relativity/docs/12-covariant-phase-space.md) 章、[理论力学书](../classical-mechanics/README.md)约束章、[量子力学书 9s2](../quantum-mechanics/docs/09s2-second-quantization-rigor.md)（C*-代数与 GNS 的指针）。

1. **弯曲时空量子场论与半经典引力**：真空不唯一与 Bogoliubov 变换、Unruh/Hawking 效应、单圈有效作用量、Schwinger–Keldysh（in-in）形式与接触项、KMS 条件与热态、半经典 Einstein 方程（[笔记](docs/stage-09-algebraic-quantum-gravity/01-qft-curved-spacetime-semiclassical.md)）
2. **QFT 中的算子代数**：von Neumann 代数与型分类、GNS 构造在场论中的使用、纯态延拓与型 I 因子——量子引力子区域代数的语言（[笔记](docs/stage-09-algebraic-quantum-gravity/02-operator-algebras-in-qft.md)）
3. **JT 引力与引力时钟**：dilaton、二维因果菱形的完整量子化与粘合——四维纲领的二维热身（[笔记](docs/stage-09-algebraic-quantum-gravity/03-jt-gravity-gravitational-clock.md)）
4. **零锥正则引力与黑洞熵**：特征数据的正则结构、引力时钟与面积算符的离散谱、Bekenstein–Hawking 熵及其对数修正、跃迁振幅在有限 $G_N$ 下的绝对收敛性（[笔记](docs/stage-09-algebraic-quantum-gravity/04-null-canonical-gravity-black-hole-entropy.md)）

**自检里程碑**：能复述"解约束 → 约化相空间 → 辛形式只剩边界项"的链条；能说出目标样例论文四个结论（振幅绝对收敛、因果菱形 Hilbert 空间有限维、BH 熵对数修正、半经典 Einstein 方程）各自用到的每件前置工具来自哪篇笔记。

---

## 实用建议

- **习题必须动手**。QFT 是算出来的，不是看出来的。Schwinger 项、e⁺e⁻ 截面、跑动耦合这些"经典曲目"亲手算一遍，理解会完全不同。
- **不要死磕一本教材**。卡住时换一本看同一章（Peskin 卡住看 Schwartz，再不行看 Zee 的直觉版），三个角度基本能解开。
- **数学别超前囤**。学到哪补哪——学角动量时补 SU(2)，学 Yang–Mills 时补纤维丛的直觉（不必先啃微分几何专著）。
- **学习顺序总览**：

```text
数学按需补课（群论/张量/变分）
        ↓
分析力学 + 狭义相对论
        ↓
量子力学  ←—— 最关键，不过关则后面全是空中楼阁
        ↓
经典场论 + 相对论量子力学（桥梁）
        ↓
QFT 核心（量子化 → 费曼图 → QED → 重整化）
        ↓
群论/对称性补课（并行）
        ↓
标准模型（Yang–Mills → 电弱 → QCD → 组装）
        ↓（选学支线）
现代振幅方法导览（旋量螺旋度与 Parke–Taylor → N=4 SYM）
量子引力导览（为什么引力难量子化 → 候选理论地图）
代数量子引力专题（弯曲时空 QFT → 算子代数 → JT 引力 → 零锥正则引力）
```

## 学习笔记与本地预览

学习笔记在 `docs/` 下，按阶段组织（`docs/stage-XX-主题/NN-文档名.md`，编号按路线图阶段内的学习顺序，留有空位便于插入）。已完成的笔记链接已直接挂在上面的路线图条目上（条目标注"笔记"的即是）。原第 0 阶段的群论笔记与第 2 阶段的全部笔记已独立成[量子力学书](../quantum-mechanics/README.md)，本书不再保留这两个 stage 目录。

笔记含 LaTeX 公式（MathJax 渲染）和可折叠的自检答案，建议用自带的服务器在浏览器中阅读：

```bash
python3 -m venv .venv
.venv/bin/pip install markdown pymdown-extensions
.venv/bin/python serve.py        # 打开 http://localhost:9000
```

## 最小书单

四本就够，其余都是辅助：

| 阶段 | 书 |
|---|---|
| 量子力学 | Griffiths《量子力学概论》 |
| QFT 主线 | Schwartz《Quantum Field Theory and the Standard Model》 |
| QFT 参考 | Peskin & Schroeder《An Introduction to Quantum Field Theory》 |
| 群论 | Georgi《Lie Algebras in Particle Physics》 |

## 终点自测

达到以下三条，就算真正"理解标准模型"了：

1. 能读懂 μ 子 g-2 的强子真空极化为什么难算；
2. 能看懂 LHC 论文里"NNLO 截面"在说什么；
3. 能向人解释希格斯机制不是"给粒子质量的糖浆"。
