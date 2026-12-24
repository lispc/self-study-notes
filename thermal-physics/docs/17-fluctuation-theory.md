# 涨落理论：Einstein 涨落公式、高斯涨落与响应函数

> 路线图位置：第 3 部分（公理化与基础问题）· 第 17 章
> 前置知识：[第 4 章](04-thermodynamic-potentials-maxwell.md)（热力学势、Maxwell 关系与响应函数）、[第 8 章](08-canonical-ensemble.md)（正则系综与能量涨落）、[第 10 章](10-grand-canonical-ensemble.md)（巨正则系综与粒子数涨落）、第 16 章（公理化热力学：熵的凹性、Legendre 变换与热力学稳定性）。
> 学习目标：建立"平衡态即围绕极大熵态的微观涨落"的物理图像；通过反演 Boltzmann 熵公式导出 Einstein 涨落公式与环境中的最小功表达式 $R_{\min} = \Delta U - T_0\Delta S + P_0\Delta V$；掌握二阶展开与一般多元高斯涨落理论（$\langle x_i x_j\rangle = (A^{-1})_{ij}$）；通过选取 $(T, V)$ 与 $(S, P)$ 两组正交独立变量完整推导出所有热力学量的涨落与交叉关联，建立系统的"涨落 ↔ 响应函数"对照表；引入密度关联函数 $G(\mathbf{r})$、静态结构因子 $S(\mathbf{k})$ 与压缩率求和规则 $S(\mathbf{0}) = n k_B T\kappa_T$，理解临界点处长程关联与临界乳光的物理机制。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**热力学平衡态从来不是相空间中静止不动的死点，而是围绕总熵极大态永不停息的微观概率分布：将 Boltzmann 原理反演为 Einstein 涨落公式 $P \propto \exp(\Delta S_{\mathrm{tot}}/k_B) = \exp(-R_{\min}/(k_B T))$，热力学第二定律（熵的凹性）便直接化作高斯涨落的曲率矩阵，使所有平衡涨落的方差与协方差都被宏观响应函数严格锁定；而当系统逼近临界点、压缩率 $\kappa_T \to \infty$ 时，高斯曲率坍塌、关联长度发散，微观涨落突破 $1/\sqrt{N}$ 的牢笼跃升为肉眼可见的临界乳光。**

## 2. 平衡态的涨落图像与 Einstein 涨落公式

### 2.1 从静止平衡点到动态微观涨落

在第一部分的现象热力学与第 16 章的公理化重构中，平衡态被刻画为热力学态空间中的一个确定点——孤立系总熵 $S_{\mathrm{tot}}$ 取极大值的唯一状态。然而第二部分的微观统计已经告诉我们，宏观量只是微观自由度在相空间或 Hilbert 空间上的统计平均：粒子不断碰撞、能量与动量在各子区域间持续交换，因此任何一个宏观可观测量 $X$ 都在其平衡值 $X_0$ 附近作永不停息的随机抖动，即**热力学涨落**（thermodynamic fluctuation），记偏离为 $\Delta X \equiv X - X_0$。

对常规宏观物体，相对涨落通常以 $1/\sqrt{N} \sim 10^{-11}$ 的量级趋于零，因此日常尺度下平衡态显得"纹丝不动"。但涨落绝非无足轻重的微扰细节：第一，它决定了精密测量（电阻热噪声、引力波干涉仪镜面热振动）不可逾越的物理底噪；第二，它通过"涨落 ↔ 响应"关系把微观自发抖动与宏观外场响应焊死在一起；第三，在介观尺度与相变临界点附近，涨落甚至成为主导物理行为的主角。

### 2.2 Boltzmann 原理的反演：Einstein 涨落公式

[第 8 章](08-canonical-ensemble.md)与[第 10 章](10-grand-canonical-ensemble.md)曾在正则与巨正则系综里分别算出过能量涨落 $\langle(\Delta E)^2\rangle = k_B T^2 C_V$ 与粒子数涨落 $\langle(\Delta N)^2\rangle = \langle N\rangle n k_B T\kappa_T$。1910 年，Einstein 提出了一个远比逐个系综求导更普适、也更直击本质的**准热力学涨落理论**：无需知道系统的微观哈密顿量，只要知道宏观热力学熵函数 $S_{\mathrm{tot}}(X)$，就能直接读出涨落的概率分布。

考虑一个孤立宏观系统，设 $X$ 是一组宏观可观测量（如某子区域的能量、体积或粒子数），其平衡值为 $X_0$。根据微正则等概率原理，孤立系落在由 $X$ 标定的粗粒化宏观态的概率密度 $P(X)$ 正比于该宏观态对应的微观态数 $W(X)$。另一方面，Boltzmann 熵关系（[第 7 章](07-microcanonical-ensemble.md)）把微观态数与宏观熵联系为 $S_{\mathrm{tot}}(X) = k_B \ln W(X)$。将此式直接反演为 $W(X) = \exp[S_{\mathrm{tot}}(X)/k_B]$，立得 **Einstein 涨落公式**：

$$\boxed{\;P(\Delta X) = C \exp\!\left(\frac{\Delta S_{\mathrm{tot}}(\Delta X)}{k_B}\right), \qquad \Delta S_{\mathrm{tot}} \equiv S_{\mathrm{tot}}(X_0 + \Delta X) - S_{\mathrm{tot}}(X_0)\;}$$

其中 $C$ 是归一化常数。这一公式把第 16 章的熵极大原理翻译成了概率语言：平衡态对应 $\Delta S_{\mathrm{tot}} = 0$；任何偏离平衡态的涨落都满足 $\Delta S_{\mathrm{tot}} \lt 0$，因此被指数因子 $\exp(\Delta S_{\mathrm{tot}}/k_B)$ 压制。值得注意的是，Boltzmann 常数 $k_B$ 在此扮演了**涨落幅度的普适标尺**——若假想 $k_B \to 0$（同时保持宏观热力学量固定），所有涨落都会彻底冻结，热力学将退化为严格无噪的确定性理论。

### 2.3 浸在环境中的子系统与最小功

实际物理问题中最常见的是如下情形：一个宏观上足够小（以便其涨落对环境反作用可忽略）、但微观上仍包含大量粒子（以便定义局域热力学量 $U, S, V$）的**子系统** $A$，浸没在一个庞大的平衡**环境（热源兼压源）** $B$ 之中，环境具有恒定温度 $T_0$ 与压强 $P_0$。把复合系统 $A + B$ 视为孤立系，并先固定子系统 $A$ 所含粒子数 $N$ 不变（想象用一层柔软、导热但不可渗透的薄膜包裹住这 $N$ 个粒子，使其能量 $U$ 与体积 $V$ 可以自由涨落）。

由于 $A + B$ 孤立，能量与体积守恒要求环境的改变量满足 $\Delta U_B = -\Delta U$、$\Delta V_B = -\Delta V$。因为环境 $B$ 极为庞大（$N_B \gg N$），其强度量 $T_0, P_0$ 在子系统发生涨落时严格不变，环境熵的改变只需精确到一阶微分：

$$\Delta S_B = \frac{1}{T_0}\Delta U_B + \frac{P_0}{T_0}\Delta V_B = -\frac{\Delta U + P_0 \Delta V}{T_0}.$$

而子系统 $A$ 自身规模有限，其熵变 $\Delta S$ 必须保留到高阶（不可仅作一阶线性近似）。于是复合系统的总熵变为

$$\Delta S_{\mathrm{tot}} = \Delta S + \Delta S_B = \Delta S - \frac{\Delta U + P_0 \Delta V}{T_0} = -\frac{\Delta U - T_0 \Delta S + P_0 \Delta V}{T_0}.$$

分子中的组合具有鲜明的热力学含义：若由外界机械装置对复合系做功，将子系统从平衡态可逆地推至偏离态 $(\Delta U, \Delta S, \Delta V)$，由第一与第二定律可知外界至少需要付出的**最小功**（minimum work，又称可用能或火用增量）正是

$$\boxed{\;R_{\min} \equiv \Delta U - T_0 \Delta S + P_0 \Delta V\;}$$

检验：对 $A + B$ 整体，$\delta W_{\mathrm{ext}} = \mathrm{d}U + \mathrm{d}U_B = \mathrm{d}U + T_0 \mathrm{d}S_B - P_0 \mathrm{d}V_B = \mathrm{d}(U - T_0 S + P_0 V) + T_0 \mathrm{d}S_{\mathrm{tot}} \ge \mathrm{d}(U - T_0 S + P_0 V)$，等号在可逆过程（$\mathrm{d}S_{\mathrm{tot}} = 0$）时取到。将 $\Delta S_{\mathrm{tot}} = -R_{\min}/T_0$ 代回 Einstein 涨落公式，便得到浸在环境中的子系统的核心涨落分布：

$$\boxed{\;P \propto \exp\!\left(-\frac{R_{\min}}{k_B T_0}\right) = \exp\!\left(-\frac{\Delta U - T_0 \Delta S + P_0 \Delta V}{k_B T_0}\right)\;}$$

