# 量子系综：密度矩阵、von Neumann 熵与正则密度算符

> 路线图位置：第 2 部分（统计力学基础）· 第 11 章
> 前置知识：[第 7 章](07-microcanonical-ensemble.md)（微正则系综与 Boltzmann 熵）、[第 8 章](08-canonical-ensemble.md)（正则系综与配分函数）、[第 9 章](09-classical-ideal-gas.md)（经典理想气体与热 de Broglie 波长 $\lambda_T$）、[第 10 章](10-grand-canonical-ensemble.md)（巨正则系综与化学势）；量子力学书 [第 03 篇](../../quantum-mechanics/docs/03-formalism-hilbert-dirac.md)（希尔伯特空间与狄拉克记号）、[第 10 篇](../../quantum-mechanics/docs/10-linear-response-kubo.md)（密度矩阵与线性响应）、[第 14 篇](../../quantum-mechanics/docs/14-measurement-epr-bell.md)（纠缠与退相干）与 [第 03s2 篇](../../quantum-mechanics/docs/03s2-phase-space-quantum-mechanics.md)（Wigner 函数与相空间量子力学）。
> 学习目标：阐明量子叠加（纯态相干）与经典统计混合（混合态）的本质区别以及混合态的两种物理来源；掌握密度算符 $\hat\rho$ 的三条基本公理、期望值公式与纯度判据；利用 von Neumann 熵与 Jaynes 最大熵原理（辅以 Klein 不等式）统一推导出微正则、正则与巨正则密度算符；掌握 von Neumann 方程及其与 Heisenberg 方程的符号差异和量子 Liouville 定理含义；通过自由粒子坐标表象热密度矩阵与 Wigner 变换打通量子统计到经典相空间分布的桥梁。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**处于热平衡的量子系统不能用单个态矢 $|\psi\rangle$ 描述，而必须用同时编码“量子力学概率幅”与“经典统计无知（或环境纠缠）”的密度算符 $\hat\rho$ 描述；在给定宏观平均约束下极大化 von Neumann 熵 $S = -k_B\mathrm{Tr}(\hat\rho\ln\hat\rho)$，便以完全表象无关的方式一键长出微正则、正则 $\hat\rho = e^{-\beta\hat H}/Z$ 与巨正则 $\hat\rho = e^{-\beta(\hat H-\mu\hat N)}/\mathcal{Z}$ 全部三大平衡系综，而在坐标表象与 Wigner 相空间下，高温低密度极限自动平滑退化为经典 Boltzmann 分布与相空间测度 $\mathrm{d}^3r\,\mathrm{d}^3p/h^3$。**

## 2. 为什么热平衡量子系统不能用单个态矢描述

### 2.1 量子叠加与经典统计混合的本质区别

前四章在推导配分函数时，已经默默借用了量子能级 $E_n$ 与 Boltzmann 权重 $p_n = e^{-\beta E_n}/Z$，但一直把体系当作“以经典概率 $p_n$ 处于某个能量本征态 $|n\rangle$”的列表。在完整的量子力学框架下，必须回答一个根本问题：为何不能把概率 $p_n$ 直接写成概率幅 $\sqrt{p_n}$ 的相干叠加态 $|\psi\rangle = \sum_n \sqrt{p_n}\,e^{i\phi_n}|n\rangle$？

用一个最简二能级系统（自旋-$1/2$）即可看清二者的鸿沟。比较以下两种制备方案：

1. **纯态相干叠加**：系统确定地处于 $|\psi_+\rangle = \frac{1}{\sqrt{2}}(|\uparrow\rangle + |\downarrow\rangle)$（即 $\hat\sigma_x$ 的 $+1$ 本征态）。沿 $z$ 轴测 $\hat\sigma_z$，得到 $\pm 1$ 各占 $50\%$；沿 $x$ 轴测 $\hat\sigma_x$，则以 $100\%$ 概率得到 $+1$，$\langle\hat\sigma_x\rangle = 1$。
2. **等权统计混合**：制备装置抛一枚均匀硬币，正面送出 $|\uparrow\rangle$，反面送出 $|\downarrow\rangle$（各占 $50\%$）。沿 $z$ 轴测 $\hat\sigma_z$，同样得到 $\pm 1$ 各占 $50\%$；但沿 $x$ 轴测 $\hat\sigma_x$，由于 $\langle\uparrow|\hat\sigma_x|\uparrow\rangle = \langle\downarrow|\hat\sigma_x|\downarrow\rangle = 0$，得到 $\pm 1$ 仍各占 $50\%$，$\langle\hat\sigma_x\rangle = 0$。

两者的根本差异在于**相位相干性（coherence）**：纯态 $|\psi_+\rangle$ 中 $|\uparrow\rangle$ 与 $|\downarrow\rangle$ 之间存在确定的相对相位，在非对易可观测量（如 $\hat\sigma_x$）的测量中产生建设性/相消性干涉；而统计混合中不同分支的相对相位完全无规，干涉项在系综平均后彻底抵消。对任意非对角算符 $\hat A$，纯态期望值包含交叉干涉项 $\sum_{m\neq n} c_m^* c_n \langle m|\hat A|n\rangle$，而热平衡态中与热库的随机碰撞会迅速破坏微观态间的固定相位关系，因此**任何单个态矢 $|\psi\rangle$ 都无法等价地再现混合态的统计行为**。

### 2.2 混合态的两种物理来源

在实际物理问题中，混合态来自两种截然不同却在局域测量上完全等价的机制：

- **不完全信息（经典系综制备）**：宏观装置无法控制微观自由度，系统以经典概率 $p_i$ 处于某个归一纯态 $|\psi_i\rangle$（系综 $\{(p_i, |\psi_i\rangle)\}$）。此时需要做双重平均：先对给定 $|\psi_i\rangle$ 做量子期望 $\langle\psi_i|\hat A|\psi_i\rangle$，再按 $p_i$ 做统计平均。
- **与环境纠缠并求偏迹（约化态）**：即使“系统 $S$ + 热库 $R$”整体处于一个严格纯态 $|\Psi_{SR}\rangle = \sum_\alpha \sqrt{w_\alpha}\,|\alpha\rangle_S \otimes |\chi_\alpha\rangle_R$（Schmidt 分解，见量子力学书 [第 14 篇](../../quantum-mechanics/docs/14-measurement-epr-bell.md) 与 [第 14s 篇](../../quantum-mechanics/docs/14s-quantum-information.md)），只要我们只对系统 $S$ 测量局域算符 $\hat A_S \otimes \hat I_R$，其期望值就是

$$\langle \Psi_{SR} | \hat A_S \otimes \hat I_R | \Psi_{SR} \rangle = \sum_\alpha w_\alpha \langle\alpha|\hat A_S|\alpha\rangle_S = \mathrm{Tr}_S(\hat\rho_S \hat A_S), \qquad \hat\rho_S \equiv \mathrm{Tr}_R(|\Psi_{SR}\rangle\langle\Psi_{SR}|).$$

只要 $S$ 与 $R$ 存在纠缠（不止一个 $w_\alpha \gt 0$），约化态 $\hat\rho_S$ 就必然是混合态。这正是开放量子系统（包括与大热库接触的正则系综）天然处于混合态的深层量子根源。

## 3. 密度算符的形式体系与性质

### 3.1 定义、表象无关期望值与分解的非唯一性

对于由系综 $\{(p_i, |\psi_i\rangle)\}$（满足 $p_i \ge 0$、$\sum_i p_i = 1$、$\langle\psi_i|\psi_i\rangle = 1$，注意各 $|\psi_i\rangle$ **不必相互正交**）描述的量子系统，定义**密度算符**（density operator，选定基后的矩阵表示称**密度矩阵**）：

$$\boxed{\;\hat\rho \equiv \sum_i p_i\,|\psi_i\rangle\langle\psi_i|\;}$$

任意可观测量 $\hat A$ 的系综期望值即可写成极其紧凑且**表象无关**的迹形式。取任意一组完备正交归一基 $\{|k\rangle\}$（$\sum_k |k\rangle\langle k| = \hat I$），直接展开验证：

$$\langle \hat A \rangle = \sum_i p_i \langle\psi_i|\hat A|\psi_i\rangle = \sum_i p_i \sum_k \langle\psi_i|k\rangle\langle k|\hat A|\psi_i\rangle = \sum_k \langle k|\hat A \left(\sum_i p_i |\psi_i\rangle\langle\psi_i|\right)|k\rangle = \mathrm{Tr}(\hat A\hat\rho),$$

