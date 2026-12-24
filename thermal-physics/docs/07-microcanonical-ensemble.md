# 微正则系综：Boltzmann 熵、温度的微观定义与热接触

> **路线图位置**：第 2 部分（统计力学基础）· 第 7 章
> **前置知识**：[第 3 章：第二定律与熵](03-second-law-entropy.md)、[第 6 章：概率与计数](06-probability-and-counting.md)
> **学习目标**：掌握孤立系统的微正则系综与等概率先验假设，理解其与 Liouville 定理的相容性及局限；掌握 Boltzmann 熵 $S = k_B \ln \Omega$，并证明热力学极限下能量壳态数与相空间总体积给出等价的熵；由两子系统弱接触的微观态数极大值条件严格导出温度、压强与化学势的微观定义，给出熵增原理的统计解释；完整求解二能级顺磁体模型，推导 Schottky 热容峰并阐明粒子数反转下的负绝对温度。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**微正则系综仅凭一条公设——处于平衡态的孤立系统以相等概率占据所有相容微观态——便以 Boltzmann 熵 $S = k_B \ln \Omega$ 打通了微观计数与宏观热力学：温度、压强与化学势皆由熵对守恒量的偏导数自然涌现，而热力学第二定律的绝对性不过是高维组合数学中“最概然宏观态压倒一切”的指数级体现。**

## 2. 孤立系统、微正则系综与等概率先验假设

现象热力学用少数宏观参量——内能 $E$、体积 $V$、粒子数 $N$——描述一个**孤立系统**的平衡态，却无法解释为何熵存在、温度究竟衡量什么、以及为何热量必然从高温流向低温。统计力学的起点是区分**宏观态（macrostate）**与**微观态（microstate）**：

- 在**量子力学**框架下，限定于体积 $V$、包含 $N$ 个粒子的孤立系统具有离散的哈密顿量本征态 $\lvert \Psi_r \rangle$ 与本征能量 $E_r$。由于宏观测量总存在极小但不为零的能量不确定度 $\Delta E$（满足微观能级间距 $\delta E \ll \Delta E \ll E$），给定宏观态 $(E, V, N)$ 对应能量壳 $[E - \Delta E, E]$（或 $[E, E + \Delta E]$）内全部可及量子本征态的集合，其数目记为 $\Omega(E, V, N; \Delta E)$（简记为 $\Omega(E, V, N)$）。
- 在**经典力学**框架下，系统在 $6N$ 维相空间 $\Gamma$ 中的微观态由广义坐标与动量 $(\mathbf{q}, \mathbf{p})$ 指定。按照[第 6 章](06-probability-and-counting.md)的半经典对应，每个自由度占据相空间面积 $h = 2\pi\hbar$，故能量壳内的无量纲微观态数为（全同粒子另含 $1/N!$ 因子，详见第 9 章）：

$$\Omega(E, V, N; \Delta E) = \frac{1}{h^{3N}} \int_{E - \Delta E \le H(\mathbf{q}, \mathbf{p}) \le E} \mathrm{d}^{3N}q\,\mathrm{d}^{3N}p$$

直接追踪 $N \sim 10^{23}$ 个粒子的微观轨道既无可能也无必要。Gibbs 引入**系综（ensemble）**思想：设想大量宏观条件完全相同的系统副本，各自处于某个相容微观态，用系综的统计平均代替单系统在观测时间内的时间平均。描述孤立系统 $(E, V, N)$ 的系综称为**微正则系综（microcanonical ensemble）**，它建立在统计力学唯一的基本公设之上：

> **等概率先验假设（Postulate of Equal A Priori Probabilities）**：对于处于宏观平衡态的孤立系统，所有与宏观约束 $(E, V, N)$ 相容的可及微观态出现的概率完全相等。

用公式表达，对量子系统有：

$$p_r = \begin{cases} \dfrac{1}{\Omega(E, V, N)}, & E - \Delta E \le E_r \le E \\ 0, & \text{其他} \end{cases}$$

对经典系统，相空间概率密度 $\rho(\mathbf{q}, \mathbf{p})$ 在能量壳内为常数，壳外为零。任意宏观可观测量 $A$ 的平衡期望值即微正则平均 $\langle A \rangle = \sum_r p_r A_r$。

### 与 Liouville 定理的相容性及其边界

这一先验假设并非任意猜测，它必须与底层的微观动力学相容——如果系统在 $t=0$ 处于微正则分布，随着时间演化它必须保持不变（成为**定态分布**）。在哈密顿力学中（见[理论力学书第 9 章](../../classical-mechanics/docs/09-hamilton-equations-poisson-brackets.md)），相空间概率密度 $\rho(\mathbf{q}, \mathbf{p}, t)$ 遵循 **Liouville 方程**：

$$\frac{\mathrm{d}\rho}{\mathrm{d}t} = \frac{\partial \rho}{\partial t} + \{\rho, H\} = 0$$

其中 $\{A, B\} = \sum_i \left(\frac{\partial A}{\partial q_i}\frac{\partial B}{\partial p_i} - \frac{\partial A}{\partial p_i}\frac{\partial B}{\partial q_i}\right)$ 为 Poisson 括号。Liouville 定理表明相空间流像不可压缩流体一样保持相体积不变。对于微正则分布，$\rho$ 仅通过哈密顿量 $H(\mathbf{q}, \mathbf{p})$ 依赖于相空间坐标，即 $\rho = \rho(H)$，因此：

$$\{\rho(H), H\} = \frac{\mathrm{d}\rho}{\mathrm{d}H}\{H, H\} = 0 \implies \frac{\partial \rho}{\partial t} = 0$$

在量子力学中，密度算符 $\hat{\rho}$ 满足 von Neumann 方程 $\mathrm{i}\hbar\,\frac{\partial \hat{\rho}}{\partial t} = [\hat{H}, \hat{\rho}]$；微正则密度算符 $\hat{\rho} = \frac{1}{\Omega}\sum_{r \in \text{shell}} \lvert \Psi_r\rangle\langle\Psi_r\rvert$ 是 $\hat{H}$ 的函数，显然与 $\hat{H}$ 对易，故同样严格定态。

必须保持清醒的是：**Liouville 定理只证明了微正则分布是定态（相容性），并未证明任意非平衡初态必然演化到微正则分布**。任何仅依赖于其他守恒量（如总角动量）的函数 $\rho(H, \mathbf{L})$ 也是定态。为什么真实多体孤立系统在宏观测量下表现得如同服从等概率先验假设？这涉及经典各态历经与混合、高维测度集中（典型性）以及量子本征态热化假说（ETH），我们把这一深层辩护留给第 18 章。本章把等概率先验假设作为公理，考察它能推导出何等惊人的宏观物理。

## 3. Boltzmann 熵与热力学极限下的定义等价性

在微正则系综中，我们直接给出熵的微观定义——**Boltzmann 熵**：

$$\boxed{S(E, V, N) \equiv k_B \ln \Omega(E, V, N)}$$