该式自动统一了不同外部约束下的自由能极小原理（[第 4 章](04-thermodynamic-potentials-maxwell.md)）：
- 若涨落发生在**等温等容**条件下（$T = T_0, \Delta V = 0$），则 $R_{\min} = \Delta(U - T_0 S) = \Delta F$（Helmholtz 自由能增量），$P \propto e^{-\Delta F/(k_B T_0)}$；
- 若涨落发生在**等温等压**条件下（$T = T_0, P = P_0$，例如化学反应进度或相变序参量涨落），则 $R_{\min} = \Delta(U - T_0 S + P_0 V) = \Delta G$（Gibbs 自由能增量），$P \propto e^{-\Delta G/(k_B T_0)}$；
- 若允许子系统与化学势为 $\mu_0$ 的大粒子库交换粒子（固定体积 $V$），只需加入 $-\mu_0 \Delta N$ 项，$R_{\min} = \Delta U - T_0 \Delta S - \mu_0 \Delta N$，等温时即退化为巨势增量 $\Delta\Phi_G$。

## 3. 二阶展开与一般多元高斯涨落理论

### 3.1 最小功的二阶展开与热力学稳定性

远离相变临界点时，宏观子系统的涨落极其微小，可把子系统内能 $U(S, V)$ 在平衡点 $(S_0, V_0)$ 处作 Taylor 展开并保留至二阶项（粒子数 $N$ 固定）：

$$\Delta U = \left(\frac{\partial U}{\partial S}\right)_V \Delta S + \left(\frac{\partial U}{\partial V}\right)_S \Delta V + \frac{1}{2}\left[\left(\frac{\partial^2 U}{\partial S^2}\right)_V (\Delta S)^2 + 2\frac{\partial^2 U}{\partial S\,\partial V}\Delta S\,\Delta V + \left(\frac{\partial^2 U}{\partial V^2}\right)_S (\Delta V)^2\right] + \mathcal{O}(\Delta^3).$$

在平衡点上，子系统的温度与压强与环境相等：$(\partial U/\partial S)_V = T_0$、$(\partial U/\partial V)_S = -P_0$。代入 $R_{\min} = \Delta U - T_0 \Delta S + P_0 \Delta V$，两个一阶线性项精确抵消！再注意到温度与压强的一阶涨落满足

$$\Delta T = \left(\frac{\partial^2 U}{\partial S^2}\right)_V \Delta S + \frac{\partial^2 U}{\partial V\,\partial S}\Delta V, \qquad -\Delta P = \frac{\partial^2 U}{\partial S\,\partial V}\Delta S + \left(\frac{\partial^2 U}{\partial V^2}\right)_S \Delta V,$$

于是 $U$ 的二阶微分恰好收拢成一个极为对称的双线性形式：

$$\boxed{\;R_{\min} \approx \frac{1}{2}\left(\Delta T\,\Delta S - \Delta P\,\Delta V\right)\;}$$

代回 Einstein 公式（在指数分母中，将 $T_0$ 记为平衡温度 $T$ 在二阶精度下完全等价），即得**热力学高斯涨落分布的基本形式**：

$$\boxed{\;P \propto \exp\!\left(-\frac{\Delta T\,\Delta S - \Delta P\,\Delta V}{2 k_B T}\right)\;}$$

这里再次凸显了与第 16 章热力学稳定性的血肉联系：分布函数能够归一化，要求对任何非零涨落恒有 $R_{\min} \gt 0$，即内能 $U(S, V)$ 的二阶导数（Hessian）矩阵严格正定。下文将立刻看到，这一正定性条件等价于 $C_V \gt 0$ 且 $\kappa_T \gt 0$。一旦某项二阶曲率趋于零（如临界点处 $\kappa_T^{-1} \to 0$），高斯分布变得无限宽平，必须保留三阶、四阶项，高斯涨落理论失效。

### 3.2 一般多元高斯分布与协方差定理

为了系统处理多个耦合涨落变量，将上述二阶近似抽象为一般数学结构。设 $\mathbf{x} = (x_1, x_2, \dots, x_n)^\mathsf{T}$ 是一组以平衡态为零点（$\langle x_i\rangle = 0$）的独立涨落变量，总熵变展开至二阶写作

$$\frac{\Delta S_{\mathrm{tot}}}{k_B} \approx -\frac{1}{2}\sum_{i,j=1}^n A_{ij} x_i x_j = -\frac{1}{2}\mathbf{x}^\mathsf{T} A \mathbf{x},$$

其中 $A = (A_{ij})$ 是实对称正定矩阵（$A^\mathsf{T} = A$ 且本征值全为正）。由多元高斯积分公式，归一化概率密度为

$$P(\mathbf{x}) = \sqrt{\frac{\det A}{(2\pi)^n}}\exp\!\left(-\frac{1}{2}\sum_{i,j=1}^n A_{ij} x_i x_j\right).$$

我们来直接导出核心的**协方差定理**。定义与涨落变量 $x_i$ 共轭的**广义热力学恢复力**（generalized thermodynamic force）：

$$X_i \equiv -\frac{\partial \Delta S_{\mathrm{tot}}}{\partial x_i} = k_B \sum_{j=1}^n A_{ij} x_j.$$

由于 $\frac{\partial P}{\partial x_k} = -\left(\sum_l A_{kl} x_l\right) P(\mathbf{x}) = -\frac{X_k}{k_B} P(\mathbf{x})$，两边同乘 $x_i$ 并在全空间 $\mathbb{R}^n$ 上分部积分（因 $A$ 正定，边界项指数衰减至零）：

$$\frac{1}{k_B}\langle x_i X_k\rangle = -\int_{\mathbb{R}^n} x_i \frac{\partial P}{\partial x_k}\,\mathrm{d}^n x = \int_{\mathbb{R}^n} \frac{\partial x_i}{\partial x_k} P(\mathbf{x})\,\mathrm{d}^n x = \delta_{ik}.$$

由此立得多元高斯涨落的三条基本恒等式：

$$\boxed{\;\langle x_i X_k\rangle = k_B \delta_{ik}, \qquad \langle x_i x_j\rangle = (A^{-1})_{ij}, \qquad \langle X_i X_j\rangle = k_B^2 A_{ij}\;}$$

推导验证：将 $X_k = k_B \sum_l A_{kl} x_l$ 代入第一式得 $\sum_l A_{kl}\langle x_i x_l\rangle = \delta_{ik}$，左乘逆矩阵 $A^{-1}$ 即得第二式 $\langle x_i x_j\rangle = (A^{-1})_{ij}$；进而 $\langle X_i X_j\rangle = k_B^2 \sum_{l,m} A_{il} A_{jm} (A^{-1})_{lm} = k_B^2 A_{ij}$ 即得第三式。

**两点重要推论**：
1. **对角化即统计独立**：当且仅当矩阵 $A$ 为对角阵（无交叉项 $x_i x_j$）时，不同涨落变量互不相关（$\langle x_i x_j\rangle = 0,\; i \neq j$），且各自方差直接等于对角元的倒数 $\langle x_i^2\rangle = 1/A_{ii}$；若 $A$ 含非对角项，则 $(A^{-1})_{ii} \neq 1/A_{ii}$，切不可直接取对角元倒数！
2. **广义能均分**：计算最小功（或熵损）的平均值，得 $\langle -\Delta S_{\mathrm{tot}}\rangle = \frac{1}{2} k_B \sum_{i,j} A_{ij} \langle x_i x_j\rangle = \frac{1}{2} k_B \operatorname{Tr}(A A^{-1}) = \frac{n}{2} k_B$，等价于 $\langle R_{\min}\rangle = \frac{n}{2} k_B T$——每个独立的二次涨落模式平均分得 $\frac{1}{2} k_B T$ 的热能。

## 4. 独立涨落变量对的实战推导与涨落–响应对照

对粒子数 $N$ 固定的简单可压缩子系统，热力学独立变量恰好只有 2 个（$n = 2$）。四元变量 $(T, V, S, P)$ 中任意两个均可作为自变量，将其余两个表为它们的线性函数代入 $R_{\min} = \frac{1}{2}(\Delta T\,\Delta S - \Delta P\,\Delta V)$。妙处在于：利用[第 4 章](04-thermodynamic-potentials-maxwell.md)的 Maxwell 关系，恰好有**两组自然变量对能让交叉项严格抵消**，使 $A$ 矩阵直接对角化！

### 4.1 选 $(T, V)$ 为独立变量：温度与体积涨落

将 $\Delta S$ 与 $\Delta P$ 用 $(\Delta T, \Delta V)$ 展开：

$$\Delta S = \left(\frac{\partial S}{\partial T}\right)_V \Delta T + \left(\frac{\partial S}{\partial V}\right)_T \Delta V = \frac{C_V}{T}\Delta T + \left(\frac{\partial P}{\partial T}\right)_V \Delta V,$$

$$\Delta P = \left(\frac{\partial P}{\partial T}\right)_V \Delta T + \left(\frac{\partial P}{\partial V}\right)_T \Delta V,$$

其中第一步用到了定容热容 $C_V \equiv T(\partial S/\partial T)_V$ 以及 Helmholtz 自由能给出的 Maxwell 关系 $(\partial S/\partial V)_T = (\partial P/\partial T)_V$。代入 $\Delta T\,\Delta S - \Delta P\,\Delta V$：

$$\Delta T\,\Delta S - \Delta P\,\Delta V = \frac{C_V}{T}(\Delta T)^2 + \left(\frac{\partial P}{\partial T}\right)_V \Delta T\,\Delta V - \left(\frac{\partial P}{\partial T}\right)_V \Delta T\,\Delta V - \left(\frac{\partial P}{\partial V}\right)_T (\Delta V)^2.$$

交叉项 $\Delta T\,\Delta V$ 干净消去！再利用等温压缩率 $\kappa_T \equiv -\frac{1}{V}\left(\frac{\partial V}{\partial P}\right)_T$（即 $-(\partial P/\partial V)_T = \frac{1}{V\kappa_T}$），得到

