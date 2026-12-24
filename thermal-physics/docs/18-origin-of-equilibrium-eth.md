# 平衡从何而来：各态历经、混合、典型性与本征态热化假说（ETH）

> **路线图位置**：第 3 部分（公理化与基础问题）· 第 18 章
> **前置知识**：[第 7 章：微正则系综](07-microcanonical-ensemble.md)、[第 11 章：量子系综与密度矩阵](11-quantum-ensembles-density-matrix.md)、[理论力学第 14 章：混沌与 KAM 定理](../../classical-mechanics/docs/14-chaos-and-kam.md)
> **学习目标**：厘清统计力学最核心的基础难题——单系统的时间平均凭什么等于系综平均；掌握 Boltzmann 各态历经假说、Birkhoff 点态各态历经定理与混合（mixing）层级，并理解各态历经纲领面对 KAM 定理与高维时间尺度时的两大致命弱点；掌握现代经典解答——高维相空间的测度集中（典型性）与少体宏观可观测量；理解孤立纯态量子系统的热化悖论，掌握对角系综与本征态热化假说（ETH）的矩阵元拟设，并由 ETH 严格证明单个能量本征态的子系统约化密度矩阵已是热态；了解 ETH 的两类核心反例：可积系统与广义 Gibbs 系综（GGE）、强无序相互作用下的多体局域化（MBL）。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**平衡统计力学之所以对单个孤立宏观系统有效，并非因为系统真有时间在宇宙年龄内走遍整个 $10^{23}$ 维相空间，而是因为高维空间存在极端的“典型性”——经典能量面上几乎全部相体积都给出相同的少体宏观读数，而在孤立量子混沌多体系统中，这种典型性被直接编码进每一个能量本征态内部（本征态热化假说 ETH），使得子系统通过与系统其余部分的量子纠缠，仅凭单个纯本征态便已呈现出热平衡混合态。**

## 2. 核心追问：单系统的时间平均凭什么等于系综平均？

在[第 7 章](07-microcanonical-ensemble.md)中，我们用一条公设——等概率先验假设——构建了整个微正则系综：对于能量为 $E$ 的 $N$ 粒子经典孤立系统，在 $6N$ 维相空间 $\Gamma$ 的等能面 $\Sigma_E = \{x = (\mathbf{q}, \mathbf{p}) \in \Gamma : H(x) = E\}$ 上赋予微正则 Liouville 概率测度

$$\mathrm{d}\mu_E(x) = \frac{1}{\mathcal{Z}_E}\frac{\mathrm{d}\Sigma}{\lVert \nabla H(x) \rVert}, \qquad \mathcal{Z}_E \equiv \int_{\Sigma_E} \frac{\mathrm{d}\Sigma}{\lVert \nabla H(x) \rVert},$$

于是任意物理量 $A(x)$ 的理论预言就是**系综平均（ensemble average）**——对无穷多个满足相同宏观条件的独立副本求平均：

$$\langle A \rangle_{\mathrm{mc}} \equiv \int_{\Sigma_E} A(x)\,\mathrm{d}\mu_E(x).$$

然而实验室里根本没有无穷多个副本。实验物理学家面对的永远是**单个系统**的一条真实动力学轨道 $x(t) = \phi_t(x_0)$，仪器在有限宏观观测时间 $T_{\mathrm{obs}}$ 内读出的是**时间平均（time average）**（甚至在弛豫之后任意时刻的单次快照）：

$$\overline{A}_{T_{\mathrm{obs}}}(x_0) \equiv \frac{1}{T_{\mathrm{obs}}}\int_0^{T_{\mathrm{obs}}} A\bigl(\phi_t(x_0)\bigr)\,\mathrm{d}t.$$

此前我们仅凭 Liouville 定理证明了 $\mu_E$ 是哈密顿相流 $\phi_t$ 下的**不变测度**（即若初态已是微正则分布，它便永不改变）。但这远远不够：任何仅由守恒量构造的分布都是定态。统计力学的基础问题可以浓缩为两记灵魂追问：

1. **相等之问**：对真实孤立系统，凭什么单条轨道的时间平均（乃至绝大多数时刻的瞬时值）等于微正则系综平均 $\langle A \rangle_{\mathrm{mc}}$？
2. **弛豫之问**：如果系统在 $t=0$ 处于远离平衡的初态（例如气体全部挤在容器左半边），微观动力学如何驱动它走向平衡并稳定停留在平衡态？

从 19 世纪末的 Boltzmann 到 21 世纪的量子多体物理，对这两个问题的回答经历了三次深刻范式转移：**各态历经与混合 $\to$ 高维典型性 $\to$ 本征态热化假说（ETH）**。

## 3. 经典回答的第一步：各态历经假说、Birkhoff 定理与混合层级

### 3.1 Boltzmann 各态历经假说与 Birkhoff 点态各态历经定理

Boltzmann 最初设想：如果单个孤立系统的相轨道 $x(t)$ 在足够长时间内能经过等能面 $\Sigma_E$ 上的每一点，且在任意区域停留的时间比例正比于该区域的微正则测度，那么时间平均自然等于系综平均。数学上，一维光滑曲线无法填满高维光滑流形，因此这一设想被修正为**准各态历经假说（quasi-ergodic hypothesis）**——轨道在 $\Sigma_E$ 上稠密。

真正把直觉锻造成严格数学的，是 **Birkhoff 点态各态历经定理（1931）**（以及同年 von Neumann 的 $L^2$ 平均各态历经定理）。设 $(\Sigma_E, \mu_E)$ 为归一化不变概率空间（$\mu_E(\Sigma_E)=1$），$\phi_t$ 为保测相流，则对任意可积函数 $A \in L^1(\Sigma_E, \mu_E)$：

1. 无限时间平均
   $$\overline{A}(x_0) \equiv \lim_{T\to\infty}\frac{1}{T}\int_0^T A\bigl(\phi_t(x_0)\bigr)\,\mathrm{d}t$$
   对 $\mu_E$-几乎所有初始点 $x_0 \in \Sigma_E$ 均存在，且是相流不变量：$\overline{A}(\phi_s x_0) = \overline{A}(x_0)$。
2. 对任意 $\phi_t$-不变可测子集 $B \subset \Sigma_E$（$\phi_t B = B$），$\int_B \overline{A}(x)\,\mathrm{d}\mu_E = \int_B A(x)\,\mathrm{d}\mu_E$。
3. **充要判据**：时间平均几乎处处等于系综平均，即

$$\boxed{\;\overline{A}(x_0) = \langle A \rangle_{\mathrm{mc}} \quad (\mu_E\text{-a.e.},\ \forall A \in L^1)\;}$$

当且仅当相流是**各态历经的（ergodic，又称度量不可约 metrically indecomposable）**：任何满足 $\phi_t B = B$ 的不变可测集 $B$ 只能有 $\mu_E(B) = 0$ 或 $\mu_E(B) = 1$（换言之，等能面不能被拆成两块测度皆为正、彼此永不串门的不变区域）。

这条定理极为优美：若存在除能量外的独立光滑守恒量 $I(x)$，其水平集 $\{I(x) \le c\}$ 便是测度介于 $0$ 与 $1$ 之间的不变子集，系统立刻不各态历经；反之，若能量面不可约，则轨道在任一区域 $B$ 中停留的长期时间分数精确等于其测度 $\mu_E(B)$。

### 3.2 各态历经不足以热化：混合（Mixing）与遍历层级

然而，**各态历经只保证时间平均收敛，绝不保证非平衡分布真正弛豫到平衡**！

看一个极简反例：二维环面 $\mathbb{T}^2 = [0,1)^2$ 上的无理匀速流 $\phi_t(\theta_1, \theta_2) = (\theta_1 + \omega_1 t, \theta_2 + \omega_2 t) \pmod 1$，其中频率比 $\omega_1/\omega_2 \notin \mathbb{Q}$。可以证明它是严格各态历经的。但若在 $t=0$ 把一团非平衡相空间概率密度 $\rho_0(\theta_1, \theta_2)$ 集中在环面的一小块区域 $B$ 内，随时间演化它只是**刚性平移**到 $\phi_t B$，形状、尺寸与集中度丝毫不散！因此瞬时平均值 $\langle A \rangle_t = \int A(x)\rho(x,t)\,\mathrm{d}\mu$ 永不收敛，只是永无止境地准周期振荡——尽管它取无限时间平均后确实等于 $\langle A \rangle_{\mathrm{mc}}$。

要解释宏观分布如何从非平衡“不可逆”地弥散为平衡（Gibbs 著名的“一杯清水里滴入墨水经搅拌均匀化”比喻），我们需要比各态历经更强的动力学性质——**混合（mixing）**。若对任意两个可测集合 $B, C \subset \Sigma_E$，有

$$\boxed{\;\lim_{t\to\infty} \mu_E(\phi_t B \cap C) = \mu_E(B)\,\mu_E(C),\;}$$

则称相流是混合的。物理意义极其直观：初始集中在 $B$ 中的“墨滴”，在保体积的拉伸与折叠下被拉成遍布整个等能面的极细丝带，以至于落入任何固定观测窗口 $C$ 中的墨水比例最终恰好等于 $C$ 的体积占比。等价地，混合意味着任意 $L^2$ 物理量的时间关联函数严格退关联，且任意光滑初始分布 $\rho_0(x)$ 下的瞬时系综期望弱收敛到微正则平衡值：

$$\lim_{t\to\infty}\bigl\langle A(t)\,B(0)\bigr\rangle_{\mathrm{mc}} = \langle A\rangle_{\mathrm{mc}}\langle B\rangle_{\mathrm{mc}}, \qquad \lim_{t\to\infty}\int_{\Sigma_E} A(x)\,\rho(x,t)\,\mathrm{d}\mu_E(x) = \langle A\rangle_{\mathrm{mc}}.$$

注意这与 Liouville 定理毫无冲突：细粒化相空间密度 $\rho(x,t)$ 沿轨道保持不变（墨水总体积不变），但在任何固定分辨率（粗粒化）或光滑可观测量 $A(x)$ 的测试下，$\rho(x,t)$ 弱收敛于均匀分布 $\rho_{\mathrm{eq}} = 1$。

现代动力系统理论把经典哈密顿系统的混沌程度排列为著名的**各态历经层级（ergodic hierarchy）**（由弱到强严格包含）：