为什么必须取对数？考虑两个彼此无相互作用（或弱相互作用）的独立系统 $1$ 和 $2$。合并后的复合系统可及微观态数是两者的**乘积**：$\Omega_{\mathrm{tot}} = \Omega_1 \cdot \Omega_2$。而热力学熵是**广延量**，复合系统总熵必须是两者之**和**：$S_{\mathrm{tot}} = S_1 + S_2$。在连续函数中，将乘法映射为加法的唯一形式就是对数函数 $S = k_B \ln \Omega$，而 Boltzmann 常数 $k_B \approx 1.380649 \times 10^{-23}\,\mathrm{J\cdot K^{-1}}$ 仅仅负责把无量纲的信息/计数对数换算为传统温标下的热力学熵单位。

### 能量壳厚度与相空间总体积的等价性

上述定义看似存在一个恼人的模糊性：$\Omega(E, V, N; \Delta E)$ 显式依赖于人为选取的能量壳厚度 $\Delta E$！此外，文献中常用三种不同的计数方式定义微正则熵：

1. **薄能量壳态数**：$\Omega(E, \Delta E) = \Sigma(E) - \Sigma(E - \Delta E) \approx g(E)\Delta E$，其中 $g(E) = \frac{\partial \Sigma}{\partial E}$ 为态密度；
2. **相空间累积体积（能量不超过 $E$ 的总态数）**：$\Sigma(E) = \frac{1}{h^{3N}}\int_{H \le E}\mathrm{d}^{3N}q\,\mathrm{d}^{3N}p$；
3. **等能面面积**：$\omega(E) = g(E)\,\epsilon_0$（乘以任意固定常数能量标度 $\epsilon_0$ 使其无量纲）。

在宏观多体系统的**热力学极限**（$N \to \infty$，$E/N = \varepsilon$、$V/N = v$ 保持有限常数）下，这三种定义给出的单位粒子熵完全一致，差异仅为 $O(\ln N / N)$！证明如下：

首先利用广延系统的标度特征。在 $f \sim N \gg 1$ 维相空间中，累积态数 $\Sigma(E)$ 随能量呈超高次幂（或指数型）增长，典型地表现为 $\Sigma(E) \propto E^{\alpha N}$（例如 $N$ 个三维经典单原子理想气体有 $\alpha = 3/2$；一般广延系统满足 $\ln\Sigma(E) = N s_\Sigma(\varepsilon, v)$，其中 $\partial s_\Sigma / \partial \varepsilon = 1/(k_B T) \equiv \beta \gt 0$ 为 $O(1)$ 强度量）。

对任意满足 $0 \lt \Delta E \ll E$ 的能量壳，将 $\ln\Sigma(E - \Delta E)$ 在 $E$ 附近作 Taylor 展开：

$$\ln\Sigma(E - \Delta E) = \ln\Sigma(E) - \frac{\partial \ln\Sigma}{\partial E}\Delta E + O\!\left(\frac{(\Delta E)^2}{N \varepsilon^2}\right) = \ln\Sigma(E) - \beta\,\Delta E + O\!\left(\frac{(\Delta E)^2}{N \varepsilon^2}\right)$$

取指数即得 $\Sigma(E - \Delta E) \approx \Sigma(E)\,e^{-\beta\,\Delta E}$，从而能量壳内的微观态数为：

$$\Omega(E, \Delta E) = \Sigma(E) - \Sigma(E - \Delta E) \approx \Sigma(E)\left(1 - e^{-\beta\,\Delta E}\right)$$

考察两种常见量级的壳层厚度：

- 若 $\Delta E \gg k_B T$（例如实验能量分辨 $\Delta E \sim 10^{-6} E \sim 10^{-6} N k_B T$，仍远小于 $E$ 但远大于单粒子热能 $k_B T$），则 $e^{-\beta\,\Delta E} \sim e^{-10^{-6} N}$ 趋于零，几乎**全部**相空间体积都挤在能量面下极薄的一层壳内，$\Omega(E, \Delta E)$ 与 $\Sigma(E)$ 几乎相等！
- 若取极薄的微观壳层 $\Delta E \ll k_B T$（只要 $\Delta E$ 不随 $N$ 指数衰减，例如 $\Delta E \sim \varepsilon N^{-k}$ 为任意多项式量级），展开 $1 - e^{-\beta\Delta E} \approx \beta\,\Delta E$，得：

$$\Omega(E, \Delta E) \approx (\beta\,\Delta E)\,\Sigma(E) = g(E)\,\Delta E$$

对两边取对数并乘以 $k_B$，比较单位粒子的壳层熵 $s_\Omega = S_\Omega / N$ 与体积熵 $s_\Sigma = S_\Sigma / N$：

$$\frac{S_\Omega - S_\Sigma}{N k_B} = \frac{1}{N}\ln(\beta\,\Delta E) = O\!\left(\frac{\ln N}{N}\right) \xrightarrow{N \to \infty} 0$$

具体地，对 $\Sigma(E) \propto E^{\alpha N}$，有 $\beta = \alpha N / E$，故：

$$\frac{S_\Omega - S_\Sigma}{N k_B} = \frac{1}{N}\ln\!\left(\frac{\alpha N\,\Delta E}{E}\right) = O\!\left(\frac{\ln N}{N}\right)$$

当 $N \sim 10^{23}$ 时，$\ln N / N \sim 5 \times 10^{-22}$。无论把 $\Delta E$ 放宽或缩窄 $10^{10}$ 倍，抑或直接用累积体积 $\Sigma(E)$ 代替薄壳 $\Omega(E, \Delta E)$，热力学熵的有效数字在前二十位之内丝毫不受影响。这一数学奇迹的几何根源与[第 6 章](06-probability-and-counting.md)的高维球体结论一脉相承：**高维球体的几乎全部体积都贴在球面附近极薄的外壳里**。

| 统计量定义 | 表达式 | 与薄壳熵 $S_\Omega$ 的单粒子偏差 | 适用场合 |
| :--- | :--- | :--- | :--- |
| 薄壳态数 $\Omega(E,\Delta E)$ | $\Sigma(E) - \Sigma(E-\Delta E)$ | $0$（基准） | 通用微正则定义，量子/经典皆宜 |
| 累积体积 $\Sigma(E)$ | $\int_{H \le E} \mathrm{d}\Gamma / h^{3N}$ | $O(\ln N / N)$ | 经典理想气体等无上界能谱的计算 |
| 态密度 $g(E)\epsilon_0$ | $(\partial\Sigma/\partial E)\epsilon_0$ | $O(\ln N / N)$ | 解析计算与 Legendre 变换（正则系综） |

（注：对于能谱有上界的系统如后文自旋模型，高能区 $\partial\Sigma/\partial E$ 随 $E$ 下降，此时必须使用能量壳态数 $\Omega(E,\Delta E)$ 而不能用累积体积 $\Sigma(E)$。）

## 4. 两子系统的弱接触：温度、压强、化学势的微观导出与熵增原理

现在我们检验 Boltzmann 熵 $S = k_B \ln \Omega$ 是否真的就是[第 3 章](03-second-law-entropy.md)的现象热力学熵。关键实验是把两个宏观子系统放到一起接触。