$$R_{\min} = \frac{1}{2}\left[\frac{C_V}{T}(\Delta T)^2 + \frac{1}{V\kappa_T}(\Delta V)^2\right].$$

于是联合概率密度分解为两个独立高斯分布的乘积：

$$P(\Delta T, \Delta V) \propto \exp\!\left(-\frac{C_V}{2 k_B T^2}(\Delta T)^2\right)\exp\!\left(-\frac{1}{2 k_B T V \kappa_T}(\Delta V)^2\right).$$

立即读出 $(T, V)$ 涨落的方差与协方差：

$$\boxed{\;\langle(\Delta T)^2\rangle = \frac{k_B T^2}{C_V}, \qquad \langle(\Delta V)^2\rangle = k_B T V \kappa_T, \qquad \langle\Delta T\,\Delta V\rangle = 0\;}$$

**物理解读与概念辨析**：
- **标度律**：因 $C_V \propto N$、$V \propto N$、$\kappa_T \propto N^0$，相对涨落满足 $\frac{\sqrt{\langle(\Delta T)^2\rangle}}{T} = \sqrt{\frac{k_B}{C_V}} \propto \frac{1}{\sqrt{N}}$、$\frac{\sqrt{\langle(\Delta V)^2\rangle}}{V} = \sqrt{\frac{k_B T \kappa_T}{V}} \propto \frac{1}{\sqrt{N}}$。对经典单原子理想气体（$C_V = \frac{3}{2} N k_B$、$\kappa_T = 1/P = V/(N k_B T)$），分别给出 $\sqrt{\frac{2}{3N}}$ 与 $\frac{1}{\sqrt{N}}$。
- **何谓"温度涨落 $\Delta T$"？** 环境温度 $T_0$ 本身是恒定的参数，并不涨落；这里的 $\Delta T$ 是指子系统因与环境交换能量而引起的**局域平衡温度** $T(U, V)$ 的涨落。若固定体积（$\Delta V = 0$），则 $\Delta U = C_V \Delta T$，立刻导出 $\langle(\Delta U)^2\rangle_V = C_V^2 \langle(\Delta T)^2\rangle = k_B T^2 C_V$，与[第 8 章](08-canonical-ensemble.md)正则系综的能量涨落公式严丝合缝！
- **与粒子数涨落的等价性**：若改为固定子区域体积 $V$ 而允许粒子数 $N$ 涨落，由于均匀流体的局域数密度 $n = N/V$ 的相对涨落与划界方式无关（$\Delta n/n = \Delta N/\langle N\rangle = -\Delta V/V$），立得 $\frac{\langle(\Delta N)^2\rangle}{\langle N\rangle^2} = \frac{\langle(\Delta V)^2\rangle}{V^2} = \frac{k_B T\kappa_T}{V}$，即 $\langle(\Delta N)^2\rangle = \langle N\rangle n k_B T\kappa_T$，与[第 10 章](10-grand-canonical-ensemble.md)巨正则系综结果完全一致。

### 4.2 选 $(S, P)$ 为独立变量：熵与压强涨落

现在改选 $(S, P)$ 为独立变量，将 $\Delta T$ 与 $\Delta V$ 展开：

$$\Delta T = \left(\frac{\partial T}{\partial S}\right)_P \Delta S + \left(\frac{\partial T}{\partial P}\right)_S \Delta P = \frac{T}{C_P}\Delta S + \left(\frac{\partial V}{\partial S}\right)_P \Delta P,$$

$$\Delta V = \left(\frac{\partial V}{\partial S}\right)_P \Delta S + \left(\frac{\partial V}{\partial P}\right)_S \Delta P,$$

其中用到了定压热容 $C_P \equiv T(\partial S/\partial T)_P$ 以及焓 $H(S, P)$ 给出的 Maxwell 关系 $(\partial T/\partial P)_S = (\partial V/\partial S)_P$。代入 $\Delta T\,\Delta S - \Delta P\,\Delta V$：

$$\Delta T\,\Delta S - \Delta P\,\Delta V = \frac{T}{C_P}(\Delta S)^2 + \left(\frac{\partial V}{\partial S}\right)_P \Delta P\,\Delta S - \left(\frac{\partial V}{\partial S}\right)_P \Delta S\,\Delta P - \left(\frac{\partial V}{\partial P}\right)_S (\Delta P)^2.$$

交叉项 $\Delta S\,\Delta P$ 同样精确抵消！引入绝热（等熵）压缩率 $\kappa_S \equiv -\frac{1}{V}\left(\frac{\partial V}{\partial P}\right)_S$（即 $-(\partial V/\partial P)_S = V\kappa_S$），得到

$$R_{\min} = \frac{1}{2}\left[\frac{T}{C_P}(\Delta S)^2 + V\kappa_S (\Delta P)^2\right].$$

联合概率分布再次因式分解：

$$P(\Delta S, \Delta P) \propto \exp\!\left(-\frac{1}{2 k_B C_P}(\Delta S)^2\right)\exp\!\left(-\frac{V\kappa_S}{2 k_B T}(\Delta P)^2\right).$$

立即读出 $(S, P)$ 涨落的方差与协方差：

$$\boxed{\;\langle(\Delta S)^2\rangle = k_B C_P, \qquad \langle(\Delta P)^2\rangle = \frac{k_B T}{V\kappa_S}, \qquad \langle\Delta S\,\Delta P\rangle = 0\;}$$

留意一个极为精妙的对比：决定温度涨落的是**定容**热容 $C_V$，决定熵涨落的却是**定压**热容 $C_P$；决定体积涨落的是**等温**压缩率 $\kappa_T$，决定压强涨落的却是**绝热**压缩率 $\kappa_S$！而且注意广延量涨落与响应函数成**正比**（如 $\langle(\Delta V)^2\rangle \propto \kappa_T$、$\langle(\Delta S)^2\rangle \propto C_P$），强度量涨落与响应函数成**反比**（如 $\langle(\Delta T)^2\rangle \propto 1/C_V$、$\langle(\Delta P)^2\rangle \propto 1/\kappa_S$）——这保证了所有方差都具有正确的广延标度。

### 4.3 交叉关联与"涨落 ↔ 响应函数"全景对照表

有了两组正交基 $(T, V)$ 与 $(S, P)$，剩余四对非正交变量的交叉关联只需一行代数即可算出（引入等压热膨胀系数 $\alpha_P \equiv \frac{1}{V}(\partial V/\partial T)_P$，并利用 $(\partial P/\partial T)_V = \alpha_P/\kappa_T$ 与 $C_P \kappa_S = C_V \kappa_T$）：

- **$\langle\Delta T\,\Delta S\rangle$ 与 $\langle\Delta P\,\Delta V\rangle$**：在 $(T, V)$ 基下，由 $\Delta S = \frac{C_V}{T}\Delta T + (\partial P/\partial T)_V \Delta V$ 与 $\langle\Delta T\,\Delta V\rangle = 0$ 得
  $$\langle\Delta T\,\Delta S\rangle = \frac{C_V}{T}\langle(\Delta T)^2\rangle = k_B T, \qquad \langle\Delta P\,\Delta V\rangle = \left(\frac{\partial P}{\partial V}\right)_T \langle(\Delta V)^2\rangle = -k_B T.$$
  这两个协方差**完全普适**，与具体物态方程无关！代回即验证能均分：$\langle R_{\min}\rangle = \frac{1}{2}(\langle\Delta T\,\Delta S\rangle - \langle\Delta P\,\Delta V\rangle) = k_B T = 2 \times \frac{1}{2} k_B T$。
- **$\langle\Delta S\,\Delta V\rangle$**：在 $(T, V)$ 基下，
  $$\langle\Delta S\,\Delta V\rangle = \left(\frac{\partial S}{\partial V}\right)_T \langle(\Delta V)^2\rangle = \left(\frac{\partial P}{\partial T}\right)_V k_B T V \kappa_T = k_B T V \alpha_P = k_B T\left(\frac{\partial V}{\partial T}\right)_P.$$
- **$\langle\Delta T\,\Delta P\rangle$**：在 $(T, V)$ 基下，
  $$\langle\Delta T\,\Delta P\rangle = \left(\frac{\partial P}{\partial T}\right)_V \langle(\Delta T)^2\rangle = \frac{k_B T^2}{C_V}\left(\frac{\partial P}{\partial T}\right)_V = \frac{k_B T^2 \alpha_P}{C_V \kappa_T} = \frac{k_B T^2 \alpha_P}{C_P \kappa_S}.$$

将全部静态涨落与宏观响应函数的对应关系汇总如下：