| 层级 | 核心数学特征 | 典型物理系统 | 能否解释弛豫到平衡 |
| :--- | :--- | :--- | :--- |
| 可积系统（Integrable） | 存在 $n$ 个对合守恒量，相空间叶状分解为不变环面 | 理想谐振子链、Kepler 问题 | 不能（保持准周期记忆） |
| 各态历经（Ergodic） | 不变可测集测度只能为 $0$ 或 $1$，时间平均等于系综平均 | 环面无理流 | 仅时间平均成立，瞬时分布不弥散 |
| 混合（Mixing） | $\mu_E(\phi_t B \cap C) \to \mu_E(B)\mu_E(C)$，关联衰减 | 混沌双曲流、Anosov 流 | 能（粗粒化分布弱收敛到平衡） |
| K-系统 / Bernoulli 系统 | 正 Kolmogorov–Sinai 熵与正 Lyapunov 指数，强指数混合 | Sinai 台球、硬球气体（Sinai–Simányi） | 能，且具备指数级快退关联 |

## 4. 各态历经纲领的两大致命弱点

尽管 Sinai 等人历经数十年艰苦证明了理想硬球气体确实满足 K-系统/各态历经性质，现代统计物理界却达成了一个清醒共识：**各态历经与混合既不是热平衡成立的必要条件，也远不足以解释实验室中实际发生的热化**。它存在两大致命弱点：

### 弱点一：KAM 定理表明通用哈密顿系统并不严格各态历经

在[理论力学第 14 章](../../classical-mechanics/docs/14-chaos-and-kam.md)中，我们看到 **KAM 定理**给“加一点非线性微扰就能破坏可积性、实现各态历经”的乐观幻想浇了一盆冷水。对近可积哈密顿量 $H = H_0(I) + \varepsilon H_1(I, \theta)$，只要未扰动系统非退化且 $\varepsilon$ 足够小，绝大多数满足丢番图频率条件的无理不变环面依然存活，并在等能面上占据**正测度**！这些不变环面的并集构成测度严格介于 $0$ 与 $1$ 之间的不变集合，直接违背 Birkhoff 定理的度量不可约条件。

即使对 $n \ge 3$ 自由度，残留的共振薄层经由 Arnold 网连通全局（Arnold 扩散），其扩散时间也遵循 Nekhoroshev 指数型上界，在弱非谐晶体等系统中长到完全不可观测；此外，具有自发对称破缺的系统（如居里温度以下的铁磁体）在热力学极限下被宏观测度势垒分隔为正负磁化两个互不连通的遍历分支，本身就明显破坏了全局各态历经，却照样完美服从局部热力学定律。

### 弱点二：灾难性的遍历时间尺度

更致命的一击来自**时间尺度**。Birkhoff 定理中的时间平均取的是 $T \to \infty$ 极限；物理实验的测量时间 $T_{\mathrm{obs}}$ 却只有几毫秒到几小时。

试估算一条经典轨道“均匀走遍”宏观系统等能面需要多久：一个含 $N \sim 10^{23}$ 个分子的气体，即使把每个自由度的坐标范围粗略划分为区区 $2$ 个格子，能量壳内也有大约 $\Omega \sim e^{S/k_B} \sim 2^{6N} \sim 10^{10^{23}}$ 个宏观可分辨的相空间单元。假设系统每经过一次分子碰撞时间 $\tau_c \sim 10^{-10}\,\mathrm{s}$（甚至退一步，每经过一个 Planck 时间 $t_P \sim 10^{-43}\,\mathrm{s}$）就能跳进一个全新的相空间单元，走遍能量壳所需的时间依然是

$$t_{\mathrm{erg}} \sim \tau_c \cdot e^{S/k_B} \sim 10^{10^{23}}\,\mathrm{s},$$

而整个宇宙的年龄不过 $t_{\mathrm{univ}} \approx 4.3 \times 10^{17}\,\mathrm{s}$！一杯热茶只需几分钟就达到热平衡，绝不是因为它的相轨道在几分钟内走遍了 $10^{10^{23}}$ 个相空间单元。事实上，在任何人类或宇宙时间尺度内，一条轨道只能扫过等能面中微不足道的一条细线。

这两大弱点迫使我们彻底反思：**如果轨道根本没走遍相空间，为什么几乎每次测量都正好撞上微正则系综平均值？**

## 5. 现代经典解答：高维典型性（Typicality）与少体可观测量

Khinchin（1949）与 Lebowitz（1993/1999）指出了各态历经纲领犯下的根本概念错位：Birkhoff 定理试图对**任意** $L^1$ 函数（哪怕是把相空间切成诡异碎片的病态指示函数）以及**任意**小自由度 $N$ 都强行成立；然而热力学只关心**自由度极大（$N \sim 10^{23}$）**的系统，并且只测量**少体/加和型宏观可观测量（summatory / few-body observables）**，如动能密度、局域粒子数密度、单粒子速度分布、压强等。

一旦锁定“大 $N$ + 宏观可观测量”，高维几何会爆发一种惊人现象——**测度集中（measure concentration）**，物理上称为**典型性（typicality）**：

> **经典典型性原理**：在 $N \gg 1$ 的等能面 $\Sigma_E$ 上，任意宏观可观测量 $A(x)$ 几乎处处取同一个常数值 $\langle A \rangle_{\mathrm{mc}}$；偏离该值的“非典型”区域在 $\Sigma_E$ 中所占的微正则测度随 $N$ 呈指数级（或至少幂律级）趋于零。

### 5.1 加和可观测量的 Chebyshev 集中界

考虑形如 $A(x) = \frac{1}{N}\sum_{i=1}^N a_i(x_i)$ 的宏观强度量（例如单粒子平均动能或磁化强度），其中各粒子单量 $a_i$ 在微正则分布下具有有限方差 $\sigma_0^2$ 与短程关联（关联长度远小于系统尺度，故 $\sum_{j}\mathrm{Cov}(a_i, a_j) = c \sim O(1)$）。则微正则方差为

$$\mathrm{Var}_{\mathrm{mc}}(A) \equiv \bigl\langle (A - \langle A\rangle_{\mathrm{mc}})^2 \bigr\rangle_{\mathrm{mc}} = \frac{1}{N^2}\sum_{i,j=1}^N \mathrm{Cov}(a_i, a_j) = \frac{c}{N}.$$

直接应用概率论的 **Chebyshev 不等式**，对任意固定容差 $\varepsilon \gt 0$，等能面上 $A(x)$ 偏离系综平均值超过 $\varepsilon$ 的坏点集合测度满足

$$\boxed{\;\mu_E\Bigl(\bigl\{x \in \Sigma_E : \lvert A(x) - \langle A\rangle_{\mathrm{mc}}\rvert \ge \varepsilon\bigr\}\Bigr) \le \frac{\mathrm{Var}_{\mathrm{mc}}(A)}{\varepsilon^2} = \frac{c}{N\varepsilon^2} \xrightarrow{N\to\infty} 0.\;}$$

这还只是最保守的二阶矩上界。按照[第 7 章](07-microcanonical-ensemble.md)的 Boltzmann 熵公式（及第 17 章的大偏差/Einstein 涨落理论），对应宏观态 $M$（如容器左右两侧粒子数之差）的相空间区域 $\Gamma_M \subset \Sigma_E$ 占据的体积比例为

$$\frac{\mu_E(\Gamma_M)}{\mu_E(\Gamma_{\mathrm{eq}})} = \exp\!\left(-\frac{S_{\mathrm{eq}} - S(M)}{k_B}\right) \sim e^{-\alpha N} \qquad (\alpha \gt 0).$$

对于 $N \sim 10^{23}$，**平衡宏观态 $\Gamma_{\mathrm{eq}}$ 并非等能面上的一个小点，它几乎占据了等能面的 $100\%$（误差小于 $e^{-10^{20}}$）**！

### 5.2 高维超球面几何：从单个能量面直接长出 Maxwell 分布

高维典型性最震撼的几何演示，是无需任何“热库”或“各态历经”，直接从孤立理想气体的等能面几何导出 Maxwell 速度分布。考虑 $N$ 个无相互作用经典粒子，总能量 $E = \sum_{i=1}^N \frac{\mathbf{p}_i^2}{2m} \equiv \frac{3}{2}Nk_B T$ 固定，动量微观态均匀分布在半径 $R = \sqrt{2mE}$ 的 $(3N-1)$ 维超球面 $S^{3N-1}(R)$ 上。

给定第 $1$ 个粒子的动量 $\mathbf{p}_1$（满足 $\lvert\mathbf{p}_1\rvert \lt R$），其余 $N-1$ 个粒子仍构成半径为 $R' = \sqrt{R^2 - \mathbf{p}_1^2}$ 的 $(3N-4)$ 维超球面。由于 $d$ 维超球面面积正比于 $R^{d-1}$，第 $1$ 个粒子动量的边缘微正则概率密度为

$$P(\mathbf{p}_1) \propto \frac{(R^2 - \mathbf{p}_1^2)^{(3N-5)/2}}{R^{3N-2}} \propto \left(1 - \frac{\mathbf{p}_1^2}{2mE}\right)^{(3N-5)/2} = \left(1 - \frac{\mathbf{p}_1^2}{3N m k_B T}\right)^{(3N-5)/2}.$$

取热力学极限 $N \to \infty$（利用 $(1 - u/N)^N \to e^{-u}$），立刻得到精确的 Maxwell–Boltzmann 分布：

$$\boxed{\;P(\mathbf{p}_1) = \frac{1}{(2\pi m k_B T)^{3/2}}\exp\!\left(-\frac{\mathbf{p}_1^2}{2m k_B T}\right).\;}$$

不仅如此，可以证明：在超球面 $S^{3N-1}(R)$ 上**随机抽取单个点** $(\mathbf{p}_1, \dots, \mathbf{p}_N)$，这 $N$ 个粒子动量的经验直方图几乎必然（以 $1 - O(e^{-\alpha N})$ 的压倒性测度）就已经是 Maxwell 分布！

至此，经典热化的谜底水落石出：孤立系统根本不需要花 $10^{10^{23}}$ 秒走遍等能面。它只需要借助局域碰撞在微观弛豫时间 $\tau_{\mathrm{rel}}$ 内**逃离**初始极小的非典型区域 $\Gamma_0$，一旦进入占据几乎全部体积的典型海 $\Gamma_{\mathrm{eq}}$，**无论它停在其中哪一点、走了多短的一段路，所有宏观可观测量都已经等于微正则系综平均 $\langle A\rangle_{\mathrm{mc}}$**。甚至像理想气体或某些微扰近可积系统，只要没有把整个轨道困在宏观非典型子空间里的宏观守恒律，局部动力学只需把初始关联打散便足以达成宏观热化。