### 热接触与温度的微观定义

考虑一个总能量 $E$ 固定的孤立复合系统，它由子系统 $1$ 与子系统 $2$ 通过刚性不可渗透的导热壁（固定 $V_1, V_2, N_1, N_2$）**弱热接触**而成。“弱接触”指界面相互作用能 $E_{\mathrm{int}}$ 相对体能量可忽略（$E_{\mathrm{int}} \ll E_1, E_2$，因界面粒子数 $\propto N^{2/3}$ 而体粒子数 $\propto N$），但足以在两子系统间传递能量。于是总能量近似严格可加：

$$E_1 + E_2 = E$$

固定能量分配 $(E_1, E_2)$ 时，子系统 $1$ 有 $\Omega_1(E_1)$ 个微观态，子系统 $2$ 有 $\Omega_2(E - E_1)$ 个微观态，复合系统处于该宏观能量分配下的微观态数为：

$$\Omega_{\mathrm{tot}}(E; E_1) = \Omega_1(E_1)\,\Omega_2(E - E_1)$$

解除绝热隔板、允许能量自由交换后，整个孤立复合系统的总可及微观态数是所有允许能量分配之和：

$$\Omega_{\mathrm{tot}}(E) = \sum_{E_1} \Omega_1(E_1)\,\Omega_2(E - E_1)$$

由等概率先验假设，复合系统出现某一特定能量分配 $E_1$ 的概率正比于该分配的微观态数：

$$P(E_1) = \frac{\Omega_1(E_1)\,\Omega_2(E - E_1)}{\Omega_{\mathrm{tot}}(E)}$$

对宏观系统，$\Omega_1(E_1) \sim e^{O(N_1)}$ 随 $E_1$ 极陡上升，$\Omega_2(E - E_1) \sim e^{O(N_2)}$ 随 $E_1$ 极陡下降，二者的乘积必然在某个**最概然能量** $E_1^*$（相应 $E_2^* = E - E_1^*$）处形成一座极其尖锐的孤峰。求峰顶位置等价于最大化对数 $\ln[\Omega_1(E_1)\Omega_2(E - E_1)] = \frac{1}{k_B}[S_1(E_1) + S_2(E - E_1)]$：

$$\left.\frac{\partial}{\partial E_1}\Bigl(\ln \Omega_1(E_1) + \ln \Omega_2(E - E_1)\Bigr)\right\rvert_{E_1 = E_1^*} = 0$$

利用 $\frac{\partial E_2}{\partial E_1} = -1$ 并在两边同乘 $k_B$，直接推出热平衡条件：

$$\left(\frac{\partial S_1}{\partial E_1}\right)_{V_1, N_1}\Big\rvert_{E_1^*} = \left(\frac{\partial S_2}{\partial E_2}\right)_{V_2, N_2}\Big\rvert_{E_2^*}$$

这个条件在形式上与热力学第零定律完全吻合：存在一个仅由各自内部状态决定的强度量，热平衡时两子系统的该强度量相等。对照第 3 章的热力学基本方程 $\mathrm{d}S = \frac{1}{T}\mathrm{d}E + \frac{P}{T}\mathrm{d}V - \frac{\mu}{T}\mathrm{d}N$，我们正式定义**微观绝对温度** $T$（及逆温度 $\beta$）：

$$\boxed{\frac{1}{T} \equiv \left(\frac{\partial S}{\partial E}\right)_{V, N} = k_B \left(\frac{\partial \ln \Omega}{\partial E}\right)_{V, N}, \qquad \beta \equiv \frac{1}{k_B T} = \left(\frac{\partial \ln \Omega}{\partial E}\right)_{V, N}}$$

为了检验最概然峰有多尖锐，把总熵 $S_{\mathrm{tot}}(E_1) \equiv S_1(E_1) + S_2(E - E_1)$ 在 $E_1^*$ 附近展开到二阶（令 $\delta E_1 \equiv E_1 - E_1^*$）：

$$S_{\mathrm{tot}}(E_1) = S_1(E_1^*) + S_2(E_2^*) + \frac{1}{2}\left[\left(\frac{\partial^2 S_1}{\partial E_1^2}\right)_* + \left(\frac{\partial^2 S_2}{\partial E_2^2}\right)_*\right](\delta E_1)^2 + \cdots$$

注意到对任意满足 $C_V \equiv (\partial E / \partial T)_{V,N} \gt 0$ 的热稳定系统，有：

$$\left(\frac{\partial^2 S}{\partial E^2}\right)_{V, N} = \frac{\partial}{\partial E}\left(\frac{1}{T}\right) = -\frac{1}{T^2}\left(\frac{\partial T}{\partial E}\right)_{V, N} = -\frac{1}{T^2 C_V} \lt 0$$

因此一阶驻点确实是严格极大值，且能量分布呈 Gaussian 峰：

$$P(E_1) \propto \exp\!\left[-\frac{(\delta E_1)^2}{2\sigma_E^2}\right], \qquad \frac{1}{\sigma_E^2} = \frac{1}{k_B T^2}\left(\frac{1}{C_{V,1}} + \frac{1}{C_{V,2}}\right)$$

因为热容是广延量 $C_V \propto N$，能量涨落的标准差 $\sigma_E \propto \sqrt{N}$，而平均能量 $E_1^* \propto N$，所以**相对能量涨落**为：

$$\frac{\sigma_E}{E_1^*} \propto \frac{1}{\sqrt{N}} \sim 10^{-12} \quad (N \sim 10^{23})$$

这同时解释了为什么微正则求和 $\sum_{E_1}$ 可以直接用最大项代替：用 Gaussian 积分估算总态数，$\Omega_{\mathrm{tot}}(E) \approx \Omega_1(E_1^*)\Omega_2(E_2^*)\cdot\frac{\sqrt{2\pi}\,\sigma_E}{\Delta E}$，取对数后得：

$$S_{\mathrm{tot}}(E) = S_1(E_1^*) + S_2(E_2^*) + k_B \ln\!\left(\frac{\sqrt{2\pi}\,\sigma_E}{\Delta E}\right)$$

末项仅为 $O(k_B \ln N)$，与 $O(N k_B)$ 的主项相比完全可以忽略，从而严格恢复了热力学熵的可加性 $S_{\mathrm{tot}}(E) = S_1(E_1^*) + S_2(E_2^*)$。

### 力学接触、化学接触与热力学基本方程

若进一步释放隔板的约束：允许隔板无摩擦移动以交换体积（$V_1 + V_2 = V$），并允许粒子穿透隔板以交换粒子（$N_1 + N_2 = N$），则平衡态对应 $S_1(E_1, V_1, N_1) + S_2(E - E_1, V - V_1, N - N_1)$ 对三个独立广延变量 $(E_1, V_1, N_1)$ 同时取极大值：

$$\left(\frac{\partial S_1}{\partial E_1}\right)_{V,N} = \left(\frac{\partial S_2}{\partial E_2}\right)_{V,N}, \qquad \left(\frac{\partial S_1}{\partial V_1}\right)_{E,N} = \left(\frac{\partial S_2}{\partial V_2}\right)_{E,N}, \qquad \left(\frac{\partial S_1}{\partial N_1}\right)_{E,V} = \left(\frac{\partial S_2}{\partial N_2}\right)_{E,V}$$

