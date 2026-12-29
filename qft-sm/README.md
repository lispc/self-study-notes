# 量子场论与标准模型

> 面向已学过[理论力学](../classical-mechanics/README.md)、[电动力学](../electrodynamics/README.md)与[量子力学](../quantum-mechanics/README.md)（或具备等效本科数学物理基础）的自学者。主线观点：**量子场论是量子力学与狭义相对论的唯一自洽框架，标准模型则是由对称性与规范原理组装出的粒子物理总蓝图**——从经典场论与相对论量子力学出发，经标量场量子化、费曼图、QED 与重整化，补齐非阿贝尔规范理论与对称性破缺后组装出标准模型拉氏量，并延伸出三条现代前沿选学支线：现代振幅方法、量子引力导览、代数量子引力专题。
>
> 参考主线教材：Schwartz《Quantum Field Theory and the Standard Model》（入门与计算主线）；Peskin & Schroeder《An Introduction to Quantum Field Theory》（标准参考）；Georgi《Lie Algebras in Particle Physics》（群论与对称性）；Zee《Quantum Field Theory in a Nutshell》（物理直觉补充）；前沿支线教材见各阶段注记。

---

## 目录

编号按阶段留有空位，便于日后插入。

**约定**：自然单位 $\hbar = c = 1$；度规号差 $\eta = \mathrm{diag}(+1,-1,-1,-1)$（与[广义相对论书](../general-relativity/README.md)的 $(-,+,+,+)$ 相反，跨书引用时注意符号对照）。

### 第〇部分：前置基础（原第 0–2 阶段，已独立成上游书）

本书早期第 0 阶段的群论笔记与第 2 阶段的全部笔记已迁出，不再保留 `stage-00` 与 `stage-02` 目录：

- **分析力学与变分原理**：见[理论力学书](../classical-mechanics/README.md)（拉格朗日/哈密顿形式、Noether 定理、约束系统与 Dirac 理论）。
- **狭义相对论与经典电动力学**：见[电动力学书](../electrodynamics/README.md)（Lorentz 变换、四维矢量与协变表述）。
- **量子力学与群论入口**：见[量子力学书](../quantum-mechanics/README.md)——重点为 [02 SO(3)/SU(2) 与角动量的数学](../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)、[04 谐振子的升降算符解法](../quantum-mechanics/docs/04-harmonic-oscillator-ladder.md)、[05 角动量理论](../quantum-mechanics/docs/05-angular-momentum.md)、[07 微扰论](../quantum-mechanics/docs/07-perturbation-theory.md)、[08 散射理论](../quantum-mechanics/docs/08-scattering-theory.md)。

### 第 3 阶段：经典场论与相对论量子力学

1. [Klein–Gordon 与 Dirac 方程](docs/stage-03-relativistic-qm/01-klein-gordon-and-dirac.md)：从"相对论量子力学的尝试"引入，理解负能量解与多粒子困难为何迫使我们走向 QFT（Dirac 方程的氢原子精确解见[量子力学书 06s2](../quantum-mechanics/docs/06s2-dirac-hydrogen.md)）
2. [场的拉格朗日形式](docs/stage-03-relativistic-qm/02-lagrangian-field-theory.md)：从弦振动推广到场、Euler–Lagrange 方程、Noether 流与能动张量
3. [电磁学的协变形式](docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)：四维势 $A_\mu$、场强张量 $F_{\mu\nu}$、规范不变性与 Maxwell 方程的协变写法

### 第 4 阶段：量子场论核心

1. [标量场量子化](docs/stage-04-qft-core/01-scalar-field-quantization.md)：自由场 = 无穷多个谐振子、产生湮灭算符、粒子作为场的激发
2. [传播子与因果性](docs/stage-04-qft-core/02-propagators-and-causality.md)：类空对易、费曼传播子及其在微扰论中的角色
3. [相互作用与费曼规则](docs/stage-04-qft-core/03-interactions-and-feynman-rules.md)：相互作用表象、Wick 定理、费曼图与费曼规则
4. [S 矩阵、LSZ 约化与截面](docs/stage-04-qft-core/04-s-matrix-lsz-cross-sections.md)：从关联函数到渐近态散射振幅，算出第一个可观测物理量——散射截面
5. [量子电动力学（QED）](docs/stage-04-qft-core/05-qed.md)：旋量场、光子场与规范不变性，计算康普顿散射与 $e^+e^- \to \mu^+\mu^-$
6. [一圈修正与重整化](docs/stage-04-qft-core/06-one-loop-renormalization.md)：发散、正规化、重整化与 Wilson 有效场论视角（含电子反常磁矩 $\alpha/2\pi$）
7. [路径积分表述](docs/stage-04-qft-core/07-path-integral.md)：从量子力学路径积分到场的路径积分（源头算例见[量子力学书 06s3 路径积分解氢原子](../quantum-mechanics/docs/06s3-coulomb-path-integral.md)）
   - 7s. [相空间路径积分与算符排序](docs/stage-04-qft-core/07s-phase-space-path-integral-and-ordering.md)：$\int\mathcal{D}q\,\mathcal{D}p\;e^{i\int(p\dot q - H)}$、Weyl 排序与 Moyal 星积、Schwinger–Dyson 方程与接触项——第 9 阶段的算符语言前置