| 涨落方差 / 协方差 | 显式表达式 | 对应宏观响应函数 | 相对涨落 / 标度行为 |
| :--- | :--- | :--- | :--- |
| $\langle(\Delta T)^2\rangle$ | $\dfrac{k_B T^2}{C_V}$ | 定容热容 $C_V$（反比） | $\propto N^{-1}$ |
| $\langle(\Delta V)^2\rangle$ | $k_B T V \kappa_T$ | 等温压缩率 $\kappa_T$（正比） | $\propto N$（临界点发散） |
| $\langle(\Delta S)^2\rangle$ | $k_B C_P$ | 定压热容 $C_P$（正比） | $\propto N$（临界点发散） |
| $\langle(\Delta P)^2\rangle$ | $\dfrac{k_B T}{V \kappa_S}$ | 绝热压缩率 $\kappa_S$（反比） | $\propto N^{-1}$ |
| $\langle(\Delta U)^2\rangle_{V,N}$ | $k_B T^2 C_V$ | 定容热容 $C_V$（正比） | $\propto N$（正则系综） |
| $\langle(\Delta N)^2\rangle_{V,\mu}$ | $\langle N\rangle n k_B T \kappa_T$ | 等温压缩率 $\kappa_T$（正比） | $\propto N$（巨正则系综） |
| $\langle\Delta T\,\Delta V\rangle$、$\langle\Delta S\,\Delta P\rangle$ | $0$ | 正交独立变量对 | 严格不相关 |
| $\langle\Delta T\,\Delta S\rangle$、$\langle\Delta P\,\Delta V\rangle$ | $+k_B T$、$-k_B T$ | 普适共轭对（与物态无关） | $\mathcal{O}(1)$ |
| $\langle\Delta S\,\Delta V\rangle$ | $k_B T V \alpha_P$ | 等压热膨胀系数 $\alpha_P$ | $\propto N$ |
| $\langle\Delta T\,\Delta P\rangle$ | $\dfrac{k_B T^2 \alpha_P}{C_V \kappa_T}$ | 热膨胀与热容/压缩率耦合 | $\propto N^{-1}$ |

这张表是平衡态统计力学的**静态涨落–响应定理**（第 27 章与[量子力学书第 10 篇](../../quantum-mechanics/docs/10-linear-response-kubo.md)会将其推广到含时动力学，升格为完整的涨落–耗散定理）：任何宏观响应函数越大（系统对外界微扰越"柔软"），该自由度在平衡态下的自发热涨落就越剧烈。

## 5. 涨落的空间关联：关联函数、静态结构因子与临界乳光

### 5.1 局域密度涨落、关联函数 $G(\mathbf{r})$ 与径向分布函数

前文把子系统当成一个没有内部空间结构的整体来讨论。若想探测涨落在空间中如何分布与相互牵连，必须引入**局域数密度算符（微观数密度）**：

$$\hat{n}(\mathbf{r}) \equiv \sum_{i=1}^{N} \delta(\mathbf{r} - \mathbf{r}_i), \qquad \int_V \hat{n}(\mathbf{r})\,\mathrm{d}^3 r = N.$$

对空间均匀的流体，平均数密度为常数 $\langle\hat{n}(\mathbf{r})\rangle = n = \langle N\rangle/V$。定义局域密度涨落 $\delta\hat{n}(\mathbf{r}) \equiv \hat{n}(\mathbf{r}) - n$，其两点**密度–密度关联函数**（density–density correlation function）为