将态函数 $S(E, V, N)$ 全微分：

$$\mathrm{d}S = \left(\frac{\partial S}{\partial E}\right)_{V,N}\mathrm{d}E + \left(\frac{\partial S}{\partial V}\right)_{E,N}\mathrm{d}V + \left(\frac{\partial S}{\partial N}\right)_{E,V}\mathrm{d}N$$

与现象热力学基本方程 $\mathrm{d}E = T\,\mathrm{d}S - P\,\mathrm{d}V + \mu\,\mathrm{d}N$（即 $\mathrm{d}S = \frac{1}{T}\mathrm{d}E + \frac{P}{T}\mathrm{d}V - \frac{\mu}{T}\mathrm{d}N$）逐项比对，立得**微观压强**与**微观化学势**的定义：

$$\boxed{\frac{1}{T} = \left(\frac{\partial S}{\partial E}\right)_{V,N}, \qquad \frac{P}{T} = \left(\frac{\partial S}{\partial V}\right)_{E,N}, \qquad -\frac{\mu}{T} = \left(\frac{\partial S}{\partial N}\right)_{E,V}}$$

在热平衡（$T_1 = T_2$）基础上，上述三个偏导数相等分别自动还原为力学平衡 $P_1 = P_2$ 与化学平衡 $\mu_1 = \mu_2$。至此，第一部分现象热力学的全部状态方程与基本关系都可以从单个函数 $\Omega(E, V, N)$ 中“求导榨取”出来。

### 熵增原理的统计解释

现在看热量流动的方向与热力学第二定律的微观起源。设两子系统初始处于各自平衡态，温度 $T_1 \gt T_2 \gt 0$，即 $\left(\frac{\partial S_1}{\partial E_1}\right) \lt \left(\frac{\partial S_2}{\partial E_2}\right)$。接通热接触后，若子系统 $1$ 放出微小能量 $\delta Q \gt 0$ 给子系统 $2$（$\mathrm{d}E_1 = -\delta Q$，$\mathrm{d}E_2 = +\delta Q$），总熵变为：

$$\mathrm{d}S_{\mathrm{tot}} = \left(\frac{1}{T_2} - \frac{1}{T_1}\right)\delta Q \gt 0$$

这意味着微观态数按因子 $\exp(\mathrm{d}S_{\mathrm{tot}} / k_B)$ 暴增！一般地，对任意孤立系统，在 $t=0$ 撤除某项内部约束（如打开热开关、抽去气体隔板）时，原本被锁在受限宏观态（微观态数 $\Omega_{\mathrm{init}}$）的系统突然获得全部开放相空间（总态数 $\Omega_{\mathrm{final}} = \sum_{\text{all}} \Omega \ge \Omega_{\mathrm{init}}$），因此平衡后的最终熵必满足：

$$S_{\mathrm{final}} = k_B \ln \Omega_{\mathrm{final}} \ge k_B \ln \Omega_{\mathrm{init}} = S_{\mathrm{init}}$$

这就是**熵增原理的统计本质**：系统并不是被某种神秘的“熵力”推向平衡态，而是在等概率漫游可及相空间时，绝大多数微观态都挤在最大熵的宏观态里。偏离平衡态、使总熵减少 $\Delta S \lt 0$ 的自发涨落并非在力学上绝对禁止，其出现概率为：

$$P(\Delta S) \sim \exp\!\left(\frac{\Delta S}{k_B}\right)$$

即便总熵只减少区区 $\lvert \Delta S \rvert = 10^{-10}\,\mathrm{J/K}$（远低于宏观仪器的分辨极限），也有 $\Delta S / k_B \approx -7 \times 10^{12}$，其发生概率约 $e^{-7 \times 10^{12}}$，在千亿倍宇宙年龄内也绝无可能目睹。宏观的“确定性不可逆”正是微观“压倒性概率”的伪装（关于微观时间反演对称性与宏观时间之箭的深层佯谬，将在第 19 章彻底剖析）。

## 5. 完整算例：二能级顺磁体、Schottky 峰与负绝对温度

为了把微正则方法落到实处，同时打破对温度符号的日常直觉，我们完整求解一个无需任何近似就能数清微观态的典范模型——**二能级理想顺磁体**。

### 模型设定与精确熵 $S(E)$

考虑由 $N$ 个固定在晶格格点上（因而**可分辨**）、彼此无相互作用的自旋-$1/2$ 磁矩构成的孤立系统，置于匀强外磁场 $B \gt 0$ 中。每个磁矩大小为 $\mu_0$，沿磁场方向的投影只能取两个量子态：

- 与磁场同向（低能态 $\uparrow$）：单自旋能量 $-\epsilon$；
- 与磁场反向（高能态 $\downarrow$）：单自旋能量 $+\epsilon$，其中 $\epsilon \equiv \mu_0 B \gt 0$，能级间距为 $2\epsilon$。

设处于低能态的自旋数为 $N_\uparrow$，高能态的自旋数为 $N_\downarrow = N - N_\uparrow$。系统的总能量严格有上下界：

$$E = (N_\downarrow - N_\uparrow)\epsilon = (N - 2N_\uparrow)\epsilon \in [-N\epsilon,\; +N\epsilon]$$

引入无量纲单自旋能量 $u \equiv \frac{E}{N\epsilon} \in [-1, 1]$，可直接反解出两能级的占有数：

$$N_\uparrow = \frac{N}{2}(1 - u), \qquad N_\downarrow = \frac{N}{2}(1 + u)$$

由于格点可分辨，总能量为 $E$ 的微观态数即从 $N$ 个格点中选出 $N_\uparrow$ 个向上的组合数：

$$\Omega(E, N) = \binom{N}{N_\uparrow} = \frac{N!}{N_\uparrow!\,N_\downarrow!}$$

在热力学极限 $N \gg 1$（且 $N_\uparrow, N_\downarrow \gg 1$）下，使用[第 6 章](06-probability-and-counting.md)的 Stirling 公式 $\ln n! = n\ln n - n + O(\ln n)$，计算 Boltzmann 熵：

$$\begin{aligned}
\frac{S(E, N)}{k_B} &= \ln N! - \ln N_\uparrow! - \ln N_\downarrow! \\
&\approx N\ln N - N_\uparrow \ln N_\uparrow - N_\downarrow \ln N_\downarrow \\
&= -N_\uparrow \ln\frac{N_\uparrow}{N} - N_\downarrow \ln\frac{N_\downarrow}{N}
\end{aligned}$$

代入 $u = E / (N\epsilon)$，得到精确到大 $N$ 主项的熵函数：

$$\boxed{S(E, N) = -N k_B \left[\frac{1 - u}{2}\ln\frac{1 - u}{2} + \frac{1 + u}{2}\ln\frac{1 + u}{2}\right], \qquad u = \frac{E}{N\epsilon}}$$

考察 $S(E)$ 的整体形态：