8. [（选学）构造性场论与平凡性](docs/stage-04-qft-core/08-constructive-qft-triviality.md)：哪些四维量子场论严格存在、四维 $\phi^4$ 平凡性与 Yang–Mills 存在性及质量间隙难题的精确卡点
   - 8s. [严格构造性重整化群与 Balaban 纲领](docs/stage-04-qft-core/08s-constructive-rg-balaban-program.md)：Bochner–Minlos 高斯自由场测度与分布支撑、OS 反射正性与传递矩阵/质量间隙谱等价、多尺度协方差分解与聚合物簇展开、Balaban 小场/大场拆分与紫外稳定性、以及存在性/唯一性/质量间隙三道关卡（对接 *Post-Millennium Problem 4*）
9. [（选学）格点场论](docs/stage-04-qft-core/09-lattice-field-theory.md)：与微扰论平行的非微扰路线——Wilson 作用量、强耦合展开与面积律、费米子 doubling、Monte Carlo 与连续极限

### 第 5 阶段：对称性与群论

1. [李群、李代数与 SU(2)/SU(3) 表示论](docs/stage-05-symmetry-group-theory/01-lie-groups-su2-su3.md)：紧李群、生成元、权与表示分解
2. [整体对称与规范对称](docs/stage-05-symmetry-group-theory/02-global-vs-gauge-symmetry.md)：整体对称给守恒荷，规范对称是描述冗余并引出相互作用
3. [自发对称性破缺、Goldstone 定理与 Higgs 机制](docs/stage-05-symmetry-group-theory/03-ssb-goldstone-higgs.md)：无质量 Goldstone 模如何被规范场"吃掉"变成纵极化质量

### 第 6 阶段：标准模型

1. [非阿贝尔规范理论（Yang–Mills）](docs/stage-06-standard-model/01-yang-mills.md)：协变导数、场强张量、自相互作用与 QCD 渐近自由
2. [电弱统一](docs/stage-06-standard-model/02-electroweak-unification.md)：$\mathrm{SU}(2)_L \times \mathrm{U}(1)_Y$、Higgs 机制、$W/Z$/光子质量谱与 Yukawa 耦合
3. [量子色动力学（QCD）](docs/stage-06-standard-model/03-qcd.md)：色 $\mathrm{SU}(3)$、夸克禁闭、部分子模型与跑动耦合常数
   - 3s. [QCD 手征对称性破缺、动态夸克禁闭与低能强子谱](docs/stage-06-standard-model/03s-chiral-symmetry-breaking-confinement-hadrons.md)：两味无质量 QCD 对称群与 $\mathrm{U}(1)_A$ 反常、Banks–Casher 关系、Vafa–Witten 定理与 't Hooft 反常匹配、动态夸克弦断裂与 *Post-Millennium Problem 4* 的粒子谱陈述、手征微扰论（$\chi$PT）与 GOR 关系
4. [标准模型拉氏量](docs/stage-06-standard-model/04-standard-model-lagrangian.md)：规范、物质、Higgs 与 Yukawa 四块拼装，逐项读懂完整拉氏量
5. [（选学）反常、CKM、中微子与 BSM](docs/stage-06-standard-model/05-anomalies-ckm-neutrinos-bsm.md)：规范反常相消、CKM 矩阵与 CP 破坏、中微子质量与超出标准模型的开放问题

### 第 7 阶段：现代振幅方法（选学）

选读参考：Elvang & Huang《Scattering Amplitudes in Gauge Theory and Gravity》（第 1–5 章）；计算导向可补 Dixon 的 TASI 讲义（hep-ph/9601359）。

1. [旋量螺旋度与 Parke–Taylor 公式](docs/stage-07-amplitudes/01-spinor-helicity-parke-taylor.md)：多胶子树图的组合爆炸为何被旋量螺旋度压缩成一行公式
2. [$\mathcal{N}=4$ 超对称 Yang–Mills](docs/stage-07-amplitudes/02-n4-sym-hydrogen-atom.md)："21 世纪的氢原子"——共形性、可积性、正几何与 AdS/CFT 导览

### 第 8 阶段：量子引力导览（选学）

选读参考：Zwiebach《A First Course in String Theory》前 14 章；Rovelli《Quantum Gravity》；Reuter & Saueressig（渐近安全）。经典与几何前置见[广义相对论书](../general-relativity/README.md)。