## 6. 孤立量子系统的热化难题与本征态热化假说（ETH）

当我们把视线转向真实的微观世界——**孤立量子多体系统**时，热化问题反而变得更加尖锐，甚至看似存在逻辑悖论。

### 6.1 幺正演化下的量子热化悖论

设孤立量子系统的哈密顿量 $\hat{H}$ 具有正交归一能量本征态 $\hat{H}\lvert E_n\rangle = E_n\lvert E_n\rangle$。系统在 $t=0$ 制备于一个非平衡纯态 $\lvert\psi(0)\rangle = \sum_n c_n \lvert E_n\rangle$（其平均能量 $\bar{E} = \langle\psi(0)\lvert\hat{H}\rvert\psi(0)\rangle$，且物理可制备初态的能量涨落满足 $\Delta E \ll \bar{E}$）。在 Schrödinger 方程的幺正演化下：

$$\lvert\psi(t)\rangle = \sum_n c_n e^{-\mathrm{i}E_n t/\hbar}\lvert E_n\rangle, \qquad \hat{\rho}(t) = \lvert\psi(t)\rangle\langle\psi(t)\rvert.$$

这里立刻冒出三个尖锐的悖论：

1. **纯态永不变混**：系统整体在任何时刻都是纯态，$\mathrm{Tr}\bigl(\hat{\rho}(t)^2\bigr) \equiv 1$，整个系统的 von Neumann 熵恒等于零：
   $$S_{\mathrm{vN}}(t) = -k_B \mathrm{Tr}\bigl(\hat{\rho}(t)\ln\hat{\rho}(t)\bigr) \equiv 0.$$
   零熵纯态怎么可能变成具有广延热力学熵 $S(E) \propto N k_B$ 的热平衡态？
2. **能量布居数永恒冻结**：每个能量本征态的占据概率 $\lvert c_n\rvert^2$ 严格不随时间改变！经典动力学可以通过非线性相互作用改变粒子能量分布，而量子力学演化方程是严格**线性**的，没有任何相空间轨道的指数拉伸与折叠。
3. **对角系综记住初态**：计算任意少体局域可观测量 $\hat{A}$ 的瞬时期望值（记矩阵元 $A_{mn} \equiv \langle E_m\lvert\hat{A}\rvert E_n\rangle$）：
   $$\langle\psi(t)\lvert\hat{A}\rvert\psi(t)\rangle = \sum_n \lvert c_n\rvert^2 A_{nn} + \sum_{m \neq n} c_m^* c_n e^{\mathrm{i}(E_m - E_n)t/\hbar} A_{mn}.$$
   若能谱无大简并，取无限时间平均会因相位振荡相消而抹去所有 $m \neq n$ 的非对角项，得到所谓**对角系综（diagonal ensemble）**的预言：
   $$\overline{\langle\hat{A}\rangle} \equiv \lim_{T\to\infty}\frac{1}{T}\int_0^T \langle\psi(t)\lvert\hat{A}\rvert\psi(t)\rangle\,\mathrm{d}t = \sum_n \lvert c_n\rvert^2 A_{nn} = \mathrm{Tr}\bigl(\hat{\rho}_{\mathrm{diag}}\hat{A}\bigr), \qquad \hat{\rho}_{\mathrm{diag}} \equiv \sum_n \lvert c_n\rvert^2 \lvert E_n\rangle\langle E_n\rvert.$$

悖论的核心在此彻底暴露：$\hat{\rho}_{\mathrm{diag}}$ 显式依赖于指数多个初态权重 $\{\lvert c_n\rvert^2\}$（不同初态的 $\lvert c_n\rvert^2$ 分布千差万别），而微正则系综的预言 $\langle\hat{A}\rangle_{\mathrm{mc}}(\bar{E})$ 却**只依赖于总平均能量 $\bar{E}$**！如果 $\lvert c_n\rvert^2$ 永远不会变成微正则常数 $1/\Omega$，凭什么对几乎所有初态都有 $\sum_n \lvert c_n\rvert^2 A_{nn} = \langle\hat{A}\rangle_{\mathrm{mc}}(\bar{E})$？

### 6.2 本征态热化假说（ETH）的 Deutsch–Srednicki 拟设

Deutsch（1991）与 Srednicki（1994, 1999）提出了一个石破天惊的解答：既然权重 $\lvert c_n\rvert^2$ 不肯变成常数，要让加权平均 $\sum_n \lvert c_n\rvert^2 A_{nn}$ 与权重细节无关，唯一的办法就是**被平均的对象 $A_{nn}$ 本身在狭窄能量壳内几乎就是常数**！

更完整地，对于一般的非可积（量子混沌）多体哈密顿量，任意物理少体/局域可观测量 $\hat{A}$ 在能量本征基下的矩阵元满足**本征态热化假说（Eigenstate Thermalization Hypothesis, ETH）**拟设：

$$\boxed{\;\langle E_m \lvert \hat{A} \rvert E_n \rangle = \mathcal{A}(\bar{E})\,\delta_{mn} + e^{-S(\bar{E})/(2k_B)}\, f_A(\bar{E}, \omega)\, R_{mn}\;}$$

其中各符号含义精确如下：

- $\bar{E} \equiv \frac{E_m + E_n}{2}$ 为平均能量，$\omega \equiv \frac{E_m - E_n}{\hbar}$ 为跃迁角频率；
- $S(\bar{E}) = k_B \ln\Omega(\bar{E})$ 为能量 $\bar{E}$ 处的微正则热力学熵（与体系体积 $V$ 或粒子数 $N$ 成正比，故 $e^{-S(\bar{E})/(2k_B)}$ 随系统尺度**指数压低**）；
- $\mathcal{A}(\bar{E})$ 与 $f_A(\bar{E}, \omega)$ 均为各自变元的光滑实/复函数（对厄米算符，$\mathcal{A}(\bar{E})$ 为实数且 $f_A(\bar{E}, -\omega) = f_A^*(\bar{E}, \omega)$，其中 $\mathcal{A}(\bar{E})$ 正是微正则期望值 $\langle\hat{A}\rangle_{\mathrm{mc}}(\bar{E})$）；
- $R_{mn}$ 是均值为 $0$、方差为 $1$ 的伪随机变量（对厄米算符满足 $R_{nm} = R_{mn}^*$；对时间反演不变系统为实数，否则为复数），源自多体混沌本征态的随机矩阵（RMT）结构。

### 6.3 ETH 的三条严格推论

只要算符 $\hat{A}$ 满足 ETH 拟设，孤立量子系统的热化难题便迎刃而解：

**推论一：对角系综与微正则系综等价（消除初态记忆）**。设初态能量涨落 $\Delta E = \sqrt{\langle\hat{H}^2\rangle - \bar{E}^2}$ 满足热力学标度 $\Delta E / \bar{E} \sim N^{-1/2}$（任何具有短程空间关联的局域初态均满足此条件）。将平滑函数 $A_{nn} = \mathcal{A}(E_n)$ 在 $\bar{E}$ 附近做 Taylor 展开（忽略指数小的 $e^{-S/(2k_B)}$ 涨落）：

