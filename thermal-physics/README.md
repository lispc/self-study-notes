# 热力学与统计力学

> 面向有本科量子力学基础的自学者（量子力学见[量子力学书](../quantum-mechanics/README.md)）。主线观点：**热力学与统计力学是同一理论的两种读法**——宏观唯象给出定律，微观统计给出定律的理由，公理化给出定律的最终形态。结构据此安排：现象热力学压成薄层开路（只讲宏观可测量的东西，并留下宏观理论答不了的问题）→ 微观统计为主体（量子为本、经典统计作为高温低密度极限，直接复用量子力学书的密度矩阵语言）→ 公理化与基础问题封顶（熵公设、各态历经、时间之箭）。本书是[凝聚态物理导论](../condensed-matter/README.md)与[QFT 书](../qft-sm/README.md)中全部统计工具的源头。
>
> 参考主线教材：Schroeder《An Introduction to Thermal Physics》打底 + Pathria & Beale《Statistical Mechanics》查细节；公理化部分参考 Callen《Thermodynamics and an Introduction to Thermostatistics》；基础问题部分参考 Jaynes 文集与 Lebowitz 综述（Rev. Mod. Phys. 71, S346 (1999)）。

---

## 目录

编号留有空位，便于日后插入。

### 第一部分：现象热力学（宏观唯象，薄层开路）

1. [热平衡与温度](docs/01-thermal-equilibrium-temperature.md)：第零定律、状态量与过程、理想气体与 van der Waals 状态方程
2. [第一定律](docs/02-first-law.md)：功、热与内能——Joule 实验、热容、绝热过程
3. [第二定律](docs/03-second-law-entropy.md)：热机与 Carnot 循环、Clausius 不等式、熵作为态函数
4. [热力学势与 Maxwell 关系](docs/04-thermodynamic-potentials-maxwell.md)：自由能、焓、化学势、响应函数——宏观层面能说的说完，盘点它答不了的三个问题

### 第二部分：统计力学基础（微观主体）

6. [概率与计数](docs/06-probability-and-counting.md)：大数定律、二项分布与 Stirling 公式、相空间与态密度
7. [微正则系综](docs/07-microcanonical-ensemble.md)：Boltzmann 熵 $S = k_B \ln \Gamma$、温度的微观定义、热接触与熵增原理
8. [正则系综](docs/08-canonical-ensemble.md)：Boltzmann 因子、配分函数、能量涨落与系综等价
9. [经典理想气体](docs/09-classical-ideal-gas.md)：Maxwell 速度分布、能量均分及其失败、Gibbs 佯谬
10. [巨正则系综与化学势](docs/10-grand-canonical-ensemble.md)：开放系统、巨势、粒子数涨落
11. [量子系综](docs/11-quantum-ensembles-density-matrix.md)：密度矩阵与正则密度算符（语言准备见[量子力学书第 10 篇](../quantum-mechanics/docs/10-linear-response-kubo.md)）
12. [量子统计](docs/12-quantum-statistics.md)：Fermi–Dirac 与 Bose–Einstein 分布的正面推导与初步应用（逻辑地基见[量子力学书 9s](../quantum-mechanics/docs/09s-fermi-dirac-derivation.md)）
13. [光子气体与黑体辐射](docs/13-photon-gas-blackbody.md)：Planck 定律、Stefan–Boltzmann 定律、宇宙微波背景
14. [Bose–Einstein 凝聚](docs/14-bose-einstein-condensation.md)：凝聚温度、宏观占据、序参量图像

### 第三部分：公理化与基础问题（封顶）

16. [热力学的公理化重构](docs/16-axiomatic-thermodynamics.md)：Callen 熵公设、凸性、勒让德变换与稳定性——第一部分的严格重读（附 Lieb–Yngvason 现代公理化简介）
17. [涨落理论](docs/17-fluctuation-theory.md)：Einstein 涨落公式、高斯涨落、涨落与响应函数的对照
18. [平衡从何而来](docs/18-origin-of-equilibrium-eth.md)：各态历经问题、混合、典型性、本征态热化假说（ETH）
19. [不可逆性与时间之箭](docs/19-irreversibility-arrow-of-time.md)：Loschmidt 可逆性佯谬、Zermelo 回归佯谬、Boltzmann 的概率解答与低熵过去假设
20. [信息热力学](docs/20-information-thermodynamics.md)：Maxwell 妖、Szilard 引擎、Landauer 原理、Jarzynski 等式与涨落定理

### 第四部分：相互作用与相变入门