- 在基态 $u = -1$（$E = -N\epsilon$，全部自旋 $\uparrow$）和最高激发态 $u = +1$（$E = +N\epsilon$，全部自旋 $\downarrow$）处，$\Omega = 1$，$S = 0$；
- 在 $u = 0$（$E = 0$，$N_\uparrow = N_\downarrow = N/2$）处，组合数达到最大，熵取得极大值 $S_{\max} = N k_B \ln 2$；
- $S(E)$ 关于 $E = 0$ 严格对称，呈上凸拱形（$\partial^2 S / \partial E^2 \lt 0$ 恒成立），在 $E \lt 0$ 区间斜率为正，在 $E \gt 0$ 区间斜率为负！

### 微观温度 $T(E)$、磁化强度与 Schottky 热容峰

直接应用微观温度定义 $\frac{1}{T} = \left(\frac{\partial S}{\partial E}\right)_N = \frac{1}{N\epsilon}\frac{\partial S}{\partial u}$：

$$\frac{1}{T} = \frac{k_B}{2\epsilon}\ln\!\left(\frac{1 - u}{1 + u}\right) = \frac{k_B}{2\epsilon}\ln\!\left(\frac{N_\uparrow}{N_\downarrow}\right)$$

反解占有数比值，立刻看到著名的 Boltzmann 分布从微正则计数中自然涌现：

$$\frac{N_\downarrow}{N_\uparrow} = \exp\!\left(-\frac{2\epsilon}{k_B T}\right) = e^{-2\beta\epsilon}$$

由此解出无量纲能量 $u$、总内能 $E(T)$ 及总磁化强度 $M(T) = \mu_0(N_\uparrow - N_\downarrow) = -E / B$：

$$\boxed{E(T) = -N\epsilon\tanh\!\left(\frac{\epsilon}{k_B T}\right), \qquad M(T) = N\mu_0\tanh\!\left(\frac{\mu_0 B}{k_B T}\right)}$$

在高温弱场极限 $\mu_0 B \ll k_B T$ 下，$\tanh x \approx x$，给出著名的 **Curie 定律** $M \approx \frac{N\mu_0^2 B}{k_B T}$；而在低温强场极限 $\mu_0 B \gg k_B T$ 下，$M \to N\mu_0$ 达到饱和。

进一步对温度求导，得到定外场热容 $C_B \equiv \left(\frac{\partial E}{\partial T}\right)_B$（记 $x \equiv \frac{\epsilon}{k_B T}$）：

$$\boxed{C_B(T) = N k_B \left(\frac{\epsilon}{k_B T}\right)^2 \frac{1}{\cosh^2\!\left(\dfrac{\epsilon}{k_B T}\right)} = N k_B x^2\,\mathrm{sech}^2(x)}$$

这一标志性的驼峰曲线称为 **Schottky 热容峰（Schottky anomaly）**，它是任何存在有限能隙且能谱有上界的二能级（或少数离散能级）系统的共同指纹：

- **低温指数冻结**（$k_B T \ll \epsilon$，即 $x \gg 1$）：$\cosh x \approx \frac{1}{2}e^x$，故 $C_B \approx 4 N k_B \left(\frac{\epsilon}{k_B T}\right)^2 e^{-2\epsilon/(k_B T)} \to 0$。热涨落能量远小于激发能隙 $2\epsilon$，自旋几乎被冻死在基态，无法吸热。
- **高温幂律衰减**（$k_B T \gg \epsilon$，即 $x \ll 1$）：$\cosh x \approx 1$，故 $C_B \approx N k_B \left(\frac{\epsilon}{k_B T}\right)^2 \propto T^{-2} \to 0$。由于能谱封顶，高温下上下两能级已趋于等概率饱和（$N_\uparrow \approx N_\downarrow$），系统丧失了继续储存能量的空间。
- **峰值特征**：令 $\frac{\mathrm{d}}{\mathrm{d}x}(x^2\,\mathrm{sech}^2 x) = 2x\,\mathrm{sech}^2 x\,(1 - x\tanh x) = 0$，解超越方程 $x_*\tanh x_* = 1$ 得 $x_* \approx 1.200$，即峰值出现在 $k_B T_{\mathrm{peak}} \approx 0.834\,\epsilon$（约为能隙 $2\epsilon$ 的 $0.417$ 倍），峰值高度为 $C_{B,\max} = N k_B (x_*^2 - 1) \approx 0.439\,N k_B$。实验上在顺磁盐或掺杂晶体的低温比热测量中，Schottky 峰直接揭示了微观能级分裂 $\Delta = 2\epsilon$ 的大小。

### 粒子数反转与负绝对温度

回看前面导出的温度公式 $\frac{1}{T} = \frac{k_B}{2\epsilon}\ln\!\left(\frac{N_\uparrow}{N_\downarrow}\right)$，最令人震动的推论出现在高能半区 $E \gt 0$（即 $u \in (0, 1]$）：此时高能态粒子数多于低能态（$N_\downarrow \gt N_\uparrow$，称为**粒子数反转**），熵随能量的斜率为负，从而出现了**负绝对温度（negative absolute temperature）** $T \lt 0$！

为什么普通理想气体绝不会出现负温度？因为普通粒子的平动动能 $p^2/(2m)$ 没有上界，只要往系统里注能，动量空间的可及体积就永无止境地膨胀，$\partial S / \partial E$ 恒为正。实现负绝对温度必须同时满足两个苛刻条件：

1. **能谱存在严格上界**（如自旋系统的磁能被锁定在 $[-N\epsilon, +N\epsilon]$）；
2. **子系统与外界无上界自由度的热绝缘时间足够长**：在真实晶体中，核自旋之间的自旋-自旋弛豫时间 $\tau_2 \sim 10^{-5}\,\mathrm{s}$ 远小于自旋与晶格声子（动能无上界）的自旋-晶格弛豫时间 $\tau_1 \sim \text{数分钟}$。1951 年 Purcell 与 Pound 利用极速反转外磁场的方法，在 LiF 晶体的核自旋子系统中首次实验制备出了可维持数分钟的负自旋温度平衡态。

关于负温度，最关键的物理澄清是：**负温度比 $+\infty$ 更热，绝不是比 $0\,\mathrm{K}$ 更冷！**

从以下两个角度看，这一点毫无歧义：

1. **冷度参数 $\beta = 1/(k_B T)$ 的单调性**：随着系统能量 $E$ 从最低 $-N\epsilon$ 单调升高至最高 $+N\epsilon$，真正连续光滑、单调递减的物理量是逆温度 $\beta = \frac{1}{k_B}\left(\frac{\partial S}{\partial E}\right)_N$，它平滑穿过零点：

$$\beta:\; +\infty \;\longrightarrow\; 0^+ \;\longrightarrow\; 0 \;\longrightarrow\; 0^- \;\longrightarrow\; -\infty$$

而把 $\beta$ 取倒数写成开尔文温标 $T = 1/(k_B \beta)$ 时，在能量中点 $E = 0$ 处人为制造了一次奇点跳变：