$$\overline{\langle\hat{A}\rangle} = \sum_n \lvert c_n\rvert^2 \left[\mathcal{A}(\bar{E}) + \mathcal{A}'(\bar{E})(E_n - \bar{E}) + \frac{1}{2}\mathcal{A}''(\bar{E})(E_n - \bar{E})^2 + \cdots\right].$$

由归一化 $\sum_n \lvert c_n\rvert^2 = 1$ 与 $\sum_n \lvert c_n\rvert^2 (E_n - \bar{E}) = 0$，一阶项严格消失，留下

$$\overline{\langle\hat{A}\rangle} = \mathcal{A}(\bar{E}) + \frac{1}{2}\mathcal{A}''(\bar{E})(\Delta E)^2 + \cdots.$$

对强度宏观量，$\mathcal{A}(\bar{E})$ 仅是能量密度 $\bar{E}/N$ 的函数，故 $\mathcal{A}''(\bar{E}) \sim O(N^{-2})$；而 $(\Delta E)^2 \sim O(N)$，因此修正项仅为 $O(N^{-1}) \to 0$！于是无论初态权重 $\lvert c_n\rvert^2$ 细节如何，只要能量分布足够窄，就有

$$\overline{\langle\hat{A}\rangle} = \mathcal{A}(\bar{E}) + O(N^{-1}) = \langle\hat{A}\rangle_{\mathrm{mc}}(\bar{E}) + O(N^{-1}).$$

**推论二：瞬时值长期紧贴平衡值（时间涨落指数压低）**。对角系综只给出时间平均，还需确认系统弛豫后不会剧烈偏离平均值。计算 $\langle\hat{A}(t)\rangle$ 的无限时间方差（假设通用混沌谱无简并能级差，即 $E_m - E_n = E_k - E_l$ 仅当 $m=k, n=l$ 或 $m=n, k=l$）：

$$\sigma_A^2 \equiv \lim_{T\to\infty}\frac{1}{T}\int_0^T \Bigl(\langle\hat{A}(t)\rangle - \overline{\langle\hat{A}\rangle}\Bigr)^2\mathrm{d}t = \sum_{m \neq n} \lvert c_m\rvert^2 \lvert c_n\rvert^2 \lvert A_{mn}\rvert^2.$$

由于 $\sum_m \lvert c_m\rvert^2 = 1$，立刻得到一个极紧的普适上界：

$$\sigma_A^2 \le \max_{m \neq n}\lvert A_{mn}\rvert^2 \sum_{m,n} \lvert c_m\rvert^2 \lvert c_n\rvert^2 = \max_{m \neq n}\lvert A_{mn}\rvert^2 \sim e^{-S(\bar{E})/k_B}.$$

即使初态只叠加了极少数本征态（甚至仅仅两个本征态），只要非对角元受 $e^{-S/(2k_B)}$ 压低，长期时间涨落便被指数压制到 $e^{-S(\bar{E})/k_B} \sim e^{-\alpha N}$！这与第 5 节的经典大偏差压低如出一辙。

同时我们也能看穿 ETH 中因子 $e^{-S(\bar{E})/(2k_B)}$ 里那个 $\frac{1}{2}$ 的物理必然性：单个本征态的量子涨落 $\langle E_n\lvert\hat{A}^2\rvert E_n\rangle - \langle E_n\lvert\hat{A}\rvert E_n\rangle^2 = \sum_{m\neq n}\lvert A_{mn}\rvert^2$ 涉及对指数多个末态 $m$ 求和，态密度 $g(E_m) \propto e^{+S(E_m)/k_B}$ 恰好与 $\lvert A_{mn}\rvert^2 \propto e^{-S(\bar{E})/k_B}$ 精准相消，从而给出与温度相关的有限 $O(1)$ 热力学涨落（详见自检问题第 3、4 题）！

**推论三：单个能量本征态的子系统约化密度矩阵已是热态**。这彻底解开了“整体纯态零熵如何产生热混合态”的终极悖论！把孤立系统划分为一个小空间子区域 $S$ 与其余补集（充当内禀热库）$B$，希尔伯特空间分解为 $\mathcal{H} = \mathcal{H}_S \otimes \mathcal{H}_B$（体积 $V_S \ll V_B$）。对任意能量本征态 $\lvert E_n\rangle$，定义子系统 $S$ 的约化密度算符：

$$\hat{\rho}_S^{(n)} \equiv \mathrm{Tr}_B\bigl(\lvert E_n\rangle\langle E_n\rvert\bigr).$$

同时定义微正则系综在 $S$ 上的约化热态 $\hat{\rho}_{S,\mathrm{th}}(T) \equiv \mathrm{Tr}_B\bigl(\hat{\rho}_{\mathrm{mc}}(E_n)\bigr)$。正如[第 8 章](08-canonical-ensemble.md)与[第 11 章](11-quantum-ensembles-density-matrix.md)所证，当 $V_S \ll V_B$ 且 $S$ 与 $B$ 的边界耦合相比体能量可忽略时，对微正则态求偏迹自动给出正则 Gibbs 态：

$$\hat{\rho}_{S,\mathrm{th}}(T) \simeq \frac{e^{-\beta \hat{H}_S}}{Z_S}, \qquad \beta = \frac{1}{k_B T} = \frac{1}{k_B}\left.\frac{\partial S}{\partial E}\right|_{E_n}.$$

现在取任意只作用在子系统 $S$ 上的局域算符 $\hat{A}_S \otimes \hat{I}_B$。它在单个本征态中的期望值满足 ETH 对角元条件：

$$\mathrm{Tr}_S\bigl(\hat{\rho}_S^{(n)} \hat{A}_S\bigr) = \langle E_n\lvert (\hat{A}_S \otimes \hat{I}_B)\rvert E_n\rangle = \mathcal{A}_S(E_n) + O\bigl(e^{-S(E_n)/(2k_B)}\bigr) = \mathrm{Tr}_S\bigl(\hat{\rho}_{S,\mathrm{th}}(T)\,\hat{A}_S\bigr) + O\bigl(e^{-S(E_n)/(2k_B)}\bigr).$$

由于上式对 $\mathcal{H}_S$ 上的一组完备算符基（维度为 $d_S^2$，远小于 $e^{S/k_B}$）**同时成立**，密度矩阵本身必须逐元相等：

$$\boxed{\;\hat{\rho}_S^{(n)} = \mathrm{Tr}_B\bigl(\lvert E_n\rangle\langle E_n\rvert\bigr) \simeq \frac{e^{-\beta \hat{H}_S}}{Z_S}\;}$$

这一结果震撼人心：

1. **热库就在系统内部**：孤立量子系统并不需要外部热库；对于任何局域子系统 $S$，系统的其余部分 $B$ 本身就是完美的量子热库。
2. **热力学熵即纠缠熵**：尽管整体纯态的 von Neumann 熵恒为零，但子系统 $S$ 的**纠缠熵** $S_{\mathrm{ent}}(S) = -k_B \mathrm{Tr}_S\bigl(\hat{\rho}_S^{(n)}\ln\hat{\rho}_S^{(n)}\bigr)$ 精确等于子系统的热力学熵 $S_{\mathrm{th}}(S) \propto V_S$（遵循**体积律 volume law**）！初态通常为低纠缠直积态，孤立系统的热化过程本质上就是**量子纠缠在全局扩散、把初始局域信息编码进高度非局域多体关联之中**的过程——任何局域测量都无法再读出这些信息，从而表观上不可逆地呈现热平衡。
3. **与量子典型性的呼应**：事实上，由 **正则典型性定理（Canonical Typicality**，Goldstein–Lebowitz–Tumulka–Zanghì / Popescu–Short–Winter 2006）可知，在微正则能量壳的希尔伯特空间中按 Haar 测度随机抽取一个纯态，其子系统约化密度矩阵几乎必然（概率 $1 - O(e^{-c d_B})$）等于 $\hat{\rho}_{S,\mathrm{th}}$。ETH 的深刻之处在于：它断言物理混沌哈密顿量的**每一个具体能量本征态**都像 Haar 典型态一样，天然携带了热平衡性质。

## 7. ETH 的反例：可积系统（GGE）与多体局域化（MBL）

ETH 是强有力的物理假说（已在大量非可积自旋链、Hubbard 模型与冷原子数值模拟中被高精度验证），但它并非数学定理。恰恰是研究 **ETH 何时失效**，催生了近二十年量子非平衡物理最活跃的两大前沿：量子可积系统与多体局域化。

### 7.1 量子可积系统与广义 Gibbs 系综（GGE）

在经典力学中，具有 $N$ 个独立守恒量的可积系统无法各态历经；其量子对应是**量子可积系统（quantum integrable systems）**，如一维横向场 Ising 模型（经 Jordan–Wigner 变换化为自由费米子）、一维 $\delta$-相互作用玻色气体（Lieb–Liniger 模型，2006 年 Kinoshita 等人在冷原子“量子牛顿摆”实验中直接观测到其数千次碰撞后仍不热化）以及一维海森堡 XXZ 自旋链。

这类系统拥有**广延多个**（$O(N)$ 个）彼此对易的局域或准局域守恒荷 $\{\hat{I}_\alpha\}$：

$$[\hat{H}, \hat{I}_\alpha] = 0, \qquad [\hat{I}_\alpha, \hat{I}_\beta] = 0 \qquad (\alpha = 1, 2, \dots, M \sim O(N)).$$

正因如此，处于同一狭窄能量壳 $E_n \approx \bar{E}$ 内的不同能量本征态可以携带截然不同的其他守恒荷本征值，导致 $A_{nn}$ 在相邻本征态间剧烈跳变——**ETH 彻底失效**。孤立演化下，系统永不遗忘初态中所有守恒荷的期望值 $\langle\hat{I}_\alpha\rangle_0$，因此不会弛豫到普通的正则 Gibbs 态 $\propto e^{-\beta\hat{H}}$。

它会弛豫到什么状态？运用[第 11 章](11-quantum-ensembles-density-matrix.md)的 **Jaynes 最大熵原理**：在同时满足所有广延守恒荷约束 $\mathrm{Tr}(\hat{\rho}\hat{I}_\alpha) = \langle\hat{I}_\alpha\rangle_0$ 的条件下极大化 von Neumann 熵 $S = -k_B \mathrm{Tr}(\hat{\rho}\ln\hat{\rho})$，Rigol 等人（2007）提出体系局域可观测量将弛豫到**广义 Gibbs 系综（Generalized Gibbs Ensemble, GGE）**：

$$\boxed{\;\hat{\rho}_{\mathrm{GGE}} = \frac{1}{Z_{\mathrm{GGE}}}\exp\!\left(-\sum_\alpha \lambda_\alpha \hat{I}_\alpha\right), \qquad Z_{\mathrm{GGE}} = \mathrm{Tr}\,\exp\!\left(-\sum_\alpha \lambda_\alpha \hat{I}_\alpha\right),\;}$$

其中 Lagrange 乘子 $\{\lambda_\alpha\}$ 由方程 $\mathrm{Tr}(\hat{\rho}_{\mathrm{GGE}}\hat{I}_\alpha) = \langle\psi(0)\lvert\hat{I}_\alpha\rvert\psi(0)\rangle$ 唯一确定。当系统仅微弱偏离可积点时，往往会先在短时间内弛豫到一个准稳态 GGE 平台，即**预热化（prethermalization）**，随后才在极长时间尺度上缓慢漂移至真正的热平衡——这正是经典 KAM/Nekhoroshev 慢扩散在量子多体中的回响。

### 7.2 强无序与相互作用：多体局域化（MBL）

可积系统虽然违反 ETH，却往往是脆弱的——在哈密顿量里加入任意微小的非可积微扰，广延守恒荷通常便土崩瓦解，系统重新服从 ETH。是否存在一种**对微小微扰稳健的（generic）**非热化量子物相？

答案是肯定的：在**强无序且存在相互作用**的孤立低维量子多体系统中（原型为一维随机场海森堡自旋链 $\hat{H} = J\sum_i \hat{\mathbf{S}}_i\cdot\hat{\mathbf{S}}_{i+1} + \sum_i h_i \hat{S}_i^z$，其中随机局域磁场 $h_i \in [-W, W]$，无序强度 $W \gg J$），Basko–Aleiner–Altshuler（2006）与后续研究揭示了一种全新的动力学相——**多体局域化（Many-Body Localization, MBL）**。它是单粒子 Anderson 局域化在多体相互作用与有限能量密度下的延续。

MBL 违反 ETH 的微观根源在于**涌现可积性（emergent integrability）**：在强无序 MBL 相中，存在一个准局域幺正变换，将物理自旋算符映射为一组广延多个、在空间上呈指数局域化的守恒二能级算符 $\hat{\tau}_i^z$（称为 **l-bits** 或局域运动积分 LIOMs），满足 $[\hat{H}, \hat{\tau}_i^z] = 0$ 与 $[\hat{\tau}_i^z, \hat{\tau}_j^z] = 0$，使原哈密顿量严格对角化为

$$\hat{H}_{\mathrm{MBL}} = E_0 + \sum_i \tilde{h}_i \hat{\tau}_i^z + \sum_{i \lt j} J_{ij}\hat{\tau}_i^z\hat{\tau}_j^z + \sum_{i \lt j \lt k} J_{ijk}\hat{\tau}_i^z\hat{\tau}_j^z\hat{\tau}_k^z + \cdots,$$

其中多体耦合随空间距离指数衰减：$\lvert J_{ij}\rvert \sim J_0 e^{-\lvert i-j\rvert/\xi}$（$\xi$ 为局域化长度）。由于这组 l-bits 源于强无序而非精细调节的对称性，它在微弱局域微扰下依然稳健存在（仅轻微改变 $\xi$ 与局域缀饰形态）。

| 物理特征 | 热化相（服从 ETH） | 多体局域化相（MBL，违反 ETH） |
| :--- | :--- | :--- |
| 能量本征态纠缠熵 | 体积律 $S_{\mathrm{ent}}(S) \propto V_S$（等于热力学熵） | 面积律 $S_{\mathrm{ent}}(S) \propto \partial V_S$（即使在无限高温能区） |
| 能级间距统计 | Wigner–Dyson 分布（存在能级排斥） | Poisson 分布（相邻局域态互不排斥） |
| 局域初态记忆与输运 | 记忆迅速抹除，电荷/自旋/能量可输运 | 初始密度不均永不消失，直流电导与热导为零 |
| 淬火后纠缠增长 | 弹道式线性增长 $S_{\mathrm{ent}}(t) \propto t$ | 相互作用退相导致的对数慢增长 $S_{\mathrm{ent}}(t) \sim \xi \ln(J_0 t/\hbar)$ |
| 子系统能否自充当热库 | 能，补集 $B$ 使 $S$ 弛豫到热态 | 不能，系统无法充当自身的热库 |

值得一提的是，在完全热化（强 ETH）与完全局域化/可积之间，近年还发现了**弱 ETH 破缺**现象（如量子多体疤痕 quantum many-body scars 与希尔伯特空间碎片化）：绝大多数本征态依然服从 ETH，但能谱中嵌入了测度为零的少数低纠缠非热本征态，使得从特定初态出发的系统出现持久的周期复苏。

## 小结

本章完整梳理了“统计力学系综为何有效”的百年演进脉络：

1. **经典动力学路线**：Birkhoff 定理把“时间平均 = 系综平均”归结为各态历经，而**混合**进一步解释了初始非平衡分布的弱收敛弛豫；但 KAM 定理（近可积系统不遍历）与 $t_{\mathrm{erg}} \sim \tau_c e^{S/k_B}$ 的宇宙学时间尺度证明，各态历经纲领无法承担热化的实际重任。
2. **经典高维典型性**：在 $N \gg 1$ 与少体宏观可观测量下，测度集中使平衡宏观态 $\Gamma_{\mathrm{eq}}$ 占据等能面 $1 - O(e^{-\alpha N})$ 的体积；系统只需逃离微小的非典型初态区域，无需走遍相空间便已处于平衡。
3. **量子孤立热化（ETH）**：针对纯态幺正演化零熵、$\lvert c_n\rvert^2$ 冻结的悖论，Deutsch–Srednicki 的 ETH 拟设
   $$\langle E_m\lvert\hat{A}\rvert E_n\rangle = \mathcal{A}(\bar{E})\delta_{mn} + e^{-S(\bar{E})/(2k_B)} f_A(\bar{E}, \omega) R_{mn}$$
   证明了对角系综自动等价于微正则系综、时间涨落按 $e^{-S/k_B}$ 指数压低，且**单个能量本征态的子系统约化密度矩阵已是正则热态**（纠缠熵即热力学熵）。
4. **热化的边界**：存在广延守恒荷的可积系统弛豫到广义 Gibbs 系综（GGE），而强无序相互作用下的多体局域化（MBL）凭涌现 l-bits 在有限能量密度下稳健破坏 ETH。

**通向下游的接口**：本章解释了为什么孤立系统“几乎总是”处于平衡，却还没有回答更深一层的问题——既然平衡态占据几乎全部相空间，为什么现实世界一开始处于低熵非平衡态、且宏观演化具有确定的方向？这正是下一章（第 19 章：不可逆性与时间之箭）的主题。此外，ETH 非对角包络函数 $f_A(\bar{E}, \omega)$ 直接给出了单个本征态的响应谱与涨落–耗散定理（见自检问题第 4 题），无缝衔接本书第 27 章与[量子力学书第 10 篇](../../quantum-mechanics/docs/10-linear-response-kubo.md)的 Kubo 线性响应理论；而 MBL 与局域化输运则在[凝聚态书第 10 章](../../condensed-matter/docs/10-quantum-transport.md)中进一步展开。

## 自检问题

**1.** 考虑二维环面 $\mathbb{T}^2 = [0, 1)^2$（配备均匀 Lebesgue 测度 $\mathrm{d}\mu = \mathrm{d}x_1\,\mathrm{d}x_2$）上的匀速相流

$$\phi_t(x_1, x_2) = (x_1 + \omega_1 t,\; x_2 + \omega_2 t) \pmod 1,$$

其中 $\omega_1, \omega_2 \neq 0$ 且频率比 $\omega_1 / \omega_2 \notin \mathbb{Q}$。利用二维 Fourier 级数展开证明：(a) 该系统是**各态历经**的（任何满足 $f(\phi_t x) = f(x)$ 的 $L^2(\mathbb{T}^2)$ 函数必几乎处处为常数）；(b) 该系统**不是混合**的（构造具体可观测量 $A(x)$ 与 $B(x)$ 并计算时间关联函数 $\langle A(\phi_t x) B(x)\rangle$，说明它不趋于 $\langle A\rangle\langle B\rangle$）。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 证明各态历经性**：由 Birkhoff 定理的等价表述，系统各态历经当且仅当每个流不变的 $L^2$ 函数几乎处处为常数（取不变集 $B$ 的指示函数 $\mathbf{1}_B$ 即知其只能为 $0$ 或 $1$，从而 $\mu(B) = 0$ 或 $1$）。将任意 $f \in L^2(\mathbb{T}^2)$ 展开为 Fourier 级数：

$$f(x_1, x_2) = \sum_{(k_1, k_2) \in \mathbb{Z}^2} c_{k_1, k_2}\,e^{\mathrm{i}2\pi(k_1 x_1 + k_2 x_2)}.$$

施加相流演化 $\phi_t$ 后：

$$f\bigl(\phi_t(x_1, x_2)\bigr) = \sum_{(k_1, k_2) \in \mathbb{Z}^2} c_{k_1, k_2}\,e^{\mathrm{i}2\pi(k_1\omega_1 + k_2\omega_2)t}\,e^{\mathrm{i}2\pi(k_1 x_1 + k_2 x_2)}.$$

若 $f(\phi_t x) = f(x)$ 对所有 $t \in \mathbb{R}$ 几乎处处成立，由 Fourier 系数的唯一性，对所有 $(k_1, k_2) \in \mathbb{Z}^2$ 及所有 $t \in \mathbb{R}$ 必有

$$c_{k_1, k_2}\Bigl(e^{\mathrm{i}2\pi(k_1\omega_1 + k_2\omega_2)t} - 1\Bigr) = 0.$$

因为 $\omega_1/\omega_2 \notin \mathbb{Q}$，对于任何非零整数对 $(k_1, k_2) \neq (0, 0)$，必有 $k_1\omega_1 + k_2\omega_2 \neq 0$，于是总能取 $t$ 使括号内因子非零，迫使 $c_{k_1, k_2} = 0$。因此仅留零模 $f(x_1, x_2) = c_{0,0}$（几乎处处为常数），证明该无理流严格各态历经。

**(b) 证明不满足混合性**：选取可观测量 $A(x) = e^{\mathrm{i}2\pi x_1}$ 与 $B(x) = e^{-\mathrm{i}2\pi x_1}$。显然各自的相空间平均均为零：

$$\langle A\rangle = \int_0^1\int_0^1 e^{\mathrm{i}2\pi x_1}\,\mathrm{d}x_1\,\mathrm{d}x_2 = 0, \qquad \langle B\rangle = 0 \implies \langle A\rangle\langle B\rangle = 0.$$

但时间关联函数为

$$\bigl\langle A(\phi_t x)\,B(x)\bigr\rangle = \int_0^1\int_0^1 e^{\mathrm{i}2\pi(x_1 + \omega_1 t)} e^{-\mathrm{i}2\pi x_1}\,\mathrm{d}x_1\,\mathrm{d}x_2 = e^{\mathrm{i}2\pi\omega_1 t}.$$

当 $t \to \infty$ 时，$e^{\mathrm{i}2\pi\omega_1 t}$ 的模长恒为 $1$，永不衰减到 $\langle A\rangle\langle B\rangle = 0$（若取实函数 $A = B = \cos(2\pi x_1)$，则关联函数为 $\frac{1}{2}\cos(2\pi\omega_1 t)$，同样永不衰减）。因此无理流各态历经却绝不混合：初始相空间局部块只做刚性平移而不发生弥散。

</details>

**2.** 考虑 $N$ 个无相互作用经典粒子组成的孤立系统，总能量固定为 $E = \sum_{i=1}^N \frac{\mathbf{p}_i^2}{2m} = \frac{3}{2}Nk_B T$，动量向量 $\mathbf{P} = (\mathbf{p}_1, \dots, \mathbf{p}_N)$ 均匀分布在半径 $R = \sqrt{2mE}$ 的 $(3N-1)$ 维超球面 $S^{3N-1}(R)$ 上。(a) 利用 $d$ 维超球面面积公式 $A_{d-1}(R) = \frac{2\pi^{d/2}}{\Gamma(d/2)} R^{d-1}$ 与 Stirling 近似，严格推导单个粒子动量 $\mathbf{p}_1$ 的归一化边缘概率密度 $P(\mathbf{p}_1)$，证明 $N \to \infty$ 时收敛到 Maxwell–Boltzmann 分布；(b) 进一步任取包含 $M$ 个粒子的子系统（$1 \ll M \ll N$），计算其平均单粒子动能 $\bar{\varepsilon}_M \equiv \frac{1}{M}\sum_{i=1}^M \frac{\mathbf{p}_i^2}{2m}$ 的微正则均值与方差，并给出 Chebyshev 测度集中界。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 单粒子动量边缘分布与归一化**：在 $3N$ 维动量空间中，薄球壳 $[R, R+\mathrm{d}R]$ 的体积元为 $A_{3N-1}(R)\,\mathrm{d}R$。固定第 $1$ 个粒子动量在 $[\mathbf{p}_1, \mathbf{p}_1 + \mathrm{d}^3 p_1]$ 内时，其余 $3(N-1)$ 个动量分量满足 $\sum_{i=2}^N \mathbf{p}_i^2 = R'^2 \equiv R^2 - \mathbf{p}_1^2$，由于 $R'\,\mathrm{d}R' = R\,\mathrm{d}R$，对应薄壳体积元为 $\mathrm{d}^3 p_1 \cdot A_{3N-4}(R')\,\mathrm{d}R' = \mathrm{d}^3 p_1 \cdot A_{3N-4}(R')\frac{R}{R'}\,\mathrm{d}R$。两者相除即得精确有限-$N$ 边缘分布：

$$P_N(\mathbf{p}_1) = \frac{R\,A_{3N-4}\bigl(\sqrt{R^2 - \mathbf{p}_1^2}\bigr)}{\sqrt{R^2 - \mathbf{p}_1^2}\,A_{3N-1}(R)} = \frac{\Gamma\bigl(\frac{3N}{2}\bigr)}{\pi^{3/2}\,\Gamma\bigl(\frac{3N-3}{2}\bigr)\,R^3}\left(1 - \frac{\mathbf{p}_1^2}{R^2}\right)^{(3N-5)/2}$$

（支集为 $\lvert\mathbf{p}_1\rvert \lt R$）。下面取 $N \to \infty$ 极限，记 $x = \frac{3N}{2} \gg 1$。由 Gamma 函数渐近公式 $\frac{\Gamma(x)}{\Gamma(x - a)} \simeq x^a$（直接由 Stirling 公式 $\Gamma(x) \simeq \sqrt{2\pi/x}\,(x/e)^x$ 验证：$\frac{\Gamma(x)}{\Gamma(x-3/2)} \simeq x^{3/2}$），并代入 $R^2 = 2mE = 3N m k_B T = 2x\,m k_B T$：

$$\frac{\Gamma\bigl(\frac{3N}{2}\bigr)}{\pi^{3/2}\,\Gamma\bigl(\frac{3N-3}{2}\bigr)\,R^3} \simeq \frac{x^{3/2}}{\pi^{3/2}(2x\,m k_B T)^{3/2}} = \frac{1}{(2\pi m k_B T)^{3/2}}.$$

指数因子部分：

$$\left(1 - \frac{\mathbf{p}_1^2}{3N m k_B T}\right)^{(3N-5)/2} = \exp\!\left[\frac{3N-5}{2}\ln\!\left(1 - \frac{\mathbf{p}_1^2}{3N m k_B T}\right)\right] \xrightarrow{N\to\infty} \exp\!\left(-\frac{\mathbf{p}_1^2}{2m k_B T}\right).$$

合起来精确得到归一化 Maxwell–Boltzmann 分布 $P(\mathbf{p}_1) = (2\pi m k_B T)^{-3/2}\exp\!\bigl(-\mathbf{p}_1^2/(2m k_B T)\bigr)$。

**(b) 子系统平均动能的方差与测度集中**：由球面对称性，任意单个动量分量 $p_\alpha$（$\alpha = 1, \dots, 3N$）完全等价。因 $\sum_{\alpha=1}^{3N} p_\alpha^2 = R^2$，对称性直接给出精确均值：

$$\langle p_\alpha^2 \rangle = \frac{R^2}{3N} = m k_B T \implies \langle \bar{\varepsilon}_M \rangle = \frac{1}{M}\sum_{i=1}^M \frac{3\langle p_\alpha^2\rangle}{2m} = \frac{3}{2}k_B T.$$

求精确四阶矩时，利用超球面上的 Dirichlet/Beta 积分（或令单位球面分量 $u_\alpha = p_\alpha / R$）：单个分量满足 $\langle u_1^4 \rangle = \frac{3}{3N(3N+2)}$，不同分量满足 $\langle u_1^2 u_2^2 \rangle = \frac{1}{3N(3N+2)}$（验证：$3N\langle u_1^4\rangle + 3N(3N-1)\langle u_1^2 u_2^2\rangle = \frac{3 + 3N - 1}{3N+2} = 1$，完全自洽！）。

对于包含 $3M$ 个动量分量的子系统，$\bar{\varepsilon}_M = \frac{R^2}{2mM}\sum_{\alpha=1}^{3M} u_\alpha^2$，故

$$\langle \bar{\varepsilon}_M^2 \rangle = \left(\frac{R^2}{2mM}\right)^2 \Bigl[3M\langle u_1^4\rangle + 3M(3M-1)\langle u_1^2 u_2^2\rangle\Bigr] = \left(\frac{3N k_B T}{2M}\right)^2 \frac{3M(3M + 2)}{3N(3N + 2)}.$$

减去 $\langle\bar{\varepsilon}_M\rangle^2 = \left(\frac{3}{2}k_B T\right)^2$，化简得精确微正则方差：

$$\mathrm{Var}_{\mathrm{mc}}(\bar{\varepsilon}_M) = \left(\frac{3}{2}k_B T\right)^2 \left[\frac{N(3M+2)}{M(3N+2)} - 1\right] = \left(\frac{3}{2}k_B T\right)^2 \frac{2(N - M)}{M(3N + 2)} = \frac{3}{2}(k_B T)^2 \frac{1 - M/N}{M\bigl(1 + \frac{2}{3N}\bigr)}.$$

当 $1 \ll M \ll N$ 时，$\mathrm{Var}_{\mathrm{mc}}(\bar{\varepsilon}_M) \simeq \frac{3(k_B T)^2}{2M}$（$M \to N$ 时因总能量守恒，方差平滑降回 $0$）。由 Chebyshev 不等式，对任意相对偏差 $\delta \gt 0$：

$$\mu_E\!\left(\left\lvert\bar{\varepsilon}_M - \frac{3}{2}k_B T\right\rvert \ge \delta\cdot \frac{3}{2}k_B T\right) \le \frac{\mathrm{Var}_{\mathrm{mc}}(\bar{\varepsilon}_M)}{\delta^2\bigl(\frac{3}{2}k_B T\bigr)^2} \simeq \frac{2}{3M\delta^2}.$$

可见只要子系统宏观大（如 $M \sim 10^{18}$），整个等能面上几乎全部点都给出相同的子系统动能温度，这就是典型性的定量体现。

</details>

**3.** 设孤立量子多体系统的局域厄米算符 $\hat{A}$ 满足 ETH 拟设

$$A_{mn} = \mathcal{A}(\bar{E})\,\delta_{mn} + e^{-S(\bar{E})/(2k_B)}\, f_A(\bar{E}, \omega)\, R_{mn}.$$

(a) 设系统处于纯态 $\lvert\psi(t)\rangle = \sum_n c_n e^{-\mathrm{i}E_n t/\hbar}\lvert E_n\rangle$，假设能谱无简并且无简并能级差（$E_m - E_n = E_k - E_l \neq 0 \implies m=k, n=l$），严格推导 $\langle\hat{A}(t)\rangle$ 的无限时间方差 $\sigma_A^2 = \overline{(\langle\hat{A}(t)\rangle - \overline{\langle\hat{A}\rangle})^2}$，证明其受 $e^{-S(\bar{E})/k_B}$ 指数压低；(b) 计算单个能量本征态 $\lvert E_n\rangle$ 中 $\hat{A}$ 的量子方差 $\Delta A_n^2 \equiv \langle E_n\lvert\hat{A}^2\rvert E_n\rangle - \langle E_n\lvert\hat{A}\rvert E_n\rangle^2$，并结合态密度 $g(E) \propto e^{S(E)/k_B}$ 说明：为了使 $\Delta A_n^2$ 为有限的非零热力学量 $O(1)$，ETH 非对角元的指数压低因子**必须**恰好为 $e^{-S(\bar{E})/(2k_B)}$。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 期望值的长时间方差**：由正文已知 $\overline{\langle\hat{A}\rangle} = \sum_n \lvert c_n\rvert^2 A_{nn}$，因此瞬时偏离为

$$\delta A(t) \equiv \langle\hat{A}(t)\rangle - \overline{\langle\hat{A}\rangle} = \sum_{m \neq n} c_m^* c_n A_{mn}\,e^{\mathrm{i}(E_m - E_n)t/\hbar}.$$

平方并取无限时间平均（利用 $\delta A(t)$ 为实数，写成 $\delta A(t)\,\delta A^*(t)$）：

$$\sigma_A^2 = \lim_{T\to\infty}\frac{1}{T}\int_0^T \sum_{m\neq n}\sum_{k\neq l} c_m^* c_n c_k c_l^* A_{mn} A_{kl}^*\,e^{\mathrm{i}(E_m - E_n - E_k + E_l)t/\hbar}\,\mathrm{d}t.$$

利用 $\lim_{T\to\infty}\frac{1}{T}\int_0^T e^{\mathrm{i}\Omega t}\,\mathrm{d}t = \delta_{\Omega, 0}$，结合“无简并能级差”条件（因 $m \neq n$ 且 $k \neq l$，故 $E_m - E_n = E_k - E_l$ 仅在 $m=k$ 且 $n=l$ 时成立），双重求和坍缩为：

$$\sigma_A^2 = \sum_{m \neq n} \lvert c_m\rvert^2 \lvert c_n\rvert^2 \lvert A_{mn}\rvert^2.$$

将 ETH 非对角元代入，记初态能量支集内非对角元模方的最大值为 $M_{\max}^2 \equiv \max_{m\neq n}\lvert A_{mn}\rvert^2 \sim e^{-S(\bar{E})/k_B}\max\lvert f_A\rvert^2$，由于 $\sum_{m\neq n}\lvert c_m\rvert^2\lvert c_n\rvert^2 \le \bigl(\sum_m\lvert c_m\rvert^2\bigr)^2 = 1$，立得

$$\sigma_A^2 \le M_{\max}^2 \sim e^{-S(\bar{E})/k_B}.$$

事实上，若初态分布在 $N_{\mathrm{eff}} = \bigl(\sum_n \lvert c_n\rvert^4\bigr)^{-1}$ 个本征态上，涨落甚至被进一步压低（典型初态的 $N_{\mathrm{eff}}$ 自身也可很大）。无论如何，只要系统处于热力学大尺度，期望值在弛豫后的绝大部分时间内都死死贴在 $\overline{\langle\hat{A}\rangle}$ 附近。

**(b) 单个本征态的量子方差与 $e^{-S/(2k_B)}$ 的必然性**：在 $\langle E_n\lvert\hat{A}^2\rvert E_n\rangle$ 中插入完备能量本征基 $\sum_m \lvert E_m\rangle\langle E_m\rvert = \hat{I}$：

$$\Delta A_n^2 = \sum_m \langle E_n\lvert\hat{A}\rvert E_m\rangle\langle E_m\lvert\hat{A}\rvert E_n\rangle - \lvert A_{nn}\rvert^2 = \sum_{m \neq n} \lvert A_{mn}\rvert^2.$$

假设非对角元的熵压低因子为一般形式 $e^{-\gamma S(\bar{E})/k_B}$（待定指数 $\gamma$）。在连续谱近似下，把对 $m$ 的离散求和替换为对能量 $E_m = E_n + \hbar\omega$ 的积分，乘以态密度 $g(E_m) = \frac{1}{\Delta_0} e^{S(E_m)/k_B}$（其中 $\Delta_0$ 为特征微观能量尺度，用来把无量纲态数 $\Omega = e^{S/k_B}$ 转为态密度）：

$$\Delta A_n^2 = \sum_{m \neq n} e^{-2\gamma S(\bar{E})/k_B}\lvert f_A(\bar{E}, \omega)\rvert^2 \lvert R_{mn}\rvert^2 \simeq \int_{-\infty}^{\infty} \frac{\hbar\,\mathrm{d}\omega}{\Delta_0}\, e^{[S(E_n + \hbar\omega) - 2\gamma S(E_n + \hbar\omega/2)]/k_B}\lvert f_A(E_n + \hbar\omega/2, \omega)\rvert^2,$$

这里已用伪随机变量的均值 $\overline{\lvert R_{mn}\rvert^2} = 1$ 做局域平滑。展开熵 $S(E_n + \hbar\omega) \simeq S(E_n) + \frac{\hbar\omega}{T}$ 与 $S(E_n + \hbar\omega/2) \simeq S(E_n) + \frac{\hbar\omega}{2T}$，指数部分变为

$$\frac{(1 - 2\gamma)S(E_n)}{k_B} + (1 - \gamma)\beta\hbar\omega.$$

因 $S(E_n) \propto N k_B$ 是广延量，而局域物理算符 $\hat{A}$（如单个格点自旋 $\hat{\sigma}_i^z$）的本征态方差 $\Delta A_n^2$ 在热力学极限下必然是有限非零的 $O(1)$ 常数：
- 若 $\gamma \lt \frac{1}{2}$，则 $\Delta A_n^2 \propto e^{(1-2\gamma)S/k_B} \to \infty$，违背算符有界性；
- 若 $\gamma \gt \frac{1}{2}$，则 $\Delta A_n^2 \propto e^{-(2\gamma - 1)S/k_B} \to 0$，意味着本征态中不再有任何局域量子/热涨落，与热平衡矛盾。

因此，**唯一物理自洽的指数是 $\gamma = \frac{1}{2}$**，此时广延项 $S(E_n)$ 精准抵消，给出有限的热力学涨落积分 $\Delta A_n^2 \simeq \int \frac{\hbar\,\mathrm{d}\omega}{\Delta_0}\,e^{\beta\hbar\omega/2}\lvert f_A(E_n, \omega)\rvert^2$。

</details>

**4.** 运用 ETH 拟设，证明**单个能量本征态**就已经自动满足量子统计力学的细致平衡 / KMS 关系（量子涨落–耗散定理的核心）。具体步骤：对满足 ETH 的局域厄米算符 $\hat{A}$，定义本征态 $\lvert E_n\rangle$ 中的连通时间关联函数及其 Fourier 谱函数：

$$C_n(t) \equiv \langle E_n \lvert \hat{A}(t)\hat{A}(0) \rvert E_n \rangle - \langle E_n \lvert \hat{A} \rvert E_n \rangle^2, \qquad \tilde{C}_n(\omega) \equiv \int_{-\infty}^{\infty} e^{\mathrm{i}\omega t}\,C_n(t)\,\mathrm{d}t,$$

其中 $\hat{A}(t) = e^{\mathrm{i}\hat{H}t/\hbar}\hat{A}e^{-\mathrm{i}\hat{H}t/\hbar}$。证明在热力学极限下（$\hbar\lvert\omega\rvert \ll E_n$），有

$$\frac{\tilde{C}_n(\omega)}{\tilde{C}_n(-\omega)} = e^{\beta\hbar\omega}, \qquad \beta \equiv \frac{1}{k_B T} = \frac{1}{k_B}\left.\frac{\partial S}{\partial E}\right|_{E_n},$$

并核对这与正则热平衡态 $\hat{\rho}_\beta = e^{-\beta\hat{H}}/Z$ 给出的结果完全一致。

<details markdown="1"><summary>点击显示答案</summary>

1. **在能量本征基下展开谱函数**：插入完备基 $\sum_m \lvert E_m\rangle\langle E_m\rvert = \hat{I}$：

$$C_n(t) = \sum_{m \neq n} \langle E_n \lvert e^{\mathrm{i}\hat{H}t/\hbar}\hat{A}e^{-\mathrm{i}\hat{H}t/\hbar}\rvert E_m\rangle\langle E_m\lvert\hat{A}\rvert E_n\rangle = \sum_{m \neq n} e^{\mathrm{i}(E_n - E_m)t/\hbar}\,\lvert A_{nm}\rvert^2.$$

做 Fourier 变换，利用 $\int_{-\infty}^{\infty} e^{\mathrm{i}(\omega + (E_n - E_m)/\hbar)t}\,\mathrm{d}t = 2\pi\hbar\,\delta(E_n - E_m + \hbar\omega)$：

$$\tilde{C}_n(\omega) = 2\pi\hbar \sum_{m \neq n} \delta(E_n - E_m + \hbar\omega)\,\lvert A_{nm}\rvert^2.$$

2. **代入 ETH 拟设并化为能量积分**：在 $\delta$ 函数约束下，$E_m = E_n + \hbar\omega$，平均能量 $\bar{E}_+ \equiv \frac{E_n + E_m}{2} = E_n + \frac{\hbar\omega}{2}$。将对 $m$ 的离散求和在粗粒化频率窗口内替换为态密度 $g(E_m) = \frac{1}{\Delta_0} e^{S(E_m)/k_B}$ 的积分，并用 $\overline{\lvert R_{nm}\rvert^2} = 1$：

$$\tilde{C}_n(\omega) = \frac{2\pi\hbar}{\Delta_0}\,e^{[S(E_n + \hbar\omega) - S(E_n + \hbar\omega/2)]/k_B}\,\bigl\lvert f_A\bigl(E_n + \tfrac{\hbar\omega}{2}, -\omega\bigr)\bigr\rvert^2.$$

（注意此处 $A_{nm}$ 的频率变元为 $(E_n - E_m)/\hbar = -\omega$。）由于 $\hbar\lvert\omega\rvert \sim O(1)$ 远小于广延能量 $E_n \sim O(N)$，对平滑函数 $S(E)$ 做一阶 Taylor 展开：

$$S(E_n + \hbar\omega) - S\!\left(E_n + \frac{\hbar\omega}{2}\right) = \left.\frac{\partial S}{\partial E}\right|_{E_n}\cdot \frac{\hbar\omega}{2} + O(N^{-1}) = \frac{k_B \beta\hbar\omega}{2} + O(N^{-1}),$$

且平滑包络满足 $f_A(E_n + \hbar\omega/2, -\omega) = f_A(E_n, -\omega) + O(N^{-1})$。于是

$$\tilde{C}_n(\omega) = \frac{2\pi\hbar}{\Delta_0}\,e^{+\beta\hbar\omega/2}\,\bigl\lvert f_A(E_n, -\omega)\bigr\rvert^2.$$

3. **比较 $\omega$ 与 $-\omega$**：将 $\omega$ 换为 $-\omega$，此时 $E_m = E_n - \hbar\omega$，熵差变为 $S(E_n - \hbar\omega) - S(E_n - \hbar\omega/2) \simeq -\frac{1}{2}k_B\beta\hbar\omega$，故

$$\tilde{C}_n(-\omega) = \frac{2\pi\hbar}{\Delta_0}\,e^{-\beta\hbar\omega/2}\,\bigl\lvert f_A(E_n, \omega)\bigr\rvert^2.$$

因为 $\hat{A}$ 是厄米算符，$A_{nm} = A_{mn}^*$，故 $f_A(E_n, -\omega) = f_A^*(E_n, \omega)$，从而 $\lvert f_A(E_n, -\omega)\rvert^2 = \lvert f_A(E_n, \omega)\rvert^2$。两式相除即得精确的量子细致平衡（KMS）关系：

$$\frac{\tilde{C}_n(\omega)}{\tilde{C}_n(-\omega)} = \frac{e^{+\beta\hbar\omega/2}}{e^{-\beta\hbar\omega/2}} = e^{\beta\hbar\omega}.$$

4. **与正则系综核对**：对正则态 $\hat{\rho}_\beta = e^{-\beta\hat{H}}/Z$，

$$\tilde{C}_\beta(\omega) = \frac{2\pi\hbar}{Z}\sum_{n,m} e^{-\beta E_n}\,\delta(E_n - E_m + \hbar\omega)\,\lvert A_{nm}\rvert^2\quad (\text{含}\ m\neq n\ \text{连通部分}).$$

计算 $\tilde{C}_\beta(-\omega)$ 并交换哑指标 $n \leftrightarrow m$，利用 $\delta(E_m - E_n - \hbar\omega)$ 给出 $E_m = E_n + \hbar\omega$ 及 $\lvert A_{mn}\rvert^2 = \lvert A_{nm}\rvert^2$：

$$\tilde{C}_\beta(-\omega) = \frac{2\pi\hbar}{Z}\sum_{n,m} e^{-\beta E_m}\,\delta(E_m - E_n - \hbar\omega)\,\lvert A_{mn}\rvert^2 = e^{-\beta\hbar\omega}\,\tilde{C}_\beta(\omega),$$

即 $\tilde{C}_\beta(\omega)/\tilde{C}_\beta(-\omega) = e^{\beta\hbar\omega}$，与单个 ETH 本征态的结果分毫不差！这表明量子涨落–耗散定理（响应函数虚部与对称化关联谱之比 $\propto \tanh(\beta\hbar\omega/2)$）在单个孤立混沌本征态上便已成立。

</details>

**5.** 考虑一维周期边界上 $L$ 个格点（$L$ 为偶数）的无相互作用无自旋费米子紧束缚链（最简单的量子可积系统）：

$$\hat{H} = -J\sum_{j=1}^L \bigl(\hat{c}_j^\dagger \hat{c}_{j+1} + \hat{c}_{j+1}^\dagger \hat{c}_j\bigr) = \sum_k \varepsilon_k \hat{n}_k, \qquad \varepsilon_k = -2J\cos k,$$

其中 $\hat{c}_k = \frac{1}{\sqrt{L}}\sum_{j=1}^L e^{-\mathrm{i}kj}\hat{c}_j$，$\hat{n}_k = \hat{c}_k^\dagger \hat{c}_k$，$k = \frac{2\pi m}{L}$（$m = 0, 1, \dots, L-1$），$J \gt 0$。设系统在 $t=0$ 制备于**二聚体直积纯态**：

$$\lvert\psi(0)\rangle = \prod_{r=1}^{L/2}\frac{\hat{c}_{2r-1}^\dagger + \hat{c}_{2r}^\dagger}{\sqrt{2}}\lvert 0\rangle$$

（每对相邻格点 $(2r-1, 2r)$ 构成一个成键态）。(a) 计算初始总粒子数 $\langle\hat{N}\rangle_0$、初始总能量 $\langle\hat{H}\rangle_0$ 以及所有守恒动量模的占据数 $\langle\hat{n}_k\rangle_0$；(b) 求与之匹配总能量和总粒子数的普通巨正则 Gibbs 态的化学势 $\mu$ 与逆温度 $\beta$ 满足的方程，并证明 $\beta$ 必为有限正值；(c) 写出描述该系统长时弛豫态的广义 Gibbs 系综 $\hat{\rho}_{\mathrm{GGE}} = Z_{\mathrm{GGE}}^{-1}\exp\bigl(-\sum_k \lambda_k \hat{n}_k\bigr)$，显式求出所有 Lagrange 乘子 $\lambda_k$，并证明系统在任意时刻都无法热化到上述 Gibbs 态。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 初态粒子数、能量与守恒模占据数**：在每个二聚体 $r$ 内，单费米子处于 $\frac{1}{\sqrt{2}}(\lvert 1, 0\rangle + \lvert 0, 1\rangle)$，故实空间两点关联函数仅在同二聚体内非零：

$$\langle\hat{c}_{2r-1}^\dagger\hat{c}_{2r-1}\rangle_0 = \langle\hat{c}_{2r}^\dagger\hat{c}_{2r}\rangle_0 = \frac{1}{2}, \qquad \langle\hat{c}_{2r-1}^\dagger\hat{c}_{2r}\rangle_0 = \langle\hat{c}_{2r}^\dagger\hat{c}_{2r-1}\rangle_0 = \frac{1}{2},$$

其余所有跨二聚体关联 $\langle\hat{c}_j^\dagger\hat{c}_l\rangle_0 = 0$。由此直接算得总粒子数与总能量：

$$\langle\hat{N}\rangle_0 = \frac{L}{2}, \qquad \langle\hat{H}\rangle_0 = -J\sum_{r=1}^{L/2}\bigl(\langle\hat{c}_{2r-1}^\dagger\hat{c}_{2r}\rangle_0 + \langle\hat{c}_{2r}^\dagger\hat{c}_{2r-1}\rangle_0\bigr) = -J\cdot\frac{L}{2}\cdot\left(\frac{1}{2} + \frac{1}{2}\right) = -\frac{JL}{2}.$$

计算每个动量模的守恒占据数 $\langle\hat{n}_k\rangle_0 = \frac{1}{L}\sum_{j,l=1}^L e^{\mathrm{i}k(j-l)}\langle\hat{c}_j^\dagger\hat{c}_l\rangle_0$：

$$\langle\hat{n}_k\rangle_0 = \frac{1}{L}\sum_{r=1}^{L/2}\left(\frac{1}{2} + \frac{1}{2} + \frac{1}{2}e^{-\mathrm{i}k} + \frac{1}{2}e^{\mathrm{i}k}\right) = \frac{1 + \cos k}{2}.$$

（核验：$\sum_k \varepsilon_k \langle\hat{n}_k\rangle_0 = \sum_k (-2J\cos k)\frac{1+\cos k}{2} = -J\sum_k (\cos k + \cos^2 k) = -JL/2$，完全自洽！）

**(b) 对应巨正则 Gibbs 态的 $\mu$ 与 $\beta$**：在巨正则态下，$\langle\hat{n}_k\rangle_{\mathrm{Gibbs}} = \bigl[e^{\beta(\varepsilon_k - \mu)} + 1\bigr]^{-1}$。由于能带 $\varepsilon_k = -2J\cos k$ 关于零能量严格粒子–空穴对称（$\varepsilon_{k+\pi} = -\varepsilon_k$），半满填充 $\frac{1}{L}\sum_k \langle\hat{n}_k\rangle_{\mathrm{Gibbs}} = \frac{1}{2}$ 唯一确定化学势 $\mu = 0$，于是

$$\langle\hat{n}_k\rangle_{\mathrm{Gibbs}} = \frac{1}{e^{-2\beta J\cos k} + 1} = \frac{1 + \tanh(\beta J\cos k)}{2}.$$

在 $L \to \infty$ 极限下，平均单格点能量匹配条件为

$$u(\beta) \equiv \frac{1}{L}\langle\hat{H}\rangle_{\mathrm{Gibbs}} = -J\int_0^{2\pi}\frac{\mathrm{d}k}{2\pi}\,\cos k\,\tanh(\beta J\cos k) = -\frac{J}{2}.$$

考察函数 $u(\beta)$ 在 $\beta \in [0, \infty)$ 上的性质：$u(0) = 0$；对 $\beta \gt 0$，求导得 $u'(\beta) = -J^2\int_0^{2\pi}\frac{\mathrm{d}k}{2\pi}\cos^2 k\,\mathrm{sech}^2(\beta J\cos k) \lt 0$，严格单调递减；而当 $\beta \to +\infty$ 时，$\tanh(\beta J\cos k) \to \mathrm{sgn}(\cos k)$，故

$$\lim_{\beta\to+\infty} u(\beta) = -J\int_0^{2\pi}\frac{\mathrm{d}k}{2\pi}\lvert\cos k\rvert = -\frac{2J}{\pi} \approx -0.6366\,J \lt -\frac{J}{2} \lt 0.$$

由连续函数的介值定理与严格单调性，存在唯一的**有限正逆温度** $\beta \in (0, \infty)$（数值解 $\beta J \approx 1.36$）匹配初始能量。

**(c) 广义 Gibbs 系综与热化失效证明**：由于所有 $\hat{n}_k$ 均与 $\hat{H}$ 对易，初态的占据数在幺正演化下严格守恒：$\langle\hat{n}_k(t)\rangle \equiv \langle\hat{n}_k\rangle_0 = \frac{1+\cos k}{2}$。在由守恒荷 $\{\hat{n}_k\}$ 构造的 GGE 中，各动量模独立，配分函数因子化为 $Z_{\mathrm{GGE}} = \prod_k (1 + e^{-\lambda_k})$，故

$$\langle\hat{n}_k\rangle_{\mathrm{GGE}} = \frac{1}{e^{\lambda_k} + 1} = \frac{1 + \cos k}{2}.$$

解出所有 Lagrange 乘子：

$$e^{\lambda_k} = \frac{1 - \cos k}{1 + \cos k} = \tan^2\frac{k}{2} \implies \lambda_k = 2\ln\left\lvert\tan\frac{k}{2}\right\rvert$$

（在边界点 $k=0$ 处 $\lambda_0 \to -\infty$ 表示严格满占，在 $k=\pi$ 处 $\lambda_\pi \to +\infty$ 表示严格空占）。

对比 Gibbs 态即可立判热化失效：因为 $\beta$ 是**有限正数**，Gibbs 态在所有动量处严格满足 $0 \lt \langle\hat{n}_k\rangle_{\mathrm{Gibbs}} \lt 1$（例如 $\langle\hat{n}_\pi\rangle_{\mathrm{Gibbs}} = (e^{2\beta J} + 1)^{-1} \gt 0$，$\langle\hat{n}_0\rangle_{\mathrm{Gibbs}} = (e^{-2\beta J} + 1)^{-1} \lt 1$），而演化态在任意时刻都死守 $\langle\hat{n}_\pi(t)\rangle = 0$ 与 $\langle\hat{n}_0(t)\rangle = 1$；更一般地，$\frac{1+\cos k}{2}$ 与 $\frac{1+\tanh(\beta J\cos k)}{2}$ 的函数形式截然不同。因此该可积系统在任意长时间后都永不弛豫到热平衡 Gibbs 态，而只能被包含无穷多个 Lagrange 乘子的 GGE 完整描述。

</details>

## 参考

- **Pathria & Beale**, *Statistical Mechanics* (4th ed., Academic Press, 2021): Ch. 2 (2.1–2.2 节，Liouville 定理、各态历经假说与微正则系综基础)。
- **J. L. Lebowitz**, *Statistical Mechanics: A Selective Review of Two Central Issues*, Rev. Mod. Phys. **71**, S346 (1999)（经典典型性、Boltzmann 视角与各态历经局限的权威综述）。
- **L. D'Alessio, Y. Kafri, A. Polkovnikov, and M. Rigol**, *From Quantum Chaos and Eigenstate Thermalization to Statistical Mechanics and Thermodynamics*, Adv. Phys. **65**, 239 (2016)（ETH、随机矩阵理论、GGE 与量子热化的现代标准综述）。
- **R. Nandkishore and D. A. Huse**, *Many-Body Localization and Thermalization in Quantum Statistical Mechanics*, Annu. Rev. Condens. Matter Phys. **6**, 15 (2015)（多体局域化、l-bits 与 ETH 破缺的经典综述）。
- **M. Rigol, V. Dunjko, and M. Olshanii**, *Thermalization and Its Mechanism for Generic Isolated Quantum Systems*, Nature **452**, 854 (2008)（ETH 数值验证与对角系综的里程碑论文）。
- **本仓库上下游笔记**：[第 7 章：微正则系综](07-microcanonical-ensemble.md)、[第 11 章：量子系综与密度矩阵](11-quantum-ensembles-density-matrix.md)、[理论力学第 14 章：混沌与 KAM 定理](../../classical-mechanics/docs/14-chaos-and-kam.md)、[量子力学第 10 篇：线性响应与 Kubo 公式](../../quantum-mechanics/docs/10-linear-response-kubo.md)、[凝聚态第 10 章：量子输运](../../condensed-matter/docs/10-quantum-transport.md)。