利用迹的循环不变性 $\mathrm{Tr}(\hat A\hat\rho) = \mathrm{Tr}(\hat\rho\hat A)$，得到量子统计力学的核心计算法则：

$$\boxed{\;\langle \hat A \rangle = \mathrm{Tr}(\hat\rho \hat A)\;}$$

在具体基 $\{|k\rangle\}$ 下，矩阵元 $\rho_{kl} = \langle k|\hat\rho|l\rangle$ 有明确的物理读法：**对角元** $\rho_{kk} = \sum_i p_i |\langle k|\psi_i\rangle|^2$ 是在该基下测得态 $|k\rangle$ 的总概率（布居数，population）；**非对角元** $\rho_{kl}$（$k \neq l$）刻画态 $|k\rangle$ 与 $|l\rangle$ 之间的相干性（coherence）。

一个极易忽略的要点是**系综分解的非唯一性**：不同的纯态系综可以给出完全相同的密度算符。例如，对自旋-$1/2$ 体系，按 $50\%$–$50\%$ 混合 $\{|\uparrow\rangle, |\downarrow\rangle\}$ 与按 $50\%$–$50\%$ 混合 $\{|\psi_+\rangle, |\psi_-\rangle\}$ 给出的密度算符同为 $\hat\rho = \frac{1}{2}\hat I$。既然所有可观测量的统计分布完全由 $\mathrm{Tr}(\hat\rho\hat A)$ 决定，任何局域物理实验都不可能区分这两个制备方案——$\hat\rho$ 本身才是量子态的完整、最小表征。

### 3.2 三条基本性质与纯度判据

直接从定义 $\hat\rho = \sum_i p_i |\psi_i\rangle\langle\psi_i|$ 立即推出密度算符的三条公理级性质（反之，希尔伯特空间上任何满足这三条性质的算符都对应一个合法的量子态）：

1. **厄米性（Hermiticity）**：$\hat\rho^\dagger = \sum_i p_i (|\psi_i\rangle\langle\psi_i|)^\dagger = \hat\rho$。由谱定理，$\hat\rho$ 存在一组正交归一的本征基 $\{|n\rangle\}$ 和实本征值 $\{w_n\}$，可谱分解为 $\hat\rho = \sum_n w_n |n\rangle\langle n|$。
2. **半正定性（Positive semi-definiteness）**：对任意态矢 $|\phi\rangle$，有 $\langle\phi|\hat\rho|\phi\rangle = \sum_i p_i |\langle\phi|\psi_i\rangle|^2 \ge 0$。因此所有本征值非负：$w_n \ge 0$。
3. **归一性（Unit trace）**：$\mathrm{Tr}\,\hat\rho = \sum_i p_i \langle\psi_i|\psi_i\rangle = \sum_i p_i = 1$，等价于本征值满足 $\sum_n w_n = 1$。

利用谱分解立即可得区分纯态与混合态的**纯度判据（purity criterion）**：

$$\mathrm{Tr}(\hat\rho^2) = \sum_n w_n^2 \le \left(\sum_n w_n\right)^2 = 1,$$

其中不等式来自 $0 \le w_n \le 1 \Rightarrow w_n^2 \le w_n$。等号成立当且仅当某个本征值 $w_{n_0} = 1$ 而其余皆为 $0$，即 $\hat\rho = |n_0\rangle\langle n_0|$ 是**纯态**（等价条件：$\hat\rho$ 是幂等投影算符 $\hat\rho^2 = \hat\rho$）。对于 $d$ 维希尔伯特空间，由 Cauchy–Schwarz 不等式 $\sum_{n=1}^d w_n^2 \ge \frac{1}{d}(\sum_n w_n)^2 = \frac{1}{d}$，纯度的下界 $1/d$ 在**最大混合态** $\hat\rho = \frac{1}{d}\hat I$ 处达到。

| 比较维度 | 纯态（Pure state） | 混合态（Mixed state） |
|---|---|---|
| 密度算符形式 | $\hat\rho = \lvert\psi\rangle\langle\psi\rvert$（秩为 1 的投影算符） | $\hat\rho = \sum_n w_n \lvert n\rangle\langle n\rvert$（至少两个 $w_n \gt 0$） |
| 幂等性与纯度 | $\hat\rho^2 = \hat\rho$，$\mathrm{Tr}(\hat\rho^2) = 1$ | $\hat\rho^2 \neq \hat\rho$，$\frac{1}{d} \le \mathrm{Tr}(\hat\rho^2) \lt 1$ |
| 任意基下矩阵元 | 满足 $\lvert\rho_{kl}\rvert^2 = \rho_{kk}\rho_{ll}$（最大相干） | 一般 $\lvert\rho_{kl}\rvert^2 \lt \rho_{kk}\rho_{ll}$（相干性受损或为零） |
| 信息完备度与熵 | 量子允许的最大信息，von Neumann 熵 $S = 0$ | 信息缺失或与环境纠缠，$0 \lt S \le k_B\ln d$ |

## 4. von Neumann 熵与 Jaynes 最大熵原理

### 4.1 von Neumann 熵的定义与基本性质

经典统计中，对离散概率分布 $\{p_n\}$ 有 Gibbs–Shannon 熵 $S = -k_B\sum_n p_n\ln p_n$。为了在量子力学中以**基无关**的方式度量混合态的无序度（或信息缺失量），von Neumann 将其推广为**von Neumann 熵**：

$$\boxed{\;S[\hat\rho] \equiv -k_B\,\mathrm{Tr}(\hat\rho\ln\hat\rho) = -k_B \sum_n w_n \ln w_n\;}$$

其中 $\{w_n\}$ 是 $\hat\rho$ 的本征值，并按连续性约定 $0\ln 0 \equiv 0$。算符函数 $\ln\hat\rho$ 定义在 $\hat\rho$ 的本征基上：若 $\hat\rho = \sum_n w_n |n\rangle\langle n|$，则 $\hat\rho\ln\hat\rho = \sum_n (w_n\ln w_n)|n\rangle\langle n|$。von Neumann 熵满足以下关键性质：

1. **非负性与纯态零熵**：因 $0 \le w_n \le 1$，有 $-w_n\ln w_n \ge 0$，故 $S[\hat\rho] \ge 0$；等号成立当且仅当 $\hat\rho$ 为纯态。
2. **幺正不变性**：对任意幺正算符 $\hat U$（$\hat U^\dagger\hat U = \hat I$），$\hat U\hat\rho\hat U^\dagger$ 与 $\hat\rho$ 同谱，故 $S[\hat U\hat\rho\hat U^\dagger] = S[\hat\rho]$。这意味着**孤立系统的纯量子幺正演化不改变 von Neumann 熵**。
3. **最大熵上界**：在 $d$ 维空间中，由严格凹函数 $f(w) = -w\ln w$ 的 Jensen 不等式，

$$S[\hat\rho] = k_B d \sum_{n=1}^d \frac{1}{d}(-w_n\ln w_n) \le k_B d\left(-\frac{1}{d}\ln\frac{1}{d}\right) = k_B\ln d,$$

当且仅当 $w_1 = \dots = w_d = 1/d$（最大混合态 $\hat\rho = \hat I/d$）时取等号。
4. **可加性与次可加性**：对无关联的直积态 $\hat\rho_{AB} = \hat\rho_A \otimes \hat\rho_B$，利用 $\ln(\hat\rho_A\otimes\hat\rho_B) = (\ln\hat\rho_A)\otimes\hat I_B + \hat I_A\otimes(\ln\hat\rho_B)$ 即得严格可加性 $S[\hat\rho_{AB}] = S[\hat\rho_A] + S[\hat\rho_B]$；对一般含纠缠或经典关联的复合态，满足次可加性 $S[\hat\rho_{AB}] \le S[\hat\rho_A] + S[\hat\rho_B]$（对于纯纠缠态，$S[\hat\rho_{AB}] = 0$ 而 $S[\hat\rho_A] = S[\hat\rho_B] \gt 0$，子系统熵即**纠缠熵**）。

### 4.2 Jaynes 最大熵原理：一键导出三大平衡系综

在[第 7 章](07-microcanonical-ensemble.md)–[第 10 章](10-grand-canonical-ensemble.md)中，我们分别借“孤立系等概率假设 + 热库/粒子库展开”推出了微正则、正则和巨正则分布。1957 年 E. T. Jaynes 提出了一个更加统一、无需预设热库模型的视角——**最大熵原理（Principle of Maximum Entropy）**：在仅知晓若干宏观可观测量期望值的条件下，最无偏的平衡密度算符 $\hat\rho$ 应当在满足所有已知约束的前提下，使 von Neumann 熵 $S[\hat\rho]$ 取极大值。