22. [相互作用经典气体](docs/22-interacting-classical-gas.md)：van der Waals 方程的微观推导、virial 展开
23. [Ising 模型与平均场](docs/23-ising-model-mean-field.md)：一维传递矩阵精确解、平均场近似、关联与涨落（二维 Onsager 解见[凝聚态书 9s](../condensed-matter/docs/09s-2d-ising-model.md)）
24. [临界现象与普适性](docs/24-critical-phenomena-universality.md)：序参量、临界指数、标度假说（重整化群见[凝聚态书第 9 章](../condensed-matter/docs/09-phase-transitions-criticality.md)）

### 第五部分：非平衡浅尝

26. [Boltzmann 输运方程](docs/26-boltzmann-transport-equation.md)：碰撞项与分子混沌假设、H 定理、弛豫时间近似（在金属中的应用见[凝聚态书第 3 章](../condensed-matter/docs/03-free-electron-gas.md)）
27. [线性响应与涨落–耗散](docs/27-linear-response-fluctuation-dissipation.md)：Onsager 倒易关系、Brown 运动与 Einstein 关系（严格量子形式见[量子力学书第 10 篇](../quantum-mechanics/docs/10-linear-response-kubo.md)，量子输运见[凝聚态书第 10 章](../condensed-matter/docs/10-quantum-transport.md)）

### 第六部分：精确可解模型与量子可积系统

28. [量子可积系统入门：Bethe Ansatz、Yang–Baxter 方程与 Baxter $T$–$Q$ 方程](docs/28-quantum-integrability-bethe-ansatz-yang-baxter.md)：一维 XXZ 自旋链的坐标 Bethe Ansatz 与快度参数化、六顶点模型 $R$-矩阵与 Yang–Baxter 方程、单值矩阵与对易传递矩阵族（无穷守恒荷）、代数 Bethe Ansatz 与开链 Sklyanin 双行传递矩阵、Baxter $T$–$Q$ 方程与融合 Plücker 恒等式
29. [弦假设、热力学 Bethe Ansatz（TBA）、Yang–Yang 变分原理与量子传递矩阵](docs/29-string-hypothesis-tba-yang-yang-qtm.md)：磁振子束缚态与 Takahashi–Suzuki 连分数弦分类、Vladimirov/EKS 单解反例、Bethe–Takahashi 计数方程与 Yang–Yang 熵变分推出 TBA 及 $Y$-系统（含 $\beta=0$ 精确解 $\eta_n = n(n+2)$）、不依赖弦假设的量子传递矩阵（QTM / 列传递矩阵），以及 Li–Batchelor（2026）对典型本征态弦假设的严格证明路线

## 与其他书的接口

- 上游是[量子力学书](../quantum-mechanics/README.md)：第 11 章复用其密度矩阵语言；第 12 章的费米/玻色分布与 [9s](../quantum-mechanics/docs/09s-fermi-dirac-derivation.md) 互补——那里问"凭什么"，这里算"怎么用"。
- 下游是[凝聚态书](../condensed-matter/README.md)：Fermi–Dirac 分布在[第 3 章](../condensed-matter/docs/03-free-electron-gas.md)投入使用；声子热容（Einstein/Debye）留在凝聚态书[第 2 章](../condensed-matter/docs/02-lattice-vibrations-phonons.md)，本书不重复；相变写到临界指数为止，重整化群在[第 9 章](../condensed-matter/docs/09-phase-transitions-criticality.md)；Boltzmann 方程的金属应用与量子输运分别在[第 3 章](../condensed-matter/docs/03-free-electron-gas.md)与[第 10 章](../condensed-matter/docs/10-quantum-transport.md)。
- 与[QFT 书](../qft-sm/README.md)的接口：配分函数 $Z$ 与路径积分的虚时形式是同一对象（Wick 转动后温度对应虚时周期），见[路径积分笔记](../qft-sm/docs/stage-04-qft-core/07-path-integral.md)——QFT 与临界现象共享同一套数学。
- 第 20 章的 Landauer 原理与[数字电路书](../digital-design/README.md)联动：计算能耗的物理下限。
- 第 28–29 章（量子可积系统、Bethe Ansatz、TBA 与 QTM）横向衔接[凝聚态书 13s（Luttinger 液体与一维 XXZ）](../condensed-matter/docs/13s-luttinger-liquid.md)、[QFT 书 $\mathcal{N}=4$ SYM 可积性](../qft-sm/docs/stage-07-amplitudes/02-n4-sym-hydrogen-atom.md)，并依赖[分析与 PDE 第 8 章（对数位势与复零点分布）](../analysis-pde/docs/08-logarithmic-potential-equilibrium-measure-complex-zeros.md)。