$$T:\; +0\,\mathrm{K} \;\longrightarrow\; +\infty \;\;(\text{穿过 } \beta=0 \text{ 跳变})\;\; -\infty \;\longrightarrow\; -0\,\mathrm{K}$$

因此从“最冷”到“最热”的严格能量排序是：$+0\,\mathrm{K} \prec +300\,\mathrm{K} \prec +\infty \prec -\infty \prec -300\,\mathrm{K} \prec -0\,\mathrm{K}$。

2. **热流方向的严格判据**：将处于负温度 $T_1 \lt 0$ 的自旋系统与任意处于正温度 $T_2 \gt 0$ 的普通物体弱热接触，按热力学第二定律，总熵变必须非负：

$$\mathrm{d}S_{\mathrm{tot}} = \left(\frac{1}{T_1} - \frac{1}{T_2}\right)\mathrm{d}E_1 \ge 0$$

由于 $\frac{1}{T_1} \lt 0$ 且 $-\frac{1}{T_2} \lt 0$，括号内严格为负，故必有 $\mathrm{d}E_1 \lt 0$！也就是说，**热量永远自发地从负温度系统流向正温度系统**（从 $T_1 = -10\,\mathrm{K}$ 流向 $T_2 = +10^6\,\mathrm{K}$）。负温度系统向外界放热时，自身能量向 $E = 0$ 靠拢，微观态数反而**增大**（熵增），同时接收热量的正温度系统也熵增，双方皆大欢喜。这一现象不仅完全服从微正则统计力学，还从反面印证了：比起 $T$，$\beta = 1/(k_B T)$ 才是更为基本的统计温度坐标。

## 小结

- **一条公设**：孤立平衡系统满足等概率先验假设，$p_r = 1/\Omega(E, V, N)$；它与 Liouville 方程（及 von Neumann 方程）定态条件相容，但深层的热化机制需留待第 18 章。
- **一个定义**：Boltzmann 熵 $S(E, V, N) = k_B \ln \Omega(E, V, N)$。在热力学极限下，薄能量壳态数 $\Omega(E, \Delta E)$ 与相空间累积体积 $\Sigma(E)$（对无上界能谱）给出一致的单位粒子熵，偏差仅 $O(\ln N / N)$。
- **三组微观偏导**：由两子系统弱接触的最概然峰条件 $\delta(S_1 + S_2) = 0$ 直接推出：
  $$\frac{1}{T} = \left(\frac{\partial S}{\partial E}\right)_{V,N}, \qquad \frac{P}{T} = \left(\frac{\partial S}{\partial V}\right)_{E,N}, \qquad -\frac{\mu}{T} = \left(\frac{\partial S}{\partial N}\right)_{E,V}$$
  同时证明了相对能量涨落 $\sigma_E / E \propto 1/\sqrt{N}$，为熵增原理给出了高维组合概率的微观解释。
- **通向下游的接口**：微正则系综概念最纯粹，但直接计算固定总能量的受限组合数 $\Omega(E, V, N)$ 往往非常棘手。下一章（第 8 章）将把本章的“两子系统热接触”推向极限——让子系统 $2$ 成为无限大热库，自然诞生计算威力无比强大的**正则系综**与 Boltzmann 因子 $e^{-\beta E_r}$；而本章顺磁体的 Schottky 峰与量子能级统计则是[凝聚态书第 2 章](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)与磁学专题的直接前奏。

## 自检问题

**1.** 已知三维空间中 $N$ 个无相互作用经典单原子分子的相空间累积态数满足 $\Sigma(E, V, N) = C(V, N)\,E^{3N/2}$（$C$ 与 $E$ 无关）。设薄壳态数为 $\Omega(E, \Delta E) = \Sigma(E) - \Sigma(E - \Delta E)$（$0 \lt \Delta E \ll E$）。(a) 若取极其狭窄的壳层厚度 $\Delta E = E / N^{10}$，估算 $N = 10^{23}$ 时壳层熵 $S_\Omega$ 与体积熵 $S_\Sigma$ 的相对误差 $\lvert S_\Sigma - S_\Omega \rvert / S_\Sigma$；(b) 求使壳层内恰好包含 $99.9\%$ 全部相空间体积所需的相对厚度 $\Delta E / E$。

<details markdown="1">
<summary>点击显示答案</summary>

**(a)** 由 $\Sigma(E) = C E^{3N/2}$，薄壳态数与总体积之比为：

$$\frac{\Omega(E, \Delta E)}{\Sigma(E)} = 1 - \left(1 - \frac{\Delta E}{E}\right)^{3N/2}$$

当 $\Delta E / E = N^{-10}$ 时，指数因子 $\frac{3N}{2}\frac{\Delta E}{E} = \frac{3}{2}N^{-9} \ll 1$，做一阶二项展开：

$$\frac{\Omega(E, \Delta E)}{\Sigma(E)} \approx \frac{3N}{2}\frac{\Delta E}{E} = \frac{3}{2}N^{-9}$$

两边取对数并乘以 $k_B$，得两种熵之差：

$$S_\Omega - S_\Sigma = k_B \ln\!\left(\frac{3}{2}N^{-9}\right) = k_B \ln\frac{3}{2} - 9 k_B \ln N \approx -9 k_B \ln N$$

对于宏观气体，总熵量级为 $S_\Sigma \sim N k_B$。取 $N = 10^{23}$（$\ln N \approx 53$），相对误差为：

$$\frac{\lvert S_\Sigma - S_\Omega \rvert}{S_\Sigma} \sim \frac{9 \ln N}{N} \approx \frac{9 \times 53}{10^{23}} \approx 4.8 \times 10^{-21}$$

即使把能量壳压缩到总能量的 $10^{-230}$ 倍，熵的相对偏差仍只有 $10^{-21}$ 量级。

**(b)** 要求 $\Omega(E, \Delta E) / \Sigma(E) = 0.999$，即：

$$\left(1 - \frac{\Delta E}{E}\right)^{3N/2} = 10^{-3}$$

因为 $N \gg 1$ 且 $\Delta E / E \ll 1$，利用 $\ln(1 - x) \approx -x$：

$$-\frac{3N}{2}\frac{\Delta E}{E} \approx \ln(10^{-3}) = -3\ln 10 \implies \frac{\Delta E}{E} \approx \frac{2\ln 10}{N} \approx \frac{4.61}{N}$$

对 $N = 10^{23}$，只需厚度为 $\Delta E / E \approx 4.6 \times 10^{-23}$ 的极薄表层，就囊括了 $99.9\%$ 的全部相空间微观态！

</details>

**2.** 考虑两个弱热接触的宏观子系统 $1$ 和 $2$，总能量 $E = E_1 + E_2$ 固定，平衡能量分配为 $(E_1^*, E_2^*)$。利用热力学恒等式 $\left(\frac{\partial^2 S}{\partial E^2}\right)_{V,N} = -\frac{1}{T^2 C_V}$，证明：(a) 平衡点为总微观态数极大值的充分必要条件是 $\frac{1}{C_{V,1}} + \frac{1}{C_{V,2}} \gt 0$（注意：这甚至允许某一小系统的热容为负，只要大热库的正热容足够小？请辨析符号！）；(b) 当子系统 $2$ 成为无限大热库（$C_{V,2} \to +\infty$）时，证明子系统 $1$ 的能量均方涨落满足 $\langle (\delta E_1)^2 \rangle = k_B T^2 C_{V,1}$。