为了同时保证求出的驻点是**严格全局极大值**，先准备一条强有力的算符不等式——**量子 Klein 不等式**（相对熵非负性，详见自检题 3 证明）：对任意两个密度算符 $\hat\rho$、$\hat\sigma$（假设 $\hat\sigma$ 的支集包含 $\hat\rho$ 的支集），量子相对熵满足

$$D(\hat\rho \Vert \hat\sigma) \equiv \mathrm{Tr}\big[\hat\rho(\ln\hat\rho - \ln\hat\sigma)\big] \ge 0,$$

且等号成立当且仅当 $\hat\rho = \hat\sigma$。

现在分别施加三组宏观约束，导出三大系综：

#### 1. 微正则系综（仅约束归一化）

将系统限制在能量壳层 $[E, E+\Delta E]$ 张成的 $\Gamma$ 维希尔伯特子空间 $\mathcal{H}_E$ 内，仅约束 $\mathrm{Tr}\,\hat\rho = 1$。由上节性质 3（或直接把 $\hat\sigma = \hat P_{\mathcal{H}_E}/\Gamma$ 代入 Klein 不等式），全局最大熵唯一地落在投影态上：

$$\hat\rho_{\mathrm{mc}} = \frac{1}{\Gamma}\hat P_{\mathcal{H}_E} = \frac{1}{\Gamma}\sum_{E_n \in [E, E+\Delta E]} |n\rangle\langle n|, \qquad S[\hat\rho_{\mathrm{mc}}] = k_B \ln \Gamma.$$

这正是量子版的等概率原理与 Boltzmann 熵公式。

#### 2. 正则系综（约束归一化与平均能量）

设系统平均能量固定为 $\langle\hat H\rangle = \mathrm{Tr}(\hat\rho\hat H) = U$，归一化 $\mathrm{Tr}\,\hat\rho = 1$。构造 Lagrange 泛函（先按一阶变分求驻点）：

$$\mathcal{L}[\hat\rho] = -\mathrm{Tr}(\hat\rho\ln\hat\rho) - \alpha\big(\mathrm{Tr}\,\hat\rho - 1\big) - \beta\big(\mathrm{Tr}(\hat\rho\hat H) - U\big).$$

对 $\hat\rho$ 作任意厄米变分 $\hat\rho \to \hat\rho + \delta\hat\rho$。虽然 $\hat\rho$ 与 $\delta\hat\rho$ 未必对易，但在迹号下依然成立恒等式 $\delta\,\mathrm{Tr}(\hat\rho\ln\hat\rho) = \mathrm{Tr}\big[(\ln\hat\rho + \hat I)\,\delta\hat\rho\big]$（将 $\delta\hat\rho$ 写到 $\hat\rho$ 的本征基里，非对角元在迹中消失，仅对角元贡献 $\sum_n (\ln w_n + 1)\delta\rho_{nn}$）。因此一阶变分为

$$\delta\mathcal{L} = -\mathrm{Tr}\big[\big(\ln\hat\rho + (1 + \alpha)\hat I + \beta\hat H\big)\delta\hat\rho\big] = 0.$$

由 $\delta\hat\rho$ 的任意性，括号内算符必须恒为零，即 $\ln\hat\rho = -(1+\alpha)\hat I - \beta\hat H$。取指数并用 $\mathrm{Tr}\,\hat\rho = 1$ 消去 $e^{-(1+\alpha)}$，立得**正则密度算符**：

$$\boxed{\;\hat\rho_{\mathrm{c}} = \frac{e^{-\beta\hat H}}{Z}, \qquad Z = \mathrm{Tr}\left(e^{-\beta\hat H}\right)\;}$$

用 Klein 不等式一键验证其确为**全局极大值**：令 $\hat\sigma = \hat\rho_{\mathrm{c}}$，对任意满足 $\mathrm{Tr}\,\hat\rho = 1$ 且 $\mathrm{Tr}(\hat\rho\hat H) = U$ 的密度算符 $\hat\rho$，有

$$0 \le \mathrm{Tr}\big[\hat\rho(\ln\hat\rho - \ln\hat\rho_{\mathrm{c}})\big] = -\frac{S[\hat\rho]}{k_B} + \beta\mathrm{Tr}(\hat\rho\hat H) + \ln Z = -\frac{S[\hat\rho]}{k_B} + \beta U + \ln Z = \frac{S[\hat\rho_{\mathrm{c}}] - S[\hat\rho]}{k_B}.$$

于是 $S[\hat\rho] \le S[\hat\rho_{\mathrm{c}}]$，等号仅当 $\hat\rho = \hat\rho_{\mathrm{c}}$ 成立。乘子的物理解读随之落定：计算 $S[\hat\rho_{\mathrm{c}}] = k_B(\ln Z + \beta U)$，对照热力学关系 $\left(\frac{\partial S}{\partial U}\right)_V = \frac{1}{T}$ 立即认出 $\beta = \frac{1}{k_B T}$，同时导出 Helmholtz 自由能 $F = U - TS = -k_B T\ln Z$。顺便注意，上述不等式移项后等价于固定温度 $T$ 时的 **Gibbs–Bogoliubov 变分原理**：自由能泛函 $F[\hat\rho] \equiv \mathrm{Tr}(\hat\rho\hat H) - T S[\hat\rho]$ 在 $\hat\rho_{\mathrm{c}}$ 处取唯一全局极小值 $F_{\min} = -k_B T\ln Z$。

#### 3. 巨正则系综（增加平均粒子数约束）

在 Fock 空间中，粒子数算符 $\hat N$ 与哈密顿量满足 $[\hat H, \hat N] = 0$。同时约束 $\mathrm{Tr}\,\hat\rho = 1$、$\mathrm{Tr}(\hat\rho\hat H) = U$ 与 $\mathrm{Tr}(\hat\rho\hat N) = \langle N\rangle$，引入乘子 $\beta$ 与 $-\beta\mu$，完全同理的变分与 Klein 不等式立即给出**巨正则密度算符**：

$$\boxed{\;\hat\rho_{\mathrm{gc}} = \frac{e^{-\beta(\hat H - \mu\hat N)}}{\mathcal{Z}}, \qquad \mathcal{Z} = \mathrm{Tr}\left(e^{-\beta(\hat H - \mu\hat N)}\right)\;}$$

其平衡熵为 $S[\hat\rho_{\mathrm{gc}}] = k_B\big(\ln\mathcal{Z} + \beta U - \beta\mu\langle N\rangle\big)$，从而直接还原[第 10 章](10-grand-canonical-ensemble.md)的巨势关系 $\Phi_G = U - TS - \mu\langle N\rangle = -k_B T\ln\mathcal{Z}$。

迹表达式 $Z = \mathrm{Tr}(e^{-\beta\hat H})$ 与 $\mathcal{Z} = \mathrm{Tr}(e^{-\beta(\hat H-\mu\hat N)})$ 的真正威力在于**表象无关性**：即使我们不知道 $\hat H$ 的精确本征态，也可以选任意顺手的完备基（平面波基、坐标基、相干态基或二次量子化占据数基）来求迹，甚至将其改写成虚时路径积分。

## 5. von Neumann 方程与量子 Liouville 定理

### 5.1 von Neumann 方程的推导

考察一个孤立量子系统（哈密顿量为厄米算符 $\hat H$，允许显含时间）。在 Schrödinger 绘景下，系综中的每个纯态分量 $|\psi_i(t)\rangle$ 各自服从 Schrödinger 方程，而经典制备概率 $p_i$ 反映初始时刻的系综权重，不随孤立动力学变化：

$$i\hbar\frac{\partial}{\partial t}|\psi_i(t)\rangle = \hat H|\psi_i(t)\rangle, \qquad -i\hbar\frac{\partial}{\partial t}\langle\psi_i(t)| = \langle\psi_i(t)|\hat H.$$

对 $\hat\rho(t) = \sum_i p_i |\psi_i(t)\rangle\langle\psi_i(t)|$ 两边求时间偏导：

$$i\hbar\frac{\partial\hat\rho}{\partial t} = \sum_i p_i \left[\left(i\hbar\frac{\partial}{\partial t}|\psi_i\rangle\right)\langle\psi_i| + |\psi_i\rangle\left(i\hbar\frac{\partial}{\partial t}\langle\psi_i|\right)\right] = \sum_i p_i\Big(\hat H|\psi_i\rangle\langle\psi_i| - |\psi_i\rangle\langle\psi_i|\hat H\Big),$$

