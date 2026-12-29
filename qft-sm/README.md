# 量子场论与标准模型

> 面向已学过[理论力学](../classical-mechanics/README.md)、[电动力学](../electrodynamics/README.md)与[量子力学](../quantum-mechanics/README.md)（或具备等效本科数学物理基础）的自学者。全书共 **25 篇**，分五部分展开。主线观点：**量子场论是量子力学与狭义相对论的唯一自洽框架，标准模型则是由对称性与规范原理组装出的粒子物理总蓝图**——从经典场论与相对论量子力学出发，经标量场量子化、费曼图、QED 与重整化，补齐非阿贝尔规范理论与对称性破缺后组装出标准模型拉氏量，并延伸出构造性场论（*Post-Millennium Problem 4*）与现代散射振幅两条选学支线。
>
> 参考主线教材：Schwartz《Quantum Field Theory and the Standard Model》（入门与计算主线）；Peskin & Schroeder《An Introduction to Quantum Field Theory》（标准参考）；Georgi《Lie Algebras in Particle Physics》（群论与对称性）；Zee《Quantum Field Theory in a Nutshell》（物理直觉补充）；构造性场论与振幅参考见各部分注记。
>
> 约定：自然单位 $\hbar = c = 1$；度规号差 $\eta = \mathrm{diag}(+1,-1,-1,-1)$（与[广义相对论书](../general-relativity/README.md)的 $(-,+,+,+)$ 相反，跨书引用时注意符号对照）。为保持全库跨书链接稳定，`docs/` 下保留历史目录名，本目录统一按第一至第五部分编排。

---

## 按目标选读路线

| 学习目标 | 推荐阅读路径 |
| --- | --- |
| **标准模型最小主线（18 篇）** | 第一部分 `1–3` → 第二部分 `1–7` → 第三部分 `1–3` → 第四部分 `1–5` |
| **构造性场论、格点与 *Post-Millennium Problem 4*** | 第二部分 `6–9`（含 `8s`）→ 第三部分 `3` → 第四部分 `1, 3, 3s, 5` |
| **通向弦论与扭量振幅** | 第二部分 `5–7` → 第四部分 `1` → 第五部分 `1–2` → [弦论书](../string-twistor/README.md) |
| **通向代数量子引力** | 第二部分 `1–2, 7, 7s` → [量子引力书](../quantum-gravity/README.md) |

---

## 目录

### 第一部分：经典场论与相对论量子力学

1. [Klein–Gordon 与 Dirac 方程](docs/stage-03-relativistic-qm/01-klein-gordon-and-dirac.md)：从"相对论量子力学的尝试"引入，理解负能量解与多粒子困难为何迫使我们走向 QFT（Dirac 方程的氢原子精确解见[量子力学书 06s2](../quantum-mechanics/docs/06s2-dirac-hydrogen.md)）
2. [场的拉格朗日形式](docs/stage-03-relativistic-qm/02-lagrangian-field-theory.md)：从弦振动推广到场、Euler–Lagrange 方程、Noether 流与能动张量
3. [电磁学的协变形式](docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)：四维势 $A_\mu$、场强张量 $F_{\mu\nu}$、规范不变性与 Maxwell 方程的协变写法

### 第二部分：量子场论核心

1. [标量场量子化](docs/stage-04-qft-core/01-scalar-field-quantization.md)：自由场 = 无穷多个谐振子、产生湮灭算符、粒子作为场的激发
2. [传播子与因果性](docs/stage-04-qft-core/02-propagators-and-causality.md)：类空对易、费曼传播子及其在微扰论中的角色
3. [相互作用与费曼规则](docs/stage-04-qft-core/03-interactions-and-feynman-rules.md)：相互作用表象、Wick 定理、费曼图与费曼规则
4. [S 矩阵、LSZ 约化与截面](docs/stage-04-qft-core/04-s-matrix-lsz-cross-sections.md)：从关联函数到渐近态散射振幅，算出第一个可观测物理量——散射截面
5. [量子电动力学（QED）](docs/stage-04-qft-core/05-qed.md)：旋量场、光子场与规范不变性，计算康普顿散射与 $e^+e^- \to \mu^+\mu^-$
6. [一圈修正与重整化](docs/stage-04-qft-core/06-one-loop-renormalization.md)：发散、正规化、重整化与 Wilson 有效场论视角（含电子反常磁矩 $\alpha/2\pi$）
7. [路径积分表述](docs/stage-04-qft-core/07-path-integral.md)：从量子力学路径积分到场的路径积分（源头算例见[量子力学书 06s3 路径积分解氢原子](../quantum-mechanics/docs/06s3-coulomb-path-integral.md)）
   - 7s. [相空间路径积分与算符排序](docs/stage-04-qft-core/07s-phase-space-path-integral-and-ordering.md)：$\int\mathcal{D}q\,\mathcal{D}p\;e^{i\int(p\dot q - H)}$、Weyl 排序与 Moyal 星积、Schwinger–Dyson 方程与接触项——[量子引力书](../quantum-gravity/README.md)的算符语言前置
8. [（选学）构造性场论与平凡性](docs/stage-04-qft-core/08-constructive-qft-triviality.md)：哪些四维量子场论严格存在、四维 $\phi^4$ 平凡性与 Yang–Mills 存在性及质量间隙难题的精确卡点
   - 8s. [严格构造性重整化群与 Balaban 纲领](docs/stage-04-qft-core/08s-constructive-rg-balaban-program.md)：Bochner–Minlos 高斯自由场测度与分布支撑、OS 反射正性与传递矩阵/质量间隙谱等价、多尺度协方差分解与聚合物簇展开、Balaban 小场/大场拆分与紫外稳定性、以及存在性/唯一性/质量间隙三道关卡（对接 *Post-Millennium Problem 4*）