<details markdown="1">
<summary>点击显示答案</summary>

**(a)** 将 $\ln[\Omega_1(E_1)\Omega_2(E - E_1)] = \frac{1}{k_B}[S_1(E_1) + S_2(E - E_1)]$ 在平衡点 $E_1^*$ 处作二阶 Taylor 展开（令 $\delta E_1 = E_1 - E_1^*$，一阶导数由 $T_1 = T_2 = T$ 消去）：

$$\ln\frac{\Omega_1(E_1)\Omega_2(E - E_1)}{\Omega_1(E_1^*)\Omega_2(E_2^*)} \approx \frac{1}{2 k_B}\left[\left(\frac{\partial^2 S_1}{\partial E_1^2}\right)_* + \left(\frac{\partial^2 S_2}{\partial E_2^2}\right)_*\right](\delta E_1)^2$$

由 $\frac{\partial S}{\partial E} = \frac{1}{T}$，再次对 $E$ 求偏导：

$$\left(\frac{\partial^2 S}{\partial E^2}\right)_{V,N} = -\frac{1}{T^2}\left(\frac{\partial T}{\partial E}\right)_{V,N} = -\frac{1}{T^2 C_V}$$

代入上式得到：

$$\ln\frac{P(E_1)}{P(E_1^*)} \approx -\frac{1}{2 k_B T^2}\left(\frac{1}{C_{V,1}} + \frac{1}{C_{V,2}}\right)(\delta E_1)^2$$

平衡点为极大值（局部稳定）当且仅当二次项系数为负，即：

$$\frac{1}{C_{V,1}} + \frac{1}{C_{V,2}} \gt 0$$

符号辨析：若两者皆有 $C_V \gt 0$，条件显然满足。但若子系统 $1$ 具有负热容（例如自引力恒星或黑洞，$C_{V,1} \lt 0$），则稳定条件变为 $\frac{1}{C_{V,2}} \gt \frac{1}{\lvert C_{V,1} \rvert}$，即要求周围环境的热容足够**小**（$0 \lt C_{V,2} \lt \lvert C_{V,1} \rvert$）才能稳定平衡；把负热容系统放进无限大热库（$C_{V,2} \to \infty$）反而是热力不稳定的！

**(b)** 由上述 Gaussian 分布 $P(\delta E_1) \propto \exp\!\left[-\frac{(\delta E_1)^2}{2\sigma_E^2}\right]$，直接读出能量方差：

$$\langle (\delta E_1)^2 \rangle = \sigma_E^2 = k_B T^2 \left(\frac{1}{C_{V,1}} + \frac{1}{C_{V,2}}\right)^{-1} = k_B T^2 \frac{C_{V,1} C_{V,2}}{C_{V,1} + C_{V,2}}$$

当子系统 $2$ 成为无限大热库（$C_{V,2} \to +\infty$）且 $C_{V,1} \gt 0$ 时，立得：

$$\langle (\delta E_1)^2 \rangle = k_B T^2 C_{V,1}$$

这正是第 8 章正则系综的涨落–响应核心公式。

</details>

**3.** 单原子经典理想气体的微正则熵具有形式 $S(E, V, N) = N k_B \left[\ln\!\left(\frac{V}{N}\right) + \frac{3}{2}\ln\!\left(\frac{E}{N}\right) + s_0\right]$（$s_0$ 为与 $E, V, N$ 无关的常数）。直接利用本章的三个微观偏导数定义，推导：(a) 内能 $E(T)$；(b) 物态方程 $P(T, V, N)$；(c) 化学势 $\mu(T, V, N)$，并验证 Euler 广延关系 $E = TS - PV + \mu N$。

<details markdown="1">
<summary>点击显示答案</summary>

先将熵展开为显式依赖 $E, V, N$ 的形式：

$$S(E, V, N) = N k_B \left(\ln V + \frac{3}{2}\ln E - \frac{5}{2}\ln N + s_0\right)$$

**(a)** 对 $E$ 求偏导得温度：

$$\frac{1}{T} = \left(\frac{\partial S}{\partial E}\right)_{V,N} = \frac{3 N k_B}{2 E} \implies E = \frac{3}{2} N k_B T$$

**(b)** 对 $V$ 求偏导得压强：

$$\frac{P}{T} = \left(\frac{\partial S}{\partial V}\right)_{E,N} = \frac{N k_B}{V} \implies PV = N k_B T$$

**(c)** 对 $N$ 求偏导得化学势：

$$-\frac{\mu}{T} = \left(\frac{\partial S}{\partial N}\right)_{E,V} = k_B \left(\ln V + \frac{3}{2}\ln E - \frac{5}{2}\ln N + s_0\right) + N k_B \left(-\frac{5}{2N}\right) = \frac{S}{N} - \frac{5}{2} k_B$$

整理得：

$$\mu = \frac{5}{2} k_B T - \frac{TS}{N} = -k_B T \left[\ln\!\left(\frac{V}{N}\right) + \frac{3}{2}\ln\!\left(\frac{3}{2} k_B T\right) + s_0 - \frac{5}{2}\right]$$

**验证 Euler 关系**：将 $PV = N k_B T$ 与 $\mu N = \frac{5}{2} N k_B T - TS$ 代入右端：

$$TS - PV + \mu N = TS - N k_B T + \left(\frac{5}{2} N k_B T - TS\right) = \frac{3}{2} N k_B T = E$$

等式严格成立，这正是 $S(E, V, N)$ 为一次齐次函数（广延量）的数学体现。

</details>

**4.** 考虑由 $N$ 个可分辨、同频率 $\omega$ 的一维量子谐振子组成的孤立 Einstein 固体，忽略零点能，总能量为 $E = q\,\hbar\omega$（非负整数 $q$ 为总能量子数）。(a) 写出微观态数 $\Omega(N, q)$；(b) 在 $N \gg 1$、$q \gg 1$ 下求微正则熵 $S(E, N)$；(c) 导出内能 $E(T)$，检验高温极限 $k_B T \gg \hbar\omega$ 下的经典能量均分定理，并说明该系统为何不可能出现负温度。

<details markdown="1">
<summary>点击显示答案</summary>

**(a)** 问题等价于把 $q$ 个全同能量子分配到 $N$ 个可分辨谐振子中（允许每个振子分得 $0$ 个）。由隔板法（$q$ 个球与 $N - 1$ 块隔板的排列）：

$$\Omega(N, q) = \binom{q + N - 1}{q} = \frac{(q + N - 1)!}{q!\,(N - 1)!}$$

**(b)** 当 $N \gg 1$、$q \gg 1$ 时，$N - 1 \approx N$，用 Stirling 公式 $\ln n! \approx n\ln n - n$：