整理即得密度算符的动力学主方程——**von Neumann 方程**（又称量子 Liouville 方程）：

$$\boxed{\;i\hbar\frac{\partial\hat\rho}{\partial t} = [\hat H, \hat\rho]\;}$$

当 $\hat H$ 不显含时间时，其形式解由时间演化算符 $\hat U(t) = e^{-i\hat H t/\hbar}$ 给出：

$$\hat\rho(t) = \hat U(t)\,\hat\rho(0)\,\hat U^\dagger(t) = e^{-i\hat H t/\hbar}\,\hat\rho(0)\,e^{i\hat H t/\hbar}.$$

### 5.2 警惕符号！与 Heisenberg 方程差一个负号

对比 Heisenberg 绘景下不显含时间的可观测量算符 $\hat A_H(t) = e^{i\hat H t/\hbar}\hat A_S e^{-i\hat H t/\hbar}$ 所满足的 Heisenberg 方程：

$$i\hbar\frac{\mathrm{d}\hat A_H}{\mathrm{d}t} = [\hat A_H, \hat H] = -[\hat H, \hat A_H], \qquad\text{而}\qquad i\hbar\frac{\partial\hat\rho_S}{\partial t} = +[\hat H, \hat\rho_S].$$

两者**恰好差一个负号**，切忌混淆！背后的物理逻辑非常直白：$\hat\rho_S(t)$ 住在 Schrödinger 绘景里，它是量子态的外积，随 $\hat U(t)\cdots\hat U^\dagger(t)$ 向前演化；而 $\hat A_H(t)$ 住在 Heisenberg 绘景里，为了把态的演化吸收到算符上，必须用相反的共轭 $\hat U^\dagger(t)\cdots\hat U(t)$ 演化。直接检验期望值在两绘景下的等价性：

$$\langle \hat A \rangle(t) = \mathrm{Tr}\big[\hat\rho_S(t)\hat A_S\big] = \mathrm{Tr}\big[\hat U(t)\hat\rho_S(0)\hat U^\dagger(t)\hat A_S\big] = \mathrm{Tr}\big[\hat\rho_S(0)\,\hat U^\dagger(t)\hat A_S\hat U(t)\big] = \mathrm{Tr}\big[\hat\rho_H\hat A_H(t)\big],$$

其中 Heisenberg 绘景中的密度算符 $\hat\rho_H \equiv \hat\rho_S(0)$ 不随时间变化。在量子力学书 [第 10 篇](../../quantum-mechanics/docs/10-linear-response-kubo.md) 中，正是从 von Neumann 方程出发在相互作用绘景里迭代一阶，推导出了线性响应的 Kubo 公式。

### 5.3 量子 Liouville 定理、平衡定态与熵守恒张力

将 von Neumann 方程改写为

$$\frac{\partial\hat\rho}{\partial t} + \frac{1}{i\hbar}[\hat\rho, \hat H] = 0.$$

对照 Dirac 量子化对应 $\frac{1}{i\hbar}[\hat A, \hat B] \longleftrightarrow \{A, B\}_{\mathrm{PB}}$（Poisson 括号），这与经典统计力学中相空间分布函数 $\rho_{\mathrm{cl}}(q,p,t)$ 满足的 **Liouville 方程**

$$\frac{\partial\rho_{\mathrm{cl}}}{\partial t} + \{\rho_{\mathrm{cl}}, H\}_{\mathrm{PB}} = 0$$

形式和符号都分毫不差！由 von Neumann 方程立得两条核心推论：

1. **平衡定态条件**：宏观平衡要求 $\frac{\partial\hat\rho}{\partial t} = 0$，充要条件是 $[\hat H, \hat\rho] = 0$。若 $\hat H$ 能谱非简并，这意味着平衡密度算符在能量表象中**严格对角**（所有非对角相干元为零）；特别地，任何仅由 $\hat H$（及与 $\hat H$ 对易的守恒量如 $\hat N$）构造的算符函数 $\hat\rho = f(\hat H, \hat N)$——微正则、正则、巨正则全在其中——自动是严格定态。
2. **细粒化熵守恒与第二定律的张力**：既然 $\hat\rho(t) = \hat U(t)\hat\rho(0)\hat U^\dagger(t)$ 是幺正共轭，不仅纯度 $\mathrm{Tr}[\hat\rho(t)^2]$ 恒定不变，整个孤立系统的 **von Neumann 熵也严格守恒**：$S[\hat\rho(t)] = S[\hat\rho(0)]$！这一结论看似与热力学第二定律的熵增矛盾，实际上揭示了**细粒化熵（fine-grained entropy）**与**粗粒化/约化熵（coarse-grained / reduced entropy）**的本质区别：孤立量子多体系统虽整体保持幺正演化，但局域子系统的约化密度矩阵 $\hat\rho_S(t) = \mathrm{Tr}_{\bar S}\hat\rho(t)$ 会因与其余自由度的纠缠扩散而熵增并趋近热态。这正是本书第 18 章（本征态热化假说 ETH）与第 19 章（不可逆性与时间之箭）的核心议题。

## 6. 经典极限的桥梁：坐标表象热密度矩阵与 Wigner 变换

### 6.1 自由粒子的坐标表象热密度矩阵与热 de Broglie 波长

为了直观看到量子密度算符如何过渡到经典热力学，显式计算三维大容器 $V$ 中单个质量为 $m$ 的自由粒子（$\hat H = \frac{\hat{\mathbf{p}}^2}{2m}$）在**坐标表象**下的未归一化热密度矩阵元 $\langle \mathbf{r} | e^{-\beta\hat H} | \mathbf{r}' \rangle$。

插入三维动量完备基 $\int \frac{\mathrm{d}^3 p}{(2\pi\hbar)^3}\,|\mathbf{p}\rangle\langle\mathbf{p}| = \hat I$，其中平面波归一化满足 $\langle\mathbf{r}|\mathbf{p}\rangle = e^{i\mathbf{p}\cdot\mathbf{r}/\hbar}$：

$$\langle \mathbf{r} | e^{-\beta\hat{\mathbf{p}}^2/(2m)} | \mathbf{r}' \rangle = \int \frac{\mathrm{d}^3 p}{(2\pi\hbar)^3}\,\exp\!\left[-\frac{\beta\mathbf{p}^2}{2m} + \frac{i}{\hbar}\mathbf{p}\cdot(\mathbf{r}-\mathbf{r}')\right].$$

三维积分因子化为三个独立的一维高斯积分。对每个分量配方，利用 $\int_{-\infty}^\infty e^{-ap^2 + ibp}\,\mathrm{d}p = \sqrt{\frac{\pi}{a}}\,e^{-b^2/(4a)}$（取 $a = \frac{\beta}{2m}$，$b = \frac{x - x'}{\hbar}$），得

$$\int_{-\infty}^\infty \frac{\mathrm{d}p_x}{2\pi\hbar}\exp\!\left[-\frac{\beta p_x^2}{2m} + \frac{i}{\hbar}p_x(x - x')\right] = \sqrt{\frac{m}{2\pi\beta\hbar^2}}\,\exp\!\left[-\frac{m(x-x')^2}{2\beta\hbar^2}\right].$$

认出[第 9 章](09-classical-ideal-gas.md)引入的**热 de Broglie 波长**

$$\lambda_T \equiv \sqrt{\frac{2\pi\hbar^2}{m k_B T}} = \frac{h}{\sqrt{2\pi m k_B T}},$$

于是 $\sqrt{\frac{m}{2\pi\beta\hbar^2}} = \frac{1}{\lambda_T}$ 且 $\frac{m}{2\beta\hbar^2} = \frac{\pi}{\lambda_T^2}$。三维结果简洁得令人惊叹：

$$\boxed{\;\langle \mathbf{r} | e^{-\beta\hat H} | \mathbf{r}' \rangle = \frac{1}{\lambda_T^3}\,\exp\!\left(-\frac{\pi |\mathbf{r}-\mathbf{r}'|^2}{\lambda_T^2}\right)\;}$$

从这一个公式立刻读出两项极其深刻的物理事实：

1. **配分函数与相空间元 $h^3$ 的自动涌现**：对对角元 $\mathbf{r}' = \mathbf{r}$ 积分求迹，立即得到单粒子正则配分函数

$$Z_1 = \mathrm{Tr}\left(e^{-\beta\hat H}\right) = \int_V \mathrm{d}^3 r\,\langle \mathbf{r} | e^{-\beta\hat H} | \mathbf{r} \rangle = \frac{V}{\lambda_T^3},$$