9. [（选学）格点场论](docs/stage-04-qft-core/09-lattice-field-theory.md)：与微扰论平行的非微扰路线——Wilson 作用量、强耦合展开与面积律、费米子 doubling、Monte Carlo 与连续极限

### 第三部分：对称性与群论

1. [李群、李代数与 SU(2)/SU(3) 表示论](docs/stage-05-symmetry-group-theory/01-lie-groups-su2-su3.md)：紧李群、生成元、权与表示分解
2. [整体对称与规范对称](docs/stage-05-symmetry-group-theory/02-global-vs-gauge-symmetry.md)：整体对称给守恒荷，规范对称是描述冗余并引出相互作用
3. [自发对称性破缺、Goldstone 定理与 Higgs 机制](docs/stage-05-symmetry-group-theory/03-ssb-goldstone-higgs.md)：无质量 Goldstone 模如何被规范场"吃掉"变成纵极化质量

### 第四部分：标准模型

1. [非阿贝尔规范理论（Yang–Mills）](docs/stage-06-standard-model/01-yang-mills.md)：协变导数、场强张量、自相互作用与 QCD 渐近自由
2. [电弱统一](docs/stage-06-standard-model/02-electroweak-unification.md)：$\mathrm{SU}(2)_L \times \mathrm{U}(1)_Y$、Higgs 机制、$W/Z$/光子质量谱与 Yukawa 耦合
3. [量子色动力学（QCD）](docs/stage-06-standard-model/03-qcd.md)：色 $\mathrm{SU}(3)$、夸克禁闭、部分子模型与跑动耦合常数
   - 3s. [QCD 手征对称性破缺、动态夸克禁闭与低能强子谱](docs/stage-06-standard-model/03s-chiral-symmetry-breaking-confinement-hadrons.md)：两味无质量 QCD 对称群与 $\mathrm{U}(1)_A$ 反常、Banks–Casher 关系、Vafa–Witten 定理与 't Hooft 反常匹配、动态夸克弦断裂与 *Post-Millennium Problem 4* 的粒子谱陈述、手征微扰论（$\chi$PT）与 GOR 关系
4. [标准模型拉氏量](docs/stage-06-standard-model/04-standard-model-lagrangian.md)：规范、物质、Higgs 与 Yukawa 四块拼装，逐项读懂完整拉氏量
5. [（选学）反常、CKM、中微子与 BSM](docs/stage-06-standard-model/05-anomalies-ckm-neutrinos-bsm.md)：规范反常相消、CKM 矩阵与 CP 破坏、中微子质量与超出标准模型的开放问题

### 第五部分：现代振幅方法（选学）

选读参考：Elvang & Huang《Scattering Amplitudes in Gauge Theory and Gravity》（第 1–5 章）；计算导向可补 Dixon 的 TASI 讲义（hep-ph/9601359）。

1. [旋量螺旋度与 Parke–Taylor 公式](docs/stage-07-amplitudes/01-spinor-helicity-parke-taylor.md)：多胶子树图的组合爆炸为何被旋量螺旋度压缩成一行公式
2. [$\mathcal{N}=4$ 超对称 Yang–Mills](docs/stage-07-amplitudes/02-n4-sym-hydrogen-atom.md)："21 世纪的氢原子"——共形性、可积性、正几何与 AdS/CFT 导览

---

## 与其他书的接口

- **前置上游**：[理论力学书](../classical-mechanics/README.md)（拉格朗日/哈密顿形式、Noether 定理、辛结构与 Dirac 约束）、[电动力学书](../electrodynamics/README.md)（Lorentz 变换、四维矢量与协变表述）与[量子力学书](../quantum-mechanics/README.md)（重点为 [02 SO(3)/SU(2)](../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)、[04 谐振子](../quantum-mechanics/docs/04-harmonic-oscillator-ladder.md)、[05 角动量](../quantum-mechanics/docs/05-angular-momentum.md)、[07 微扰论](../quantum-mechanics/docs/07-perturbation-theory.md)、[08 散射理论](../quantum-mechanics/docs/08-scattering-theory.md)）。
- **下游量子引力分支**：[量子引力与代数量子引力](../quantum-gravity/README.md)以本书第二部分路径积分与 [7s 相空间路径积分](docs/stage-04-qft-core/07s-phase-space-path-integral-and-ordering.md)为直接场论上游，配合[广义相对论书](../general-relativity/README.md)支撑[论文阅读专栏首篇](../paper-reading/docs/01-null-cone-quantum-gravity.md)。
- **下游弦论与扭量**：[弦论、共形场论与扭量几何](../string-twistor/README.md)以本书第二至第四部分以及第五部分（旋量螺旋度与 $\mathcal{N}=4$ SYM）为直接物理上游。
- **与热统、凝聚态与计算多体**：与[热统书](../thermal-physics/README.md)在配分函数/虚时路径积分与有效作用量/Legendre 变换上同构；与[凝聚态书](../condensed-matter/README.md)及[计算多体书](../computational-many-body/README.md)在声子/标量场量子化、准粒子/重整化、超导/Higgs 机制、Wilson 重整化群与 Goldstone/费曼图上一一对应。
- **与数学线及 *Post-Millennium Problem 4***：第二部分 [8s 严格构造性 RG 与 Balaban 纲领](docs/stage-04-qft-core/08s-constructive-rg-balaban-program.md)衔接[分析与偏微分方程](../analysis-pde/README.md)第 1–2 章，并与第四部分 [3s QCD 手征破缺与动态夸克禁闭](docs/stage-06-standard-model/03s-chiral-symmetry-breaking-confinement-hadrons.md)共同构成 *Post-Millennium Problem 4* 的完整伴读。