$$\begin{aligned}
\frac{S}{k_B} &= \ln\Omega \approx (q + N)\ln(q + N) - (q + N) - q\ln q + q - N\ln N + N \\
&= (q + N)\ln(q + N) - q\ln q - N\ln N
\end{aligned}$$

将 $q = E / (\hbar\omega)$ 代入即得 $S(E, N)$。

**(c)** 利用 $\frac{1}{T} = \left(\frac{\partial S}{\partial E}\right)_N = \frac{1}{\hbar\omega}\frac{\partial S}{\partial q}$：

$$\frac{1}{T} = \frac{k_B}{\hbar\omega}\Bigl[\ln(q + N) + 1 - \ln q - 1\Bigr] = \frac{k_B}{\hbar\omega}\ln\!\left(1 + \frac{N}{q}\right) = \frac{k_B}{\hbar\omega}\ln\!\left(1 + \frac{N\hbar\omega}{E}\right)$$

反解内能 $E(T)$：

$$1 + \frac{N\hbar\omega}{E} = \exp\!\left(\frac{\hbar\omega}{k_B T}\right) \implies E(T) = \frac{N\hbar\omega}{\exp\!\left(\dfrac{\hbar\omega}{k_B T}\right) - 1}$$

在高温极限 $k_B T \gg \hbar\omega$ 下，令 $x = \hbar\omega/(k_B T) \ll 1$，展开 $e^x - 1 \approx x$，立得 $E(T) \approx N k_B T$，即每个一维谐振子平均能量为 $k_B T$（动能、势能各占 $\frac{1}{2} k_B T$），精确回归经典能量均分定理。

**为何无负温度**：谐振子能级 $n\hbar\omega$ 没有上界（$q \in [0, +\infty)$），对一切有限正能量 $E \gt 0$，恒有 $1 + \frac{N\hbar\omega}{E} \gt 1$，因此 $\frac{1}{T} = \frac{k_B}{\hbar\omega}\ln\!\left(1 + \frac{N\hbar\omega}{E}\right) \gt 0$ 严格成立，绝不会出现 $T \lt 0$。

</details>

**5.** 设有一个处于负绝对温度 $T_H \lt 0$ 的大自旋热源，和一个处于正温度 $T_C \gt 0$ 的大普通热源。(a) 设想一台循环热机仅从负温度热源吸热 $Q_H \gt 0$ 并将其全额转化为对外机械功 $W = Q_H$（不向任何其他热源排热），计算宇宙总熵变 $\Delta S_{\mathrm{tot}}$，说明为何这并不违背热力学第二定律的统计本质；(b) 检验相反的两种循环装置——①仅从正温度热源 $T_C \gt 0$ 吸热 $Q \gt 0$ 全额做功，②不消耗外界功而把热量 $Q \gt 0$ 从 $T_C \gt 0$ 传向 $T_H \lt 0$——并由此总结 Kelvin–Planck 表述在推广到负温度时应如何修正。

<details markdown="1">
<summary>点击显示答案</summary>

**(a)** 热机走完一个完整循环，自身熵变 $\Delta S_{\mathrm{eng}} = 0$；对外输出的机械功 $W$ 不携带熵。负温度热源放出热量 $Q_H \gt 0$，其内能变化 $\Delta E_H = -Q_H \lt 0$，故其熵变为：

$$\Delta S_H = \frac{\Delta E_H}{T_H} = -\frac{Q_H}{T_H} = +\frac{Q_H}{\lvert T_H \rvert} \gt 0$$

因此宇宙总熵变：

$$\Delta S_{\mathrm{tot}} = \Delta S_H = \frac{Q_H}{\lvert T_H \rvert} \gt 0$$

这完全满足统计熵增原理 $\Delta S_{\mathrm{tot}} \ge 0$！物理图像非常直观：负温度自旋系统处于高能粒子数反转态（低熵有序态），抽走热量使其能量向 $E = 0$ 下降，自旋排列变得更混乱（微观态数增多），因此无需借助低温冷源排热即可一边增熵一边把全部热量转化为功。

**(b)** 对装置①（从 $T_C \gt 0$ 吸热 $Q \gt 0$ 全额做功）：

$$\Delta S_{\mathrm{tot}} = \frac{-Q}{T_C} \lt 0$$

违背第二定律，严格禁止。

对装置②（无功将 $Q \gt 0$ 从 $T_C \gt 0$ 传向 $T_H \lt 0$）：正温热源失热 $\Delta E_C = -Q$，负温热源得热 $\Delta E_H = +Q$，总熵变为：

$$\Delta S_{\mathrm{tot}} = \frac{-Q}{T_C} + \frac{+Q}{T_H} = -Q\left(\frac{1}{T_C} + \frac{1}{\lvert T_H \rvert}\right) \lt 0$$

同样严格禁止！相反，热量从 $T_H \lt 0$ 自发流向 $T_C \gt 0$ 时 $\Delta S_{\mathrm{tot}} = +Q\left(\frac{1}{\lvert T_H \rvert} + \frac{1}{T_C}\right) \gt 0$，这正是负温度比正温度更热的体现。

**结论**：传统 Kelvin–Planck 表述（“不能从单一热源吸热全额做功”）隐含了热源处于**正绝对温度** $T \gt 0$ 的前提；而 Clausius 表述（“热量不能自发从冷传热”，按冷度 $\beta = 1/(k_B T)$ 排序）以及总熵增判据 $\Delta S_{\mathrm{tot}} \ge 0$ 在正、负温度区均普遍成立。在负温度区，Kelvin–Planck 表述的对称禁止命题是：“不能将外界机械功全部转化为热量排入单一负温度热源而不产生其他变化”（因为那会使 $\Delta S_H = +W / T_H \lt 0$）。

</details>

## 参考

- Daniel V. Schroeder, *An Introduction to Thermal Physics*, Chapter 2 (The Second Law: Two-State Systems, Einstein Model, Interacting Systems, Entropy) & Chapter 3 (Interactions and Implications: Temperature, Paramagnetism, Mechanical/Diffusive Equilibrium)
- R. K. Pathria & Paul D. Beale, *Statistical Mechanics* (3rd/4th ed.), Chapter 1 & Chapter 2 (The Microcanonical Ensemble, Liouville's Theorem, Phase Space)
- Herbert B. Callen, *Thermodynamics and an Introduction to Thermostatistics* (2nd ed.), Chapter 15 (Statistical Mechanics in the Entropy Representation)
- N. F. Ramsey, *Thermodynamics and Statistical Mechanics at Negative Absolute Temperatures*, Phys. Rev. **103**, 20 (1956)
- 上游笔记：[第 3 章：第二定律与熵](03-second-law-entropy.md)、[第 6 章：概率与计数](06-probability-and-counting.md)、[理论力学书第 9 章：Hamilton 方程与 Poisson 括号](../../classical-mechanics/docs/09-hamilton-equations-poisson-brackets.md)
- 下游接口：第 8 章（正则系综）、第 18 章（平衡从何而来：各态历经与 ETH）、第 19 章（不可逆性与时间之箭）、[凝聚态书第 2 章：晶格振动与声子](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)