丝毫无需像经典统计那样“手工补入”相空间体积元 $h^3$——因子 $(2\pi\hbar)^3 = h^3$ 早已天然藏在动量完备基的量子测度里。
2. **$\lambda_T$ 是热平衡下的空间相干长度**：归一化密度矩阵元 $\rho(\mathbf{r}, \mathbf{r}') = \frac{1}{V}\exp(-\pi|\mathbf{r}-\mathbf{r}'|^2/\lambda_T^2)$ 在坐标差 $|\mathbf{r}-\mathbf{r}'| \gg \lambda_T$ 时按高斯迅速衰减。换言之，热平衡中的量子粒子不再是理想点粒子，而是宽度为 $\lambda_T$ 的“热波包”。高温极限 $T \to \infty$（或 $\hbar \to 0$）时 $\lambda_T \to 0$，非对角元缩成 $\delta$ 函数，空间量子相干性彻底消失，回归经典点粒子图像；反之，当粒子平均间距 $n^{-1/3}$ 缩小到与 $\lambda_T$ 相当（即相空间简并度参数 $n\lambda_T^3 \gtrsim 1$）时，相邻粒子的热波包开始重叠，全同粒子的交换对称性（费米子反对称、玻色子对称）不再能忽略——这正是下一章量子统计登场的精确判据。

### 6.2 Wigner 变换与经典相空间分布的退化

为了把任意含势场 $\hat H = \frac{\hat p^2}{2m} + V(\hat q)$ 的量子密度算符 $\hat\rho$ 映射到经典相空间 $(q, p)$ 上，直接调用量子力学书 [第 03s2 篇](../../quantum-mechanics/docs/03s2-phase-space-quantum-mechanics.md) 的 **Wigner 变换**（以一维为例，$d$ 维直接按分量推广）：

$$\boxed{\;W(q,p) \equiv \frac{1}{2\pi\hbar}\int_{-\infty}^{\infty}\mathrm{d}y\; e^{-ipy/\hbar}\,\left\langle q + \frac{y}{2}\right|\hat\rho\left|q - \frac{y}{2}\right\rangle\;}$$