1. [为什么引力难量子化](docs/stage-08-quantum-gravity/01-why-quantum-gravity-is-hard.md)：$G_N$ 量纲灾难与微扰不可重整、有效场论视角的量子修正、背景独立性与时间问题、黑洞熵与信息——归结为四条验收标准
2. [量子引力候选理论地图](docs/stage-08-quantum-gravity/02-quantum-gravity-candidates.md)：弦论、圈量子引力、渐近安全、CDT/因果集/扭量各回答了哪些标准、卡在哪里

### 第 9 阶段：代数量子引力专题（选学）

沿因果菱形/零锥上的代数量子引力路线补齐语言。目标样例：Chandrasekaran《An algebraic quantization of gravity from the null cone》（arXiv:2611.34924）的正文 §1–§6 与附录 A–C（读法地图见[论文阅读专栏首篇](../paper-reading/docs/01-null-cone-quantum-gravity.md)）。前置：第 4 阶段路径积分及其补充材料 07s、第 5 阶段规范对称性、第 8 阶段两篇、[广义相对论书](../general-relativity/README.md)第 [5s](../general-relativity/docs/05s-first-order-gravity.md)/[7](../general-relativity/docs/07-causal-structure.md)/[8](../general-relativity/docs/08-null-hypersurface-geometry.md)/[10](../general-relativity/docs/10-boundary-terms-action.md)/[12](../general-relativity/docs/12-covariant-phase-space.md) 章、[理论力学书第 12 章](../classical-mechanics/docs/12-constraints-dirac-theory.md)、[量子力学书 9s2](../quantum-mechanics/docs/09s2-second-quantization-rigor.md)（C*-代数与 GNS 入口）。

1. [弯曲时空量子场论与半经典引力](docs/stage-09-algebraic-quantum-gravity/01-qft-curved-spacetime-semiclassical.md)：真空不唯一与 Bogoliubov 变换、Unruh/Hawking 效应、单圈有效作用量、Schwinger–Keldysh（in-in）形式、KMS 条件与半经典 Einstein 方程
2. [QFT 中的算子代数](docs/stage-09-algebraic-quantum-gravity/02-operator-algebras-in-qft.md)：von Neumann 代数与型分类、GNS 构造、纯态延拓与型 I 因子——子区域代数的语言
3. [JT 引力与引力时钟](docs/stage-09-algebraic-quantum-gravity/03-jt-gravity-gravitational-clock.md)：dilaton、二维因果菱形的完整量子化与粘合——四维纲领的二维热身
4. [零锥正则引力与黑洞熵](docs/stage-09-algebraic-quantum-gravity/04-null-canonical-gravity-black-hole-entropy.md)：特征数据的正则结构、引力时钟与离散面积谱、Bekenstein–Hawking 熵及对数修正、有限 $G_N$ 下跃迁振幅的绝对收敛性

## 与其他书的接口

- 上游是[理论力学书](../classical-mechanics/README.md)（Noether 定理、辛结构与约束理论）、[电动力学书](../electrodynamics/README.md)（狭义相对论与经典电磁场）与[量子力学书](../quantum-mechanics/README.md)（本书原第 0、2 阶段的全部内容）。
- 上游几何底座是[广义相对论书](../general-relativity/README.md)：第 8 阶段导览只需知道 $S_{\mathrm{EH}}$ 的形式，第 9 阶段直接依赖其第 5s、7、8、10、11、12 章。
- 与[热统书](../thermal-physics/README.md)：配分函数 $Z$ 与虚时路径积分（Wick 转动）是同一对象，有效作用量 $\Gamma[\phi]$ 是 Legendre–Fenchel 变换的场论翻版。
- 与[凝聚态书](../condensed-matter/README.md)：声子与标量场量子化、准粒子与重整化、超导与 Higgs 机制、临界现象与 Wilson 重整化群、Goldstone 图与费曼图一一对应。
- 下游前沿书：[弦论、共形场论与扭量几何](../string-twistor/README.md)——本书第 4–6 阶段以及第 7 阶段（旋量螺旋度与 $\mathcal{N}=4$ SYM）和第 8 阶段（量子引力导览）是该书的直接物理上游。
- 与[论文阅读专栏](../paper-reading/README.md)：首篇（arXiv:2611.34924）以本书第 4 阶段 07s 与第 9 阶段四篇为直接伴读。
- 与数学线及 *Post-Millennium Problem 4*：第 4 阶段 08s（严格构造性 RG 与 Balaban 纲领）衔接[分析与偏微分方程](../analysis-pde/README.md)第 1–2 章（测度与 Hilbert 空间谱理论），并与第 6 阶段 03s（QCD 手征破缺、动态夸克禁闭与 $\chi$PT）共同构成理解 *Post-Millennium Problem 4*（禁闭与手征对称性破缺）的完整伴读。