$$G(\mathbf{r} - \mathbf{r}') \equiv \langle \delta\hat{n}(\mathbf{r})\,\delta\hat{n}(\mathbf{r}')\rangle = \langle\hat{n}(\mathbf{r})\,\hat{n}(\mathbf{r}')\rangle - n^2.$$

将乘积 $\hat{n}(\mathbf{r})\hat{n}(\mathbf{r}') = \sum_{i,j}\delta(\mathbf{r}-\mathbf{r}_i)\delta(\mathbf{r}'-\mathbf{r}_j)$ 拆成同粒子项（$i = j$）与异粒子对项（$i \neq j$）：

$$\langle\hat{n}(\mathbf{r})\,\hat{n}(\mathbf{r}')\rangle = \delta(\mathbf{r} - \mathbf{r}')\left\langle\sum_{i=1}^N \delta(\mathbf{r} - \mathbf{r}_i)\right\rangle + \left\langle\sum_{i \neq j}\delta(\mathbf{r} - \mathbf{r}_i)\delta(\mathbf{r}' - \mathbf{r}_j)\right\rangle = n\,\delta(\mathbf{r} - \mathbf{r}') + n^2 g(\mathbf{r} - \mathbf{r}'),$$

其中无量纲函数 $g(\mathbf{r})$ 称为**对分布函数**或**径向分布函数**（radial distribution function）：已知原点处有一个粒子时，在 $\mathbf{r}$ 处找到另一个粒子的条件数密度恰为 $n\,g(\mathbf{r})$。在无长程序的流体中，远距离粒子互不相干，故 $\lim_{\lvert\mathbf{r}\rvert \to \infty} g(\mathbf{r}) = 1$。记总关联函数 $h(\mathbf{r}) \equiv g(\mathbf{r}) - 1$，便得到关联函数的标准分解：

$$\boxed{\;G(\mathbf{r}) = n\,\delta(\mathbf{r}) + n^2\left[g(\mathbf{r}) - 1\right] = n\,\delta(\mathbf{r}) + n^2 h(\mathbf{r})\;}$$

把 $G(\mathbf{r} - \mathbf{r}')$ 在体积 $V$ 上对 $\mathbf{r}$ 与 $\mathbf{r}'$ 作双重积分：左边由平移不变性等于 $V \int_V G(\mathbf{r})\,\mathrm{d}^3 r$，右边则恰好等于 $\left\langle\left(\int_V \delta\hat{n}(\mathbf{r})\,\mathrm{d}^3 r\right)^2\right\rangle = \langle(\Delta N)^2\rangle$。结合巨正则涨落–压缩率定理 $\langle(\Delta N)^2\rangle/\langle N\rangle = n k_B T \kappa_T$，即得实空间的**压缩率方程**：

$$\frac{1}{n}\int G(\mathbf{r})\,\mathrm{d}^3 r = 1 + n\int \left[g(\mathbf{r}) - 1\right]\mathrm{d}^3 r = n k_B T \kappa_T.$$

对经典理想气体，不同粒子完全无相互作用，故 $g(\mathbf{r}) \equiv 1$、$G(\mathbf{r}) = n\,\delta(\mathbf{r})$（只剩自关联的尖峰），积分直接给出 $1 = n k_B T / P$；对真实相互作用流体，分子间硬核排斥（近程 $g(r) = 0$）与吸引作用（首壳层 $g(r) \gt 1$）全部编码在 $h(\mathbf{r})$ 的空间振荡与衰减之中。

### 5.2 静态结构因子 $S(\mathbf{k})$ 与压缩率求和规则

实验上（X 射线、中子或光散射）直接测量的不是实空间的 $G(\mathbf{r})$，而是动量传递为 $\hbar\mathbf{k}$ 时的散射强度，它正比于密度涨落的 Fourier 模方差。定义密度涨落的 Fourier 分量 $\delta\hat{n}_{\mathbf{k}} \equiv \int_V e^{-i\mathbf{k}\cdot\mathbf{r}}\,\delta\hat{n}(\mathbf{r})\,\mathrm{d}^3 r$（对 $\mathbf{k} \neq \mathbf{0}$，$\delta\hat{n}_{\mathbf{k}} = \sum_{j=1}^N e^{-i\mathbf{k}\cdot\mathbf{r}_j}$），定义**静态结构因子**（static structure factor）：

$$\boxed{\;S(\mathbf{k}) \equiv \frac{1}{\langle N\rangle}\langle \delta\hat{n}_{\mathbf{k}}\,\delta\hat{n}_{-\mathbf{k}}\rangle = \frac{1}{n}\int e^{-i\mathbf{k}\cdot\mathbf{r}}\,G(\mathbf{r})\,\mathrm{d}^3 r = 1 + n\int e^{-i\mathbf{k}\cdot\mathbf{r}}\left[g(\mathbf{r}) - 1\right]\mathrm{d}^3 r\;}$$

验证推导：$\langle\delta\hat{n}_{\mathbf{k}}\,\delta\hat{n}_{-\mathbf{k}}\rangle = \int_V \mathrm{d}^3 r \int_V \mathrm{d}^3 r'\,e^{-i\mathbf{k}\cdot(\mathbf{r}-\mathbf{r}')} G(\mathbf{r}-\mathbf{r}') = V\int e^{-i\mathbf{k}\cdot\mathbf{r}} G(\mathbf{r})\,\mathrm{d}^3 r$，除以 $\langle N\rangle = n V$ 即得上式。

令波矢趋于长波极限 $\mathbf{k} \to \mathbf{0}$（取连通关联 $\delta\hat{n}_{\mathbf{k}}$ 已自动剔除 $\mathbf{k} = \mathbf{0}$ 处正比于 $N$ 的前向衍射峰），立刻得到连接微观散射谱与宏观热力学响应的**压缩率求和规则**（compressibility sum rule）：

$$\boxed{\;S(\mathbf{0}) \equiv \lim_{\mathbf{k}\to\mathbf{0}} S(\mathbf{k}) = \frac{\langle(\Delta N)^2\rangle}{\langle N\rangle} = n k_B T \kappa_T\;}$$

这提供了一条从散射实验直接读取宏观热力学的桥梁：在液体或气体的 X 射线/光散射实验中，将小角散射测得的 $S(\mathbf{k})$ 外推至 $k \to 0$，其截距直接给出系统的等温压缩率 $\kappa_T$；反之在短波极限 $k \to \infty$，快速振荡的 $e^{-i\mathbf{k}\cdot\mathbf{r}}$ 洗去异粒子积分项，于是 $S(\mathbf{k}) \to 1$（反映单个粒子的非相干自散射）。

### 5.3 Ornstein–Zernike 形式、长程关联与临界乳光

如何从涨落理论直接看出 $G(\mathbf{r})$ 与 $S(\mathbf{k})$ 在气液临界点附近的行为？将 3.1 节的均匀密度涨落最小功 $R_{\min} = \frac{1}{2}\frac{V}{n^2\kappa_T}(\Delta n)^2$ 推广为空间缓变密度场 $\delta n(\mathbf{r})$ 的泛函，加入空间不均匀性带来的最低阶梯度代价（即 Landau–Ginzburg 有效自由能，第 24 章的主角）：

$$R_{\min}[\delta n] = \frac{1}{2}\int_V \mathrm{d}^3 r \left[a\left(\delta n(\mathbf{r})\right)^2 + c\left(\nabla\delta n(\mathbf{r})\right)^2\right], \qquad a \equiv \frac{1}{n^2 \kappa_T}, \quad c \gt 0.$$

将 $\delta n(\mathbf{r}) = \frac{1}{V}\sum_{\mathbf{k}} e^{i\mathbf{k}\cdot\mathbf{r}}\delta n_{\mathbf{k}}$ 代入并利用实场条件 $\delta n_{-\mathbf{k}} = \delta n_{\mathbf{k}}^*$，泛函在动量空间彻底对角化为各独立 Fourier 模式之和：

$$R_{\min} = \frac{1}{2V}\sum_{\mathbf{k}} \left(a + c k^2\right)\lvert\delta n_{\mathbf{k}}\rvert^2.$$

由于每个 $\{\mathbf{k}, -\mathbf{k}\}$ 模式对包含实部与虚部两个独立实高斯自由度（各自系数的两倍合并后，每一实分量满足 $\frac{a + c k^2}{V k_B T} u_{\mathbf{k}}^2$，故 $\langle u_{\mathbf{k}}^2\rangle = \langle v_{\mathbf{k}}^2\rangle = \frac{V k_B T}{2(a + c k^2)}$），相加得 $\langle\lvert\delta n_{\mathbf{k}}\rvert^2\rangle = \frac{V k_B T}{a + c k^2}$。除以 $\langle N\rangle = n V$，立即得出著名的 **Ornstein–Zernike 静态结构因子**：

$$\boxed{\;S(\mathbf{k}) = \frac{n k_B T \kappa_T}{1 + k^2 \xi^2}, \qquad \xi \equiv \sqrt{\frac{c}{a}} = n\sqrt{c\,\kappa_T}\;}$$

其中具有长度量纲的 $\xi$ 称为**关联长度**（correlation length）。在三维空间对 $n S(\mathbf{k}) = \frac{k_B T}{a + c k^2}$ 作逆 Fourier 变换（即筛选库仑 / Yukawa Green 函数），得到远距离密度关联函数的空间衰减律：

$$\boxed{\;G(\mathbf{r}) = \frac{k_B T}{4\pi c}\frac{e^{-r/\xi}}{r} \qquad (r \gt 0)\;}$$

这一结果清晰地揭示了临界现象的本质（预告第 24 章）：
- **远离临界点**：$\kappa_T$ 有限，关联长度 $\xi$ 仅为分子间距量级（$\sim 10^{-10}\,\mathrm{m}$），$G(\mathbf{r})$ 呈指数快速截断，不同空间区域几乎互不关联，大数定律与高斯近似高枕无忧。
- **逼近临界点**：等温压缩率发散 $\kappa_T \to \infty$（$a \to 0^+$），不仅压缩率求和规则要求 $S(\mathbf{0}) \to \infty$，关联长度也随之发散 $\xi = n\sqrt{c\kappa_T} \to \infty$！指数截断消失，密度涨落退化为长程幂律关联 $G(r) \propto 1/r$——液体中相距宏观测度上的分子竟能步调一致地协同涨落。
- **临界乳光（critical opalescence）**：当 $\xi$ 从原子尺度一路膨胀至与可见光波长（$\lambda \sim 500\,\mathrm{nm}$）相当时，波矢 $k \sim 2\pi/\lambda \lesssim \xi^{-1}$ 的静态结构因子 $S(\mathbf{k})$ 暴涨数个数量级。原本清澈透明的流体对可见光产生剧烈散射，骤然变得如同牛奶般浑浊发白——这是宏观世界中肉眼直接目睹微观热涨落的最壮观证据。
- **高斯理论的边界**：当 $\xi \to \infty$ 足够接近临界点时，单个关联体积 $\xi^3$ 内的涨落幅度最终压过平均场序参量本身（Ginzburg 判据，见自检问题 5），高斯涨落近似在 $d \lt 4$ 维空间宣告破产，必须借助第 24 章与[凝聚态书第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md)的标度理论与重整化群来处理。

## 小结

- **核心原理**：反演 Boltzmann 关系给出 Einstein 涨落公式 $P \propto \exp(\Delta S_{\mathrm{tot}}/k_B)$；对浸在 $(T_0, P_0)$ 环境中的子系统，总熵损由最小功决定：$P \propto \exp(-R_{\min}/(k_B T_0))$，$R_{\min} = \Delta U - T_0\Delta S + P_0\Delta V$。
- **高斯框架**：平衡态附近二阶展开得 $R_{\min} \approx \frac{1}{2}(\Delta T\,\Delta S - \Delta P\,\Delta V)$；一般多元高斯分布 $P(\mathbf{x}) \propto \exp(-\frac{1}{2}\mathbf{x}^\mathsf{T} A\mathbf{x})$ 给出协方差定理 $\langle x_i x_j\rangle = (A^{-1})_{ij}$ 与热力学稳定性要求 $A \succ 0$。
- **涨落 ↔ 响应**：借助 Maxwell 关系，$(T, V)$ 与 $(S, P)$ 构成两组天然正交基，分别给出 $\langle(\Delta T)^2\rangle = k_B T^2/C_V$、$\langle(\Delta V)^2\rangle = k_B T V\kappa_T$ 与 $\langle(\Delta S)^2\rangle = k_B C_P$、$\langle(\Delta P)^2\rangle = k_B T/(V\kappa_S)$，以及普适共轭关联 $\langle\Delta T\,\Delta S\rangle = -\langle\Delta P\,\Delta V\rangle = k_B T$。
- **空间关联与下游接口**：密度关联函数 $G(\mathbf{r})$ 的 Fourier 变换给出静态结构因子 $S(\mathbf{k})$，其长波极限满足压缩率求和规则 $S(\mathbf{0}) = n k_B T\kappa_T$。本章内容向下游直接分支出三条主线：一是第 24 章与[凝聚态书第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md)的临界现象、标度假说与重整化群（突破高斯近似）；二是第 27 章与[量子力学书第 10 篇](../../quantum-mechanics/docs/10-linear-response-kubo.md)的含时关联函数、Onsager 倒易关系与涨落–耗散定理；三是[QFT 书路径积分笔记](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)中与 Ornstein–Zernike 高斯泛函完全同构的自由标量场欧氏传播子。

## 自检问题

**1.** 考察一个固定粒子数 $N$、浸在恒温恒压环境 $(T_0, P_0)$ 中的封闭子系统（温度 $T$ 与体积 $V$ 同时允许涨落）。
(a) 分别在 $(T, V)$ 正交基与 $(S, P)$ 正交基下计算内能方差 $\langle(\Delta U)^2\rangle$，证明两者给出同一表达式：
$$\langle(\Delta U)^2\rangle = k_B T^2 C_V + k_B T V \kappa_T \left[T\left(\frac{\partial P}{\partial T}\right)_V - P\right]^2,$$
并说明对经典理想气体此式为何退化回正则系综的 $k_B T^2 C_V$；
(b) 计算组合量 $\Delta(U + P_0 V) \equiv \Delta U + P_0 \Delta V$ 的方差，证明 $\langle(\Delta U + P_0 \Delta V)^2\rangle = k_B T^2 C_P$，并辨析它与子系统内部焓涨落 $\Delta H = T\Delta S + V\Delta P$ 的方差为何相差一项 $\frac{k_B T V}{\kappa_S}$。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 两种基下计算 $\langle(\Delta U)^2\rangle$**：

**方法一（$(T, V)$ 基）**：利用[第 4 章](04-thermodynamic-potentials-maxwell.md)的内能全微分与热力学状态方程 $\left(\frac{\partial U}{\partial V}\right)_T = T\left(\frac{\partial P}{\partial T}\right)_V - P$：

$$\Delta U = \left(\frac{\partial U}{\partial T}\right)_V \Delta T + \left(\frac{\partial U}{\partial V}\right)_T \Delta V = C_V \Delta T + \left[T\left(\frac{\partial P}{\partial T}\right)_V - P\right]\Delta V.$$

因为 $\langle\Delta T\,\Delta V\rangle = 0$，平方取平均立刻得

$$\langle(\Delta U)^2\rangle = C_V^2 \langle(\Delta T)^2\rangle + \left[T\left(\frac{\partial P}{\partial T}\right)_V - P\right]^2 \langle(\Delta V)^2\rangle = k_B T^2 C_V + k_B T V \kappa_T \left[T\left(\frac{\partial P}{\partial T}\right)_V - P\right]^2.$$

**方法二（$(S, P)$ 基与热力学恒等式）**：由热力学基本方程 $\Delta U = T\Delta S - P\Delta V$（在二阶方差计算中系数取平衡值 $T, P$），平方取平均并代入第 4.2、4.3 节已求得的 $\langle(\Delta S)^2\rangle = k_B C_P$、$\langle(\Delta V)^2\rangle = k_B T V\kappa_T$ 与 $\langle\Delta S\,\Delta V\rangle = k_B T V \alpha_P$：

$$\langle(\Delta U)^2\rangle = T^2 \langle(\Delta S)^2\rangle + P^2 \langle(\Delta V)^2\rangle - 2 T P \langle\Delta S\,\Delta V\rangle = k_B T^2 C_P + k_B T V\kappa_T P^2 - 2 k_B T^2 V P \alpha_P.$$

代入 Mayer 推广关系 $C_P = C_V + \frac{T V \alpha_P^2}{\kappa_T}$（[第 4 章](04-thermodynamic-potentials-maxwell.md)）：

$$\langle(\Delta U)^2\rangle = k_B T^2 C_V + k_B T V\kappa_T \left(\frac{T^2 \alpha_P^2}{\kappa_T^2} - \frac{2 T P \alpha_P}{\kappa_T} + P^2\right) = k_B T^2 C_V + k_B T V\kappa_T \left(\frac{T\alpha_P}{\kappa_T} - P\right)^2.$$

由于 $\frac{\alpha_P}{\kappa_T} = \left(\frac{\partial P}{\partial T}\right)_V$，两种方法分毫不差！

对经典理想气体，$P = N k_B T/V$，故 $T(\partial P/\partial T)_V - P = P - P = 0$（内能仅依赖于温度而不依赖体积）。因此体积涨落不引起任何额外的内能涨落，第二项严格为零，$\langle(\Delta U)^2\rangle$ 退化为 $k_B T^2 C_V$。

**(b) NPT 有效焓与内部焓的区别**：

一阶近似下 $\Delta U = T_0 \Delta S - P_0 \Delta V$，于是外压固定时的热函（NPT 系综的广义能量 $U + P_0 V$）涨落为

$$\Delta U + P_0 \Delta V = T_0 \Delta S \implies \langle(\Delta U + P_0 \Delta V)^2\rangle = T_0^2 \langle(\Delta S)^2\rangle = k_B T^2 C_P.$$

这正好对应等温等压（NPT）系综中 $\langle(\Delta(E + P_0 V))^2\rangle_{\mathrm{NPT}} = k_B T^2 C_P$ 的标准结果。

相反，子系统自身的局域平衡焓 $H(S, P) = U + P V$ 包含局域压强 $P$ 的涨落，其一阶涨落为 $\Delta H = T\Delta S + V\Delta P = (\Delta U + P_0\Delta V) + V_0\Delta P$。因 $\langle\Delta S\,\Delta P\rangle = 0$，得

$$\langle(\Delta H)^2\rangle = T^2\langle(\Delta S)^2\rangle + V^2\langle(\Delta P)^2\rangle = k_B T^2 C_P + \frac{k_B T V}{\kappa_S}.$$

多出来的 $\frac{k_B T V}{\kappa_S} = V^2\langle(\Delta P)^2\rangle$ 正源于子系统内部压强 $P$ 围绕环境压强 $P_0$ 的自发涨落。

</details>

**2.** (a) 设非正交变量对 $\mathbf{x} = (\Delta T, \Delta P)^\mathsf{T}$ 被选作固定 $N$ 子系统的独立涨落变量。将 $R_{\min} = \frac{1}{2}(\Delta T\,\Delta S - \Delta P\,\Delta V)$ 显式写成矩阵二次型 $\frac{R_{\min}}{k_B T} = \frac{1}{2}\mathbf{x}^\mathsf{T} A \mathbf{x}$，写出 $2\times 2$ 矩阵 $A$ 的全部矩阵元；
(b) 直接对 $A$ 求逆，验证 $(A^{-1})_{11} = \frac{k_B T^2}{C_V}$、$(A^{-1})_{22} = \frac{k_B T}{V\kappa_S}$ 及 $(A^{-1})_{12} = \frac{k_B T^2 \alpha_P}{C_V \kappa_T}$；
(c) 指出为何不能直接把 $1/A_{11} = k_B T^2/C_P$ 误当作 $\langle(\Delta T)^2\rangle$，并说明在什么特殊热力学条件下 $T$ 与 $P$ 才会统计独立（举一个现实物理例子）。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 在 $(T, P)$ 变量下，利用 $C_P = T(\partial S/\partial T)_P$、Maxwell 关系 $(\partial S/\partial P)_T = -(\partial V/\partial T)_P = -V\alpha_P$ 以及 $\kappa_T = -\frac{1}{V}(\partial V/\partial P)_T$，写出全微分：

$$\Delta S = \frac{C_P}{T}\Delta T - V\alpha_P \Delta P, \qquad \Delta V = V\alpha_P \Delta T - V\kappa_T \Delta P.$$

代入 $2 R_{\min} = \Delta T\,\Delta S - \Delta P\,\Delta V$：

$$2 R_{\min} = \frac{C_P}{T}(\Delta T)^2 - V\alpha_P \Delta T\,\Delta P - \left(V\alpha_P \Delta T\,\Delta P - V\kappa_T (\Delta P)^2\right) = \frac{C_P}{T}(\Delta T)^2 - 2 V\alpha_P \Delta T\,\Delta P + V\kappa_T (\Delta P)^2.$$

注意交叉项非但没有抵消，反而叠加成 $-2 V\alpha_P \Delta T\,\Delta P$！因此 $\frac{R_{\min}}{k_B T} = \frac{1}{2}\mathbf{x}^\mathsf{T} A\mathbf{x}$ 中的矩阵 $A$ 为

$$A = \frac{1}{k_B T}\begin{pmatrix} C_P / T & -V\alpha_P \\ -V\alpha_P & V\kappa_T \end{pmatrix}.$$

**(b)** 记 $M \equiv k_B T A$，先计算其行列式并利用热力学恒等式 $C_P - C_V = \frac{T V \alpha_P^2}{\kappa_T}$ 及 $\frac{C_P}{C_V} = \frac{\kappa_T}{\kappa_S}$：

$$\det M = \frac{C_P V\kappa_T}{T} - V^2 \alpha_P^2 = \frac{V\kappa_T}{T}\left(C_P - \frac{T V \alpha_P^2}{\kappa_T}\right) = \frac{V\kappa_T C_V}{T} = \frac{V C_P \kappa_S}{T}.$$

由于热力学稳定性保证 $C_V \gt 0$、$\kappa_T \gt 0$，故 $\det M \gt 0$ 且 $M_{11} \gt 0$，$A$ 严格正定。求逆得

$$A^{-1} = k_B T\,M^{-1} = \frac{k_B T}{\det M}\begin{pmatrix} V\kappa_T & V\alpha_P \\ V\alpha_P & C_P / T \end{pmatrix}.$$

逐项核对：

$$(A^{-1})_{11} = k_B T \cdot \frac{V\kappa_T}{V\kappa_T C_V / T} = \frac{k_B T^2}{C_V} = \langle(\Delta T)^2\rangle,$$

$$(A^{-1})_{22} = k_B T \cdot \frac{C_P / T}{V C_P \kappa_S / T} = \frac{k_B T}{V\kappa_S} = \langle(\Delta P)^2\rangle,$$

$$(A^{-1})_{12} = k_B T \cdot \frac{V\alpha_P}{V\kappa_T C_V / T} = \frac{k_B T^2 \alpha_P}{C_V \kappa_T} = \langle\Delta T\,\Delta P\rangle,$$

与第 4 节结果完全一致。

**(c)** 矩阵元 $1/A_{11} = k_B T^2/C_P$ 实际给出的是**给定 $\Delta P = 0$ 时的条件方差** $\langle(\Delta T)^2\rangle_{\Delta P = 0}$，而无条件边际方差 $\langle(\Delta T)^2\rangle = \frac{k_B T^2}{C_V} \ge \frac{k_B T^2}{C_P}$ 因为把压强涨落积分掉（边际化）而被放大。

当且仅当非对角元为零、即 $\alpha_P = 0$（热膨胀系数为零）时，$A$ 对角化，$\langle\Delta T\,\Delta P\rangle = 0$，温度与压强涨落统计独立，同时 $C_P = C_V$、$\kappa_T = \kappa_S$。最经典的现实例子是常压下约 $4\,^\circ\mathrm{C}$ 的液态水（密度极大点，$\alpha_P = 0$）。

</details>

**3.** 考虑一个总粒子数 $N = N_1 + N_2$ 固定、处于恒温恒压环境 $(T_0, P_0)$ 中的二元均匀溶液，溶质摩尔分数（浓度）为 $x \equiv N_1/N$。设两相组分的化学势差为 $\tilde{\mu} \equiv \mu_1 - \mu_2$，则溶液的 Gibbs 自由能微分为 $\mathrm{d}G = -S\,\mathrm{d}T + V\,\mathrm{d}P + N\tilde{\mu}\,\mathrm{d}x$。
(a) 从二阶最小功 $R_{\min} = \frac{1}{2}\left(\Delta T\,\Delta S - \Delta P\,\Delta V + N\Delta\tilde{\mu}\,\Delta x\right)$ 出发，选 $(T, P, x)$ 为独立变量，利用 $G(T, P, x)$ 的 Maxwell 关系证明：对**任意**二元溶液（不论是否理想），浓度涨落都与温度、压强涨落严格解耦，即 $\langle\Delta x\,\Delta T\rangle = 0$、$\langle\Delta x\,\Delta P\rangle = 0$，且
$$\langle(\Delta x)^2\rangle = \frac{k_B T}{N\left(\partial\tilde{\mu}/\partial x\right)_{T,P}};$$
(b) 将公式应用于理想二元溶液（$\tilde{\mu}(T, P, x) = \mu_1^\circ(T, P) - \mu_2^\circ(T, P) + k_B T\ln\frac{x}{1 - x}$），验证所得 $\langle(\Delta x)^2\rangle$ 恰好是二项分布方差；并解释当非理想溶液逼近分相临界点（旋节线 $(\partial\tilde{\mu}/\partial x)_{T,P} \to 0$）时会出现何种光学现象。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 在独立变量 $(T, P, x)$ 下展开 $\Delta S$、$\Delta V$ 与 $N\Delta\tilde{\mu}$：

$$\Delta S = \left(\frac{\partial S}{\partial T}\right)_{P,x}\Delta T + \left(\frac{\partial S}{\partial P}\right)_{T,x}\Delta P + \left(\frac{\partial S}{\partial x}\right)_{T,P}\Delta x,$$

$$\Delta V = \left(\frac{\partial V}{\partial T}\right)_{P,x}\Delta T + \left(\frac{\partial V}{\partial P}\right)_{T,x}\Delta P + \left(\frac{\partial V}{\partial x}\right)_{T,P}\Delta x,$$

$$N\Delta\tilde{\mu} = N\left(\frac{\partial\tilde{\mu}}{\partial T}\right)_{P,x}\Delta T + N\left(\frac{\partial\tilde{\mu}}{\partial P}\right)_{T,x}\Delta P + N\left(\frac{\partial\tilde{\mu}}{\partial x}\right)_{T,P}\Delta x.$$

由 $\mathrm{d}G = -S\,\mathrm{d}T + V\,\mathrm{d}P + N\tilde{\mu}\,\mathrm{d}x$ 的二阶混合偏导对称性，有两条关于浓度 $x$ 的 Maxwell 关系：

$$N\left(\frac{\partial\tilde{\mu}}{\partial T}\right)_{P,x} = \frac{\partial^2 G}{\partial T\,\partial x} = -\left(\frac{\partial S}{\partial x}\right)_{T,P}, \qquad N\left(\frac{\partial\tilde{\mu}}{\partial P}\right)_{T,x} = \frac{\partial^2 G}{\partial P\,\partial x} = +\left(\frac{\partial V}{\partial x}\right)_{T,P}.$$

将三式代入 $2 R_{\min} = \Delta T\,\Delta S - \Delta P\,\Delta V + N\Delta\tilde{\mu}\,\Delta x$，逐项检查含 $\Delta x$ 的交叉项：
- $\Delta T\,\Delta x$ 项系数为 $\left(\frac{\partial S}{\partial x}\right)_{T,P} + N\left(\frac{\partial\tilde{\mu}}{\partial T}\right)_{P,x} = 0$；
- $\Delta P\,\Delta x$ 项系数为 $-\left(\frac{\partial V}{\partial x}\right)_{T,P} + N\left(\frac{\partial\tilde{\mu}}{\partial P}\right)_{T,x} = 0$。

因此二次型在 $(T, P)$ 块与 $x$ 块之间严格**块对角化**：

$$R_{\min} = R_{\min}^{(T,P)}(\Delta T, \Delta P) + \frac{1}{2} N\left(\frac{\partial\tilde{\mu}}{\partial x}\right)_{T,P}(\Delta x)^2.$$

由此分布函数因式分解为 $P(\Delta T, \Delta P, \Delta x) = P_{T,P}(\Delta T, \Delta P)\cdot P_x(\Delta x)$，其中 $P_x(\Delta x) \propto \exp\!\left[-\frac{N(\partial\tilde{\mu}/\partial x)_{T,P}}{2 k_B T}(\Delta x)^2\right]$。立即读出

$$\langle\Delta x\,\Delta T\rangle = 0, \qquad \langle\Delta x\,\Delta P\rangle = 0, \qquad \langle(\Delta x)^2\rangle = \frac{k_B T}{N\left(\partial\tilde{\mu}/\partial x\right)_{T,P}}.$$

（注：稳定性要求 $(\partial\tilde{\mu}/\partial x)_{T,P} \gt 0$，称为扩散稳定性条件。）

**(b)** 对理想二元溶液，在固定 $(T, P)$ 下对 $x$ 求偏导：

$$\left(\frac{\partial\tilde{\mu}}{\partial x}\right)_{T,P} = k_B T\left(\frac{1}{x} + \frac{1}{1 - x}\right) = \frac{k_B T}{x(1 - x)}.$$

代回方差公式，$k_B T$ 恰好消去：

$$\langle(\Delta x)^2\rangle = \frac{x(1 - x)}{N}, \qquad \text{即} \qquad \langle(\Delta N_1)^2\rangle = N x(1 - x).$$

这正是从大溶液中随机抽取 $N$ 个无相互作用分子、每个分子独立以概率 $x$ 成为溶质分子的二项分布精确方差。

当非理想二元液体混合物（如正己烷–硝基苯）降温逼近互溶临界点时，自由能曲率 $(\partial\tilde{\mu}/\partial x)_{T,P} \to 0^+$，浓度涨落 $\langle(\Delta x)^2\rangle$ 与浓度关联长度同步发散。由于两种组分的折射率不同，波长尺度的剧烈浓度涨落导致强烈的光散射——即二元混合液中的**临界乳光**。

</details>

**4.** Einstein 涨落公式同样适用于宏观机械与电路自由度的热噪声估算。
(a) 考虑一个电容为 $C$ 的电容器与电阻串联后置于温度为 $T$ 的恒温热浴中（无外接电源）。在等温无外功条件下，电容器带电 $q$ 对应的最小功即为静电能 $R_{\min}(q) = \frac{q^2}{2C}$。求热平衡下电荷方差 $\langle q^2\rangle$ 与电容器两端电压均方根热噪声 $V_{\mathrm{rms}} \equiv \sqrt{\langle V^2\rangle}$；估算 $C = 1\,\mathrm{pF}$ 的微电子电容在室温 $T = 300\,\mathrm{K}$ 下的 $V_{\mathrm{rms}}$（取 $k_B = 1.38\times 10^{-23}\,\mathrm{J/K}$）；
(b) 进一步考虑两个通过互容或耦合弹簧相连的广义坐标 $(x_1, x_2)$，最小功为 $R_{\min} = \frac{1}{2}(k_1 x_1^2 + k_2 x_2^2 + k_{12}(x_1 - x_2)^2)$（其中 $k_1, k_2, k_{12} \gt 0$）。用多元高斯协方差定理求 $\langle x_1^2\rangle$、$\langle x_2^2\rangle$、$\langle x_1 x_2\rangle$ 与相对位移方差 $\langle(x_1 - x_2)^2\rangle$，并检验 $k_{12} \to 0$ 与 $k_{12} \to \infty$ 两个极限的物理意义。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 由 Einstein 涨落公式，电荷 $q$ 的平衡概率分布为

$$P(q) \propto \exp\!\left(-\frac{R_{\min}(q)}{k_B T}\right) = \exp\!\left(-\frac{q^2}{2 C k_B T}\right).$$

对照高斯分布 $\exp(-\frac{1}{2} A q^2)$ 得 $A = \frac{1}{C k_B T}$，于是

$$\langle q^2\rangle = C k_B T, \qquad \langle V^2\rangle = \frac{\langle q^2\rangle}{C^2} = \frac{k_B T}{C} \implies V_{\mathrm{rms}} = \sqrt{\frac{k_B T}{C}}.$$

（可见平均静电能 $\langle \frac{1}{2} C V^2\rangle = \frac{1}{2} k_B T$，正是能均分定理，且噪声总功率与电阻值 $R$ 无关——这就是著名的 $k_B T / C$ 噪声，第 27 章将从频率谱角度导出其对应 Johnson–Nyquist 噪声谱。）

代入数值 $C = 10^{-12}\,\mathrm{F}$、$T = 300\,\mathrm{K}$：

$$V_{\mathrm{rms}} = \sqrt{\frac{1.38\times 10^{-23} \times 300}{10^{-12}}}\,\mathrm{V} = \sqrt{4.14\times 10^{-9}}\,\mathrm{V} \approx 6.43\times 10^{-5}\,\mathrm{V} = 64.3\,\mu\mathrm{V}.$$

这一几十微伏的底噪正是高灵敏度 CMOS 图像传感器与精密 ADC 设计的根本热力学下限。

**(b)** 将 $R_{\min}$ 整理为矩阵形式 $\frac{R_{\min}}{k_B T} = \frac{1}{2}\mathbf{x}^\mathsf{T} A\mathbf{x}$，其中

$$A = \frac{1}{k_B T}\begin{pmatrix} k_1 + k_{12} & -k_{12} \\ -k_{12} & k_2 + k_{12} \end{pmatrix}.$$

计算刚度矩阵 $K \equiv k_B T A$ 的行列式：

$$D \equiv \det K = (k_1 + k_{12})(k_2 + k_{12}) - k_{12}^2 = k_1 k_2 + k_{12}(k_1 + k_2) \gt 0.$$

求逆 $A^{-1} = k_B T\,K^{-1}$ 直接给出所有方差与协方差：

$$\langle x_1^2\rangle = \frac{k_B T(k_2 + k_{12})}{D}, \qquad \langle x_2^2\rangle = \frac{k_B T(k_1 + k_{12})}{D}, \qquad \langle x_1 x_2\rangle = \frac{k_B T\,k_{12}}{D}.$$

由此计算相对位移方差：

$$\langle(x_1 - x_2)^2\rangle = \langle x_1^2\rangle + \langle x_2^2\rangle - 2\langle x_1 x_2\rangle = \frac{k_B T(k_1 + k_2)}{k_1 k_2 + k_{12}(k_1 + k_2)}.$$

**极限检验**：
- $k_{12} \to 0$（解耦极限）：$D \to k_1 k_2$，得 $\langle x_1^2\rangle = \frac{k_B T}{k_1}$、$\langle x_2^2\rangle = \frac{k_B T}{k_2}$、$\langle x_1 x_2\rangle = 0$，两振子完全独立；
- $k_{12} \to \infty$（刚性绑定极限）：$D \simeq k_{12}(k_1 + k_2)$，相对位移 $\langle(x_1 - x_2)^2\rangle \simeq \frac{k_B T}{k_{12}} \to 0$，而 $\langle x_1^2\rangle = \langle x_2^2\rangle = \langle x_1 x_2\rangle \to \frac{k_B T}{k_1 + k_2}$——两振子锁死成一个等效刚度为 $k_1 + k_2$ 的单一刚体。

</details>

**5.** 在第 5.3 节的 Ornstein–Zernike 理论中，临界点上方（$T \gt T_c$，约化温度 $\tau \equiv (T - T_c)/T_c \to 0^+$）的等温压缩率在平均场理论下按 $\kappa_T \propto \tau^{-1}$ 发散，即 $a(\tau) = \frac{1}{n^2\kappa_T} = a_0 \tau$（$a_0, c \gt 0$ 为常数）。
(a) 通过球坐标与留数定理显式计算三维逆 Fourier 积分 $G(r) = \int \frac{\mathrm{d}^3 k}{(2\pi)^3} e^{i\mathbf{k}\cdot\mathbf{r}} \frac{k_B T}{a + c k^2}$，严格导出 $G(r) = \frac{k_B T}{4\pi c}\frac{e^{-r/\xi}}{r}$ 并求关联长度的标度行为 $\xi(\tau) \propto \tau^{-\nu}$（指出 $\nu$ 的平均场值）；
(b) 推广至一般空间维数 $d$：估算一个边长为关联长度 $\xi$ 的关联体积 $V_\xi = \xi^d$ 内的粗粒化密度涨落方差 $\langle(\delta n_\xi)^2\rangle \equiv \langle(\Delta N_\xi)^2\rangle / V_\xi^2$ 随 $\tau$ 的标度律；
(c) 已知平均场理论在临界点下方（$\tau \lt 0$）给出的气液密度差（序参量）标度为 $\Delta n_{\mathrm{eq}} \propto \lvert\tau\rvert^{1/2}$。通过比较 $\langle(\delta n_\xi)^2\rangle$ 与 $(\Delta n_{\mathrm{eq}})^2$ 的比值（**Ginzburg 判据**），证明高斯涨落近似在 $d \lt 4$ 维空间逼近临界点时必然失效，而在 $d \gt 4$ 维保持自洽（揭示上临界维数 $d_c = 4$）。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 三维 Ornstein–Zernike 关联函数的精确积分**：

令 $\kappa \equiv \xi^{-1} = \sqrt{a/c}$。取球坐标使 $\mathbf{r}$ 沿 $z$ 轴，先积方位角 $\varphi \in [0, 2\pi]$ 与极角 $\cos\theta \in [-1, 1]$：

$$G(r) = \frac{k_B T}{c}\int_0^\infty \frac{k^2\,\mathrm{d}k}{(2\pi)^2} \frac{1}{k^2 + \kappa^2}\int_{-1}^{1} e^{i k r u}\,\mathrm{d}u = \frac{k_B T}{4\pi^2 c\,r}\int_0^\infty \frac{2 k \sin(kr)}{k^2 + \kappa^2}\,\mathrm{d}k.$$

因为被积函数为 $k$ 的偶函数，可延拓至 $(-\infty, +\infty)$ 并改写为指数形式：

$$G(r) = \frac{k_B T}{4\pi^2 c\,r}\operatorname{Im}\int_{-\infty}^{\infty} \frac{k\,e^{i k r}}{k^2 + \kappa^2}\,\mathrm{d}k.$$

由于 $r \gt 0$，在上半复平面闭合半圆弧（Jordan 引理保证无穷远弧积分归零），回路内仅含单一极点 $k = +i\kappa$，其留数为 $\frac{i\kappa\,e^{-\kappa r}}{2 i\kappa} = \frac{1}{2} e^{-\kappa r}$。由留数定理：

$$\int_{-\infty}^{\infty} \frac{k\,e^{i k r}}{k^2 + \kappa^2}\,\mathrm{d}k = 2\pi i \cdot \frac{1}{2} e^{-\kappa r} = i\pi e^{-r/\xi}.$$

取虚部代回，精确得到

$$G(r) = \frac{k_B T}{4\pi^2 c\,r}\cdot \pi e^{-r/\xi} = \frac{k_B T}{4\pi c}\frac{e^{-r/\xi}}{r}.$$

将 $a(\tau) = a_0 \tau$ 代入 $\xi = \sqrt{c/a}$，立即得

$$\xi(\tau) = \sqrt{\frac{c}{a_0}}\,\tau^{-1/2} \implies \nu = \frac{1}{2}.$$

**(b) $d$ 维关联体积内的密度涨落标度**：

在尺度约为 $\xi$ 的关联体积 $V_\xi \sim \xi^d$ 内，密度涨落大致相干，其粒子数方差量级由压缩率求和规则估算：

$$\langle(\Delta N_\xi)^2\rangle = \int_{V_\xi}\mathrm{d}^d r \int_{V_\xi}\mathrm{d}^d r'\,G(\mathbf{r} - \mathbf{r}') \sim V_\xi \int_{\lvert\mathbf{r}\rvert \lesssim \xi} G(\mathbf{r})\,\mathrm{d}^d r \sim V_\xi \cdot n^2 k_B T \kappa_T = V_\xi \frac{k_B T}{a}.$$

除以 $V_\xi^2 = \xi^{2d}$ 并利用 $a = c/\xi^2$：

$$\langle(\delta n_\xi)^2\rangle = \frac{\langle(\Delta N_\xi)^2\rangle}{V_\xi^2} \sim \frac{k_B T}{a\,\xi^d} = \frac{k_B T}{c\,\xi^{d - 2}}.$$

代入 $\xi \propto \lvert\tau\rvert^{-1/2}$，得到

$$\langle(\delta n_\xi)^2\rangle \propto \lvert\tau\rvert^{(d - 2)/2}.$$

**(c) Ginzburg 判据与上临界维数 $d_c = 4$**：

高斯（平均场）理论自洽的前提是：关联体积内的典型涨落均方值必须远小于平衡序参量的平方，即 Ginzburg 比值

$$\mathcal{G}(\tau) \equiv \frac{\langle(\delta n_\xi)^2\rangle}{(\Delta n_{\mathrm{eq}})^2} \propto \frac{\lvert\tau\rvert^{(d - 2)/2}}{\lvert\tau\rvert^{1}} = \lvert\tau\rvert^{(d - 4)/2} \ll 1.$$

观察指数 $(d - 4)/2$ 的符号：
- 当 $d \gt 4$ 时，$(d - 4)/2 \gt 0$，随着 $\lvert\tau\rvert \to 0$ 有 $\mathcal{G}(\tau) \to 0$，涨落相对于序参量越来越微弱，高斯/平均场临界指数严格正确；
- 当 $d \lt 4$（包括我们的三维物理世界 $d = 3$，此时 $\mathcal{G}(\tau) \propto \lvert\tau\rvert^{-1/2}$）时，无论耦合常数多小，只要足够靠近临界点，$\mathcal{G}(\tau)$ 必然超过 $1$ 并最终发散！这意味着涨落本身反过来重塑了有效自由能，高斯近似彻底失效——$d_c = 4$ 正是标量 $\phi^4$ 理论与气液临界现象的**上临界维数**（第 24 章重整化群的起点）。

</details>

## 参考

- L. D. Landau & E. M. Lifshitz, *Statistical Physics, Part 1* (3rd ed.), Chapter XII（Fluctuations，§110–116：Einstein 涨落公式、最小功、高斯涨落、正交变量对 $(T, V)$ 与 $(S, P)$、溶液涨落及 Ornstein–Zernike 关联函数的经典蓝本）。
- R. K. Pathria & P. D. Beale, *Statistical Mechanics* (3rd/4th ed.), Chapter 15（Fluctuations and Nonequilibrium Statistical Mechanics，重点 §15.1–15.2 热力学涨落理论与空间关联）。
- Herbert B. Callen, *Thermodynamics and an Introduction to Thermostatistics* (2nd ed.), Chapter 19（Fluctuations，从公理化熵凹性与稳定性直接衔接涨落理论）。
- M. Kardar, *Statistical Physics of Fields*, Chapter 2–3（Landau–Ginzburg 高斯泛函、Ornstein–Zernike 关联与 Ginzburg 判据）。
- 仓库上游关联：[第 4 章：热力学势与 Maxwell 关系](04-thermodynamic-potentials-maxwell.md)（响应函数与 Maxwell 关系）、[第 8 章：正则系综](08-canonical-ensemble.md)（能量涨落）、[第 10 章：巨正则系综与化学势](10-grand-canonical-ensemble.md)（粒子数涨落与压缩率定理）、第 16 章（公理化热力学与稳定性）。
- 仓库下游关联：本书第 24 章（临界现象、临界指数与标度假说）、第 27 章（线性响应、Onsager 倒易关系与涨落–耗散定理）；以及[凝聚态书第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md)（相变与重整化群）、[量子力学书第 10 篇](../../quantum-mechanics/docs/10-linear-response-kubo.md)（Kubo 公式与涨落–耗散定理）和[QFT 书路径积分笔记](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)。