（作变量代换 $y = -2y'$ 即与第 03s2 篇中纯态定义 $\frac{1}{\pi\hbar}\int\mathrm{d}y'\,e^{2ipy'/\hbar}\psi^*(q+y')\psi(q-y')$ 完全重合。）Wigner 函数是实函数，满足归一化 $\iint \mathrm{d}q\,\mathrm{d}p\,W(q,p) = \mathrm{Tr}\,\hat\rho = 1$，且任意算符的量子期望值等价于相空间加权平均 $\mathrm{Tr}(\hat\rho\hat A) = \iint \mathrm{d}q\,\mathrm{d}p\,W(q,p)\,A_{\mathrm{Weyl}}(q,p)$。

先用上节一维自由粒子热密度矩阵检验：把 $\langle q+\tfrac{y}{2}|\hat\rho|q-\tfrac{y}{2}\rangle = \frac{1}{L}\exp\!\left(-\frac{m y^2}{2\beta\hbar^2}\right)$ 代入 Wigner 变换，完成一维高斯积分即得

$$W_{\mathrm{free}}(q,p) = \frac{1}{2\pi\hbar L}\sqrt{\frac{2\pi\beta\hbar^2}{m}}\,\exp\!\left(-\frac{\beta p^2}{2m}\right) = \frac{1}{L\sqrt{2\pi m k_B T}}\,e^{-\beta p^2/(2m)} = \frac{1}{h Z_1}\,e^{-\beta p^2/(2m)}.$$

这**严格等于**经典的 Maxwell–Boltzmann 相空间概率密度！自由粒子的 Wigner 函数对所有温度都严格非负，无任何 $\hbar$ 高阶修正。

对于一般外势 $V(q)$，因为动能算符 $\hat p^2/(2m)$ 与势能算符 $V(\hat q)$ 不对易，需要对未归一化 Wigner 函数 $f(q,p,\beta) \equiv (e^{-\beta\hat H})_{\mathrm{Weyl}}$ 求解 Bloch 方程 $-\frac{\partial f}{\partial\beta} = \frac{1}{2}(H\star f + f\star H)$（其中 $\star$ 是第 03s2 篇的 Moyal 星积）。将 $f$ 按 $\hbar^2$ 展开（由于厄米对称性，所有 $\hbar$ 的奇次幂严格为零），保留到首阶量子修正即得著名的 **Wigner–Kirkwood 展开**：

$$f(q,p,\beta) = e^{-\beta H_{\mathrm{cl}}(q,p)}\left\{1 + \frac{\hbar^2\beta^2}{24m}\left[-3V''(q) + \beta\big(V'(q)\big)^2 + \frac{\beta p^2}{m}V''(q)\right] + O(\hbar^4)\right\},$$

其中 $H_{\mathrm{cl}}(q,p) = \frac{p^2}{2m} + V(q)$。对相空间积分求配分函数 $Z = \iint \frac{\mathrm{d}q\,\mathrm{d}p}{h}\,f(q,p,\beta)$，利用动量高斯平均 $\langle \beta p^2/m \rangle_p = 1$ 以及对 $q$ 的分部积分 $\int e^{-\beta V} V''\,\mathrm{d}q = \beta\int e^{-\beta V}(V')^2\,\mathrm{d}q$，立即得到单粒子正则配分函数的半经典展开：

$$Z(\beta) = Z_{\mathrm{cl}}(\beta)\left[1 - \frac{\hbar^2\beta^2}{24m}\big\langle V''(q)\big\rangle_{\mathrm{cl}} + O(\hbar^4)\right] = Z_{\mathrm{cl}}(\beta)\left[1 - \frac{\hbar^2\beta^3}{24m}\big\langle (V'(q))^2\big\rangle_{\mathrm{cl}} + O(\hbar^4)\right],$$

其中 $Z_{\mathrm{cl}} = \iint \frac{\mathrm{d}q\,\mathrm{d}p}{h}\,e^{-\beta H_{\mathrm{cl}}(q,p)}$。修正项的无量纲控制参数正是 $(\lambda_T / \ell_{\mathrm{pot}})^2$（$\ell_{\mathrm{pot}}$ 是势场变化的特征长度）：

- 当高温/缓变势使得 $\lambda_T \ll \ell_{\mathrm{pot}}$ 时，量子修正以 $O(\hbar^2)$ 消失，Wigner 分布平滑退化为经典正则相空间分布 $W(q,p) \to \frac{1}{h Z_{\mathrm{cl}}}e^{-\beta H_{\mathrm{cl}}(q,p)}$；
- 同时，von Neumann 方程在 Wigner 表象下变为 Moyal 方程 $\frac{\partial W}{\partial t} + \{W, H_{\mathrm{cl}}\}_{\mathrm{PB}} = O(\hbar^2)$，在 $\hbar \to 0$ 极限下精确退化为经典 Liouville 方程。

至此，经典统计力学（相空间密度、Liouville 定理、Boltzmann 因子、测度 $1/h^{dN}$）作为量子统计力学在高温低密度、缓变势极限下的渐近近似，逻辑闭环彻底完成。

## 小结

本章用**密度算符 $\hat\rho$** 把第 7–10 章的系综理论彻底升级为严格、表象无关的量子统计力学框架：

1. **态的表征**：热平衡量子系统因经典信息缺失或与环境纠缠求偏迹而处于混合态，由厄米、半正定、迹为 1 的密度算符 $\hat\rho = \sum_i p_i |\psi_i\rangle\langle\psi_i|$ 完备刻画；期望值 $\langle\hat A\rangle = \mathrm{Tr}(\hat\rho\hat A)$，纯度判据 $\mathrm{Tr}(\hat\rho^2) \le 1$ 区分纯态与混合态。
2. **熵与平衡态生成**：von Neumann 熵 $S[\hat\rho] = -k_B\mathrm{Tr}(\hat\rho\ln\hat\rho)$ 结合 Jaynes 最大熵原理与 Klein 不等式，一次性严格导出微正则（$\hat\rho_{\mathrm{mc}} = \hat P_{\mathcal{H}_E}/\Gamma$）、正则（$\hat\rho_{\mathrm{c}} = e^{-\beta\hat H}/Z$）与巨正则（$\hat\rho_{\mathrm{gc}} = e^{-\beta(\hat H-\mu\hat N)}/\mathcal{Z}$）密度算符，并等价给出 Gibbs–Bogoliubov 自由能变分原理。
3. **动力学与经典桥梁**：孤立演化服从 von Neumann 方程 $i\hbar\partial_t\hat\rho = [\hat H,\hat\rho]$（与 Heisenberg 方程差负号），对应经典 Liouville 定理并保持细粒化熵守恒；坐标表象热密度矩阵自然给出空间相干长度 $\lambda_T$，Wigner 变换给出退化至经典相空间分布的严格 $O(\hbar^2)$ 控制条件。

**通向下游的接口**：当 $n\lambda_T^3 \gtrsim 1$ 时，坐标表象下相邻粒子的热波包重叠，必须将巨正则密度算符 $\hat\rho_{\mathrm{gc}} = e^{-\beta(\hat H - \mu\hat N)}/\mathcal{Z}$ 作用到对称/反对称化的 Fock 空间中——这直接开启第 12 章的 Fermi–Dirac 与 Bose–Einstein 量子统计；von Neumann 方程的微扰展开已对接量子力学书 [第 10 篇](../../quantum-mechanics/docs/10-linear-response-kubo.md) 的 Kubo 线性响应与本书第 27 章的涨落–耗散定理；而“幺正演化保持 von Neumann 熵不变”与热力学熵增之间的张力，将在第 18、19 章（ETH 与时间之箭）以及第 20 章（信息热力学与 Landauer 原理）中被正面回应；在 [QFT 书](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md) 中，$e^{-\beta\hat H}$ 将经由 Wick 转动 $\beta\hbar \leftrightarrow i t$ 成为虚时路径积分与有限温场论的出发点。

## 自检问题

**1.** 考虑处于外磁场中的单个自旋-$1/2$ 粒子，哈密顿量为 $\hat H = -\frac{1}{2}\Delta\,\hat\sigma_z$（其中能级分裂 $\Delta \gt 0$），在温度 $T$ 下处于正则热平衡。请写出 $\hat\sigma_z$ 本征基 $\{|\uparrow\rangle, |\downarrow\rangle\}$ 下的密度矩阵 $\hat\rho$，计算其纯度 $\mathrm{Tr}(\hat\rho^2)$、平均能量 $U = \langle\hat H\rangle$ 和 von Neumann 熵 $S(T)$，并检查 $T \to 0$ 与 $T \to \infty$ 两个极限。若另取纯态 $|\psi\rangle = \sqrt{p_\uparrow}|\uparrow\rangle + \sqrt{p_\downarrow}|\downarrow\rangle$（使它在 $\hat\sigma_z$ 基下有完全相同的对角元），试通过一个具体可观测量区分它与热平衡态 $\hat\rho$。

<details markdown="1"><summary>点击显示答案</summary>

在 $\{|\uparrow\rangle, |\downarrow\rangle\}$ 基下，$\hat H = \mathrm{diag}(-\Delta/2, +\Delta/2)$，正则配分函数为

$$Z = \mathrm{Tr}\left(e^{-\beta\hat H}\right) = e^{\beta\Delta/2} + e^{-\beta\Delta/2} = 2\cosh\!\left(\frac{\beta\Delta}{2}\right).$$

于是正则密度矩阵是对角矩阵：

$$\hat\rho = \begin{pmatrix} p_\uparrow & 0 \\ 0 & p_\downarrow \end{pmatrix}, \qquad p_\uparrow = \frac{e^{\beta\Delta/2}}{2\cosh(\beta\Delta/2)} = \frac{1}{1 + e^{-\beta\Delta}}, \qquad p_\downarrow = \frac{e^{-\beta\Delta/2}}{2\cosh(\beta\Delta/2)} = \frac{1}{1 + e^{\beta\Delta}}.$$

1. **纯度**：

$$\mathrm{Tr}(\hat\rho^2) = p_\uparrow^2 + p_\downarrow^2 = \frac{e^{\beta\Delta} + e^{-\beta\Delta}}{4\cosh^2(\beta\Delta/2)} = \frac{\cosh(\beta\Delta)}{2\cosh^2(\beta\Delta/2)} = \frac{1}{2}\left[1 + \tanh^2\!\left(\frac{\beta\Delta}{2}\right)\right].$$

检验极限：$T \to 0$（$\beta\Delta \to \infty$）时 $\tanh(\beta\Delta/2) \to 1$，故 $\mathrm{Tr}(\hat\rho^2) \to 1$，系统冻结到纯基态 $|\uparrow\rangle\langle\uparrow|$；$T \to \infty$（$\beta\Delta \to 0$）时 $\tanh(\beta\Delta/2) \to 0$，故 $\mathrm{Tr}(\hat\rho^2) \to \frac{1}{2}$，退化为二维最大混合态 $\frac{1}{2}\hat I$。

2. **平均能量**：

$$U = \mathrm{Tr}(\hat\rho\hat H) = -\frac{\Delta}{2}(p_\uparrow - p_\downarrow) = -\frac{\Delta}{2}\tanh\!\left(\frac{\beta\Delta}{2}\right).$$

$T \to 0$ 时 $U \to -\Delta/2$（基态能量）；$T \to \infty$ 时 $U \to 0$（两能级等概率占据）。

3. **von Neumann 熵**：直接用 $S = -k_B(p_\uparrow\ln p_\uparrow + p_\downarrow\ln p_\downarrow)$ 或利用 $S = k_B(\ln Z + \beta U)$：

$$S(T) = k_B\left[\ln\!\left(2\cosh\frac{\beta\Delta}{2}\right) - \frac{\beta\Delta}{2}\tanh\!\left(\frac{\beta\Delta}{2}\right)\right].$$

检验极限：$T \to 0$ 时 $\ln(2\cosh x) \simeq x + e^{-2x}$ 而 $x\tanh x \simeq x(1 - 2e^{-2x})$，相减得 $S \simeq k_B \beta\Delta e^{-\beta\Delta} \to 0$（满足热力学第三定律，纯态零熵）；$T \to \infty$ 时 $x \to 0$，得 $S \to k_B\ln 2$（达到二能级系统最大熵上界）。

4. **与同对角元纯态的区分**：纯态 $|\psi\rangle\langle\psi|$ 的密度矩阵带有非零非对角相干元：

$$\hat\rho_{\mathrm{pure}} = \begin{pmatrix} p_\uparrow & \sqrt{p_\uparrow p_\downarrow} \\ \sqrt{p_\uparrow p_\downarrow} & p_\downarrow \end{pmatrix}.$$

对两者同时测量 $\hat\sigma_x$：热平衡态给出 $\langle\hat\sigma_x\rangle_{\mathrm{th}} = \mathrm{Tr}(\hat\rho\hat\sigma_x) = 0$；而纯态给出

$$\langle\hat\sigma_x\rangle_{\mathrm{pure}} = \mathrm{Tr}(\hat\rho_{\mathrm{pure}}\hat\sigma_x) = 2\sqrt{p_\uparrow p_\downarrow} = \frac{1}{\cosh(\beta\Delta/2)} \gt 0.$$

横向磁化测量立即将相干纯态与热混合态区分开来。

</details>

**2.** 考虑一维量子谐振子 $\hat H = \hbar\omega\left(\hat n + \frac{1}{2}\right)$（本征能级 $E_n = \hbar\omega(n+\frac{1}{2})$，$n = 0, 1, 2, \dots$）。从正则密度算符 $\hat\rho = e^{-\beta\hat H}/Z$ 出发，求配分函数 $Z(\beta)$、平均占据数 $\bar n \equiv \langle\hat n\rangle$、Helmholtz 自由能 $F(T)$，并直接由本征值 $w_n$ 计算 von Neumann 熵 $S = -k_B\sum_{n=0}^\infty w_n\ln w_n$，将其写成仅含 $\bar n$ 的形式，并验证它与热力学关系 $S = -\frac{\partial F}{\partial T}$ 完全一致。

<details markdown="1"><summary>点击显示答案</summary>

1. **配分函数与本征概率**：利用几何级数求迹（记 $x \equiv \beta\hbar\omega \gt 0$）：

$$Z(\beta) = \sum_{n=0}^{\infty} e^{-x(n + 1/2)} = \frac{e^{-x/2}}{1 - e^{-x}} = \frac{1}{2\sinh(x/2)}.$$

因此 $\hat\rho$ 在数态基 $\{|n\rangle\}$ 中的本征值为

$$w_n = \frac{e^{-x(n+1/2)}}{Z} = (1 - e^{-x})\,e^{-nx}.$$

2. **平均占据数**：

$$\bar n = \langle\hat n\rangle = -\frac{\partial\ln Z}{\partial x} - \frac{1}{2} = \frac{1}{2}\coth\!\left(\frac{x}{2}\right) - \frac{1}{2} = \frac{1}{e^{x} - 1} = \frac{1}{e^{\beta\hbar\omega} - 1}.$$

由此可以反解 $e^{-x}$ 与 $1 - e^{-x}$ 为 $\bar n$ 的函数：

$$e^{x} = 1 + \frac{1}{\bar n} = \frac{\bar n + 1}{\bar n} \;\Longrightarrow\; e^{-x} = \frac{\bar n}{\bar n + 1}, \qquad 1 - e^{-x} = \frac{1}{\bar n + 1}.$$

3. **直接计算 von Neumann 熵**：

$$S = -k_B \sum_{n=0}^{\infty} w_n \ln w_n = -k_B \sum_{n=0}^{\infty} w_n \big[\ln(1 - e^{-x}) - n x\big] = -k_B\ln(1 - e^{-x}) + k_B x\,\bar n.$$

将 $1 - e^{-x} = \frac{1}{\bar n + 1}$ 与 $x = \ln\frac{\bar n + 1}{\bar n}$ 代入，整理得极其著名的玻色模熵公式：

$$S = k_B\ln(\bar n + 1) + k_B \bar n \ln\!\left(\frac{\bar n + 1}{\bar n}\right) = k_B\Big[(\bar n + 1)\ln(\bar n + 1) - \bar n\ln\bar n\Big].$$

4. **与 $S = -\frac{\partial F}{\partial T}$ 的对照**：Helmholtz 自由能为

$$F(T) = -k_B T \ln Z = \frac{1}{2}\hbar\omega + k_B T \ln\!\left(1 - e^{-\beta\hbar\omega}\right).$$

对 $T$ 求导（注意 $\frac{\partial(\beta\hbar\omega)}{\partial T} = -\frac{\hbar\omega}{k_B T^2} = -\frac{x}{T}$）：

$$-\frac{\partial F}{\partial T} = -k_B\ln(1 - e^{-x}) - k_B T \cdot \frac{e^{-x}}{1 - e^{-x}}\left(-\frac{x}{T}\right) = -k_B\ln(1 - e^{-x}) + k_B x \frac{1}{e^{x}-1} = -k_B\ln(1 - e^{-x}) + k_B x\,\bar n,$$

与直接由 von Neumann 熵算出的结果完全一致！

</details>

**3.** 证明**量子 Klein 不等式**：对任意两个正定（或 $\hat\sigma$ 支集包含 $\hat\rho$ 支集）的密度算符 $\hat\rho$ 与 $\hat\sigma$，有

$$D(\hat\rho \Vert \hat\sigma) \equiv \mathrm{Tr}\big[\hat\rho(\ln\hat\rho - \ln\hat\sigma)\big] \ge 0,$$

等号成立当且仅当 $\hat\rho = \hat\sigma$。并由此推出固定温度 $T$ 时的 **Gibbs–Bogoliubov 变分原理**：$F[\hat\rho] \equiv \mathrm{Tr}(\hat\rho\hat H) + k_B T\,\mathrm{Tr}(\hat\rho\ln\hat\rho) \ge F_{\mathrm{eq}} = -k_B T\ln Z$。

<details markdown="1"><summary>点击显示答案</summary>

1. **证明 Klein 不等式**：设 $\hat\rho$ 与 $\hat\sigma$ 的谱分解分别为

$$\hat\rho = \sum_i r_i |i\rangle\langle i|, \qquad \hat\sigma = \sum_a s_a |a\rangle\langle a|,$$

其中 $\{|i\rangle\}$ 与 $\{|a\rangle\}$ 各自构成完备正交归一基，且 $r_i \ge 0$、$s_a \gt 0$、$\sum_i r_i = \sum_a s_a = 1$。在 $\{|i\rangle\}$ 基下展开 $\mathrm{Tr}[\hat\rho(\ln\hat\rho - \ln\hat\sigma)]$，并插入完备基 $\sum_a |a\rangle\langle a| = \hat I$：

$$D(\hat\rho \Vert \hat\sigma) = \sum_i r_i \ln r_i - \sum_{i,a} r_i\,|\langle i|a\rangle|^2 \ln s_a = \sum_{i,a} |\langle i|a\rangle|^2 \big(r_i \ln r_i - r_i \ln s_a\big),$$

此处用到 $\sum_a |\langle i|a\rangle|^2 = 1$。把所有 $r_i \gt 0$ 的项改写为 $r_i \ln(r_i / s_a) = -r_i \ln(s_a / r_i)$，并利用基本实数不等式 $\ln x \le x - 1$（对 $x \gt 0$ 成立，等号仅当 $x = 1$）：

$$r_i \ln\frac{r_i}{s_a} = -r_i \ln\frac{s_a}{r_i} \ge -r_i\left(\frac{s_a}{r_i} - 1\right) = r_i - s_a.$$

注意到当 $r_i = 0$ 时，左端按约定为 $0$，而右端 $0 - s_a = -s_a \lt 0$，因此 $r_i\ln r_i - r_i\ln s_a \ge r_i - s_a$ 对所有 $r_i \ge 0$ 一律成立（且等号仅在 $r_i = s_a$ 时取得）。乘以非负权重 $|\langle i|a\rangle|^2$ 并对 $i, a$ 双重求和：

$$D(\hat\rho \Vert \hat\sigma) \ge \sum_{i,a} |\langle i|a\rangle|^2 (r_i - s_a) = \sum_i r_i \underbrace{\sum_a |\langle i|a\rangle|^2}_{=1} - \sum_a s_a \underbrace{\sum_i |\langle i|a\rangle|^2}_{=1} = 1 - 1 = 0.$$

等号成立当且仅当对所有满足 $|\langle i|a\rangle|^2 \gt 0$ 的配对 $(i, a)$ 均有 $r_i = s_a$。这意味着：对每个 $i$，$\hat\sigma |i\rangle = \sum_a s_a |a\rangle\langle a|i\rangle = \sum_a r_i |a\rangle\langle a|i\rangle = r_i |i\rangle = \hat\rho |i\rangle$，即 $\hat\rho = \hat\sigma$。证毕。

2. **推导 Gibbs–Bogoliubov 变分原理**：将正则密度算符 $\hat\sigma = \hat\rho_{\mathrm{c}} = e^{-\beta\hat H}/Z$（其中 $\ln\hat\rho_{\mathrm{c}} = -\beta\hat H - \ln Z\cdot\hat I$）代入 Klein 不等式：

$$0 \le \mathrm{Tr}\big[\hat\rho(\ln\hat\rho + \beta\hat H + \ln Z\,\hat I)\big] = \mathrm{Tr}(\hat\rho\ln\hat\rho) + \beta\,\mathrm{Tr}(\hat\rho\hat H) + \ln Z.$$

两边同乘 $k_B T = 1/\beta \gt 0$ 并移项：

$$F[\hat\rho] \equiv \mathrm{Tr}(\hat\rho\hat H) + k_B T\,\mathrm{Tr}(\hat\rho\ln\hat\rho) \ge -k_B T \ln Z = F_{\mathrm{eq}},$$

等号成立当且仅当 $\hat\rho = \hat\rho_{\mathrm{c}}$。在多体问题中，取试探哈密顿量 $\hat H_0$ 对应的正则态 $\hat\rho_0 = e^{-\beta\hat H_0}/Z_0$ 代入上式，便得到平均场理论的严格上界 $F \le F_0 + \langle\hat H - \hat H_0\rangle_0$。

</details>

**4.** 设由两个量子比特 $A$、$B$ 组成的复合系统处于纯纠缠态

$$|\Psi_{AB}\rangle = \cos\theta\,|0\rangle_A|0\rangle_B + \sin\theta\,|1\rangle_A|1\rangle_B \qquad \left(0 \le \theta \le \frac{\pi}{2}\right).$$

求复合态密度算符 $\hat\rho_{AB}$ 及其 von Neumann 熵 $S_{AB}$；再对子系统 $B$ 求偏迹得到约化密度算符 $\hat\rho_A = \mathrm{Tr}_B\hat\rho_{AB}$，计算它的纯度 $\mathrm{Tr}(\hat\rho_A^2)$ 与 von Neumann 熵 $S_A$。讨论 $\theta = 0$ 与 $\theta = \pi/4$ 两个特例，并说明为什么 $S_A \gt S_{AB} = 0$ 与孤立系统幺正演化熵守恒并不矛盾。

<details markdown="1"><summary>点击显示答案</summary>

1. **复合系统整体态与熵**：整体是纯态，$\hat\rho_{AB} = |\Psi_{AB}\rangle\langle\Psi_{AB}|$，展开为

$$\hat\rho_{AB} = \cos^2\theta\,|00\rangle\langle 00| + \sin^2\theta\,|11\rangle\langle 11| + \sin\theta\cos\theta\big(|00\rangle\langle 11| + |11\rangle\langle 00|\big).$$

纯态的唯一非零本征值为 $1$，因此 $\mathrm{Tr}(\hat\rho_{AB}^2) = 1$，$S_{AB} = -k_B(1\ln 1) = 0$。

2. **对 $B$ 求偏迹得约化密度矩阵**：按定义 $\hat\rho_A = \langle 0|_B \hat\rho_{AB} |0\rangle_B + \langle 1|_B \hat\rho_{AB} |1\rangle_B$。交叉项 $\langle 0|_B (|0\rangle_B\langle 1|_B) |0\rangle_B = 0$ 自动消失，仅留对角项：

$$\hat\rho_A = \cos^2\theta\,|0\rangle_A\langle 0|_A + \sin^2\theta\,|1\rangle_A\langle 1|_A = \begin{pmatrix} \cos^2\theta & 0 \\ 0 & \sin^2\theta \end{pmatrix}.$$

3. **纯度与纠缠熵**：

$$\mathrm{Tr}(\hat\rho_A^2) = \cos^4\theta + \sin^4\theta = 1 - \frac{1}{2}\sin^2(2\theta),$$

$$S_A = -k_B\big(\cos^2\theta\ln\cos^2\theta + \sin^2\theta\ln\sin^2\theta\big).$$

4. **特例与物理含义**：
   - 当 $\theta = 0$ 时，$|\Psi_{AB}\rangle = |0\rangle_A|0\rangle_B$ 是直积态（无纠缠），$\hat\rho_A = |0\rangle_A\langle 0|_A$，纯度为 $1$，$S_A = 0$。
   - 当 $\theta = \pi/4$ 时，$|\Psi_{AB}\rangle = \frac{1}{\sqrt{2}}(|00\rangle + |11\rangle)$ 是最大纠缠 Bell 态，$\hat\rho_A = \frac{1}{2}\hat I_A$ 竟是**最大混合态**（等价于无限高温 $T \to \infty$ 的热平衡态！），纯度降至下界 $\frac{1}{2}$，熵达上界 $S_A = k_B\ln 2$。
   - **不矛盾的原因**：von Neumann 方程的幺正熵守恒仅适用于孤立复合系统整体的细粒化熵 $S_{AB} = 0$；当子系统 $A$ 与外部自由度 $B$ 发生相互作用并建立纠缠时，信息转移到了 $A$、$B$ 之间的非局域量子关联中，导致只看 $A$ 时出现局域熵增 $S_A \gt 0$。在统计力学中，这正是“整个宇宙（系统 + 热库）处于纯态，而小系统本身却表现为热混合态 $\hat\rho_S \propto e^{-\beta\hat H_S}$”的微观机制。

</details>

**5.** 利用第 6.2 节导出的 Wigner–Kirkwood 半经典配分函数展开

$$Z(\beta) = Z_{\mathrm{cl}}(\beta)\left[1 - \frac{\hbar^2\beta^2}{24m}\big\langle V''(q)\big\rangle_{\mathrm{cl}} + O(\hbar^4)\right],$$

计算一维谐振子 $V(q) = \frac{1}{2}m\omega^2 q^2$ 在高温极限（$k_B T \gg \hbar\omega$）下的配分函数 $Z$、Helmholtz 自由能 $F$ 与内能 $U$ 的首阶 $O(\hbar^2)$ 量子修正，并与精确量子解 $Z_{\mathrm{exact}} = [2\sinh(\beta\hbar\omega/2)]^{-1}$ 的 Taylor 展开核对，同时解释首阶修正符号的物理意义。

<details markdown="1"><summary>点击显示答案</summary>

1. **由 Wigner–Kirkwood 公式计算**：对一维谐振子，$V''(q) = m\omega^2$ 是常数，故经典平均 $\langle V''(q)\rangle_{\mathrm{cl}} = m\omega^2$；经典单粒子配分函数为

$$Z_{\mathrm{cl}}(\beta) = \int_{-\infty}^{\infty}\int_{-\infty}^{\infty}\frac{\mathrm{d}q\,\mathrm{d}p}{h}\exp\!\left[-\beta\left(\frac{p^2}{2m} + \frac{1}{2}m\omega^2 q^2\right)\right] = \frac{1}{h}\sqrt{\frac{2\pi m}{\beta}}\sqrt{\frac{2\pi}{\beta m\omega^2}} = \frac{1}{\beta\hbar\omega} = \frac{k_B T}{\hbar\omega}.$$

代入 Wigner–Kirkwood 展开式，得

$$Z(\beta) = \frac{1}{\beta\hbar\omega}\left[1 - \frac{\hbar^2\beta^2\omega^2}{24} + O(\hbar^4)\right].$$

2. **与精确解核对**：将精确结果 $Z_{\mathrm{exact}} = \big[2\sinh(\beta\hbar\omega/2)\big]^{-1}$ 按小参数 $x = \beta\hbar\omega \ll 1$ 展开（利用 $\sinh(x/2) = \frac{x}{2} + \frac{1}{6}\left(\frac{x}{2}\right)^3 + O(x^5) = \frac{x}{2}\left[1 + \frac{x^2}{24} + O(x^4)\right]$）：

$$Z_{\mathrm{exact}} = \frac{1}{x\left[1 + \frac{x^2}{24} + O(x^4)\right]} = \frac{1}{x}\left[1 - \frac{x^2}{24} + O(x^4)\right] = \frac{1}{\beta\hbar\omega}\left[1 - \frac{\hbar^2\beta^2\omega^2}{24} + O(\hbar^4)\right],$$

系数 $-\frac{1}{24}$ 与 Wigner–Kirkwood 展开分毫不差。

3. **自由能与内能的首阶量子修正**：利用 $\ln(1 - \epsilon) \simeq -\epsilon$：

$$F(T) = -k_B T \ln Z = k_B T \ln\!\left(\frac{\hbar\omega}{k_B T}\right) + \frac{\hbar^2\omega^2}{24 k_B T} + O\!\left(\frac{\hbar^4}{T^3}\right),$$

$$U(T) = -\frac{\partial\ln Z}{\partial\beta} = -\frac{\partial}{\partial\beta}\left(-\ln(\beta\hbar\omega) - \frac{\hbar^2\beta^2\omega^2}{24}\right) = k_B T + \frac{\hbar^2\omega^2}{12 k_B T} + O\!\left(\frac{\hbar^4}{T^3}\right).$$

4. **物理意义**：首阶修正对 $F$ 和 $U$ 均为**正值**（即抬高能量与自由能，压低配分函数 $Z \lt Z_{\mathrm{cl}}$）。这是因为在势阱 $V'' \gt 0$ 中，Heisenberg 不确定性原理禁止粒子同时静止于势阱底部，量子零点涨落赋予粒子额外的束缚动能，使得同等温度下量子体系的平均能量高于经典能量均分值 $k_B T$。随着 $T$ 升高，修正项按 $(\hbar\omega / k_B T)^2$ 衰减，平滑回归经典极限。

</details>

## 参考

- Pathria & Beale, *Statistical Mechanics*（4th ed.）, Ch. 5（Quantum Statistics：密度矩阵、微正则/正则/巨正则密度算符、自由粒子与谐振子的坐标表象密度矩阵）.
- J. J. Sakurai & J. Napolitano, *Modern Quantum Mechanics*（3rd ed.）, §3.4（Pure versus Mixed Ensembles and Density Operators）.
- E. T. Jaynes, *Information Theory and Statistical Mechanics*, Phys. Rev. **106**, 620 (1957) & **108**, 171 (1957)（最大熵原理奠基文献）.
- L. D. Landau & E. M. Lifshitz, *Statistical Physics, Part 1*（3rd ed.）, §5（The Statistical Matrix）& §33（Quantum Corrections to the Classical Distribution，Wigner–Kirkwood 展开）.
- 本仓库上游与联动笔记：[第 8 章 正则系综](08-canonical-ensemble.md)、[第 10 章 巨正则系综](10-grand-canonical-ensemble.md)、量子力学书 [第 03s2 篇 相空间量子力学](../../quantum-mechanics/docs/03s2-phase-space-quantum-mechanics.md)、[第 10 篇 线性响应与 Kubo 公式](../../quantum-mechanics/docs/10-linear-response-kubo.md)、[第 14 篇 测量、EPR 与 Bell 不等式](../../quantum-mechanics/docs/14-measurement-epr-bell.md)。
