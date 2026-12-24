# 量子统计：Fermi–Dirac 与 Bose–Einstein 分布及其基本应用

> 路线图位置：第 2 部分（统计力学基础）· 第 12 章
> 前置知识：[第 9 章](09-classical-ideal-gas.md)（热德布罗意波长 $\lambda_T$ 与量子简并判据 $n\lambda_T^3 \ll 1$）、[第 10 章](10-grand-canonical-ensemble.md)（巨正则系综、逸度 $z = e^{\beta\mu}$、巨势 $\Phi_G = -k_B T \ln\mathcal{Z} = -PV$）、[第 11 章](11-quantum-ensembles-density-matrix.md)（量子系综与正则/巨正则密度算符）；量子力学书[全同粒子](../../quantum-mechanics/docs/05s-identical-particles.md)与[Fermi–Dirac 分布的逻辑地基](../../quantum-mechanics/docs/09s-fermi-dirac-derivation.md)（分工：09s 讨论"凭什么"，本篇正面推演热力学函数并投入定量计算）。
> 学习目标：在占据数表象下完成理想量子气体巨配分函数的严格因子化 $\mathcal{Z} = \prod_\alpha \mathcal{Z}_\alpha$，正面导出 Fermi–Dirac 分布、Bose–Einstein 分布、巨势与占据数涨落 $\langle(\Delta n_\alpha)^2\rangle = \langle n_\alpha\rangle(1 \mp \langle n_\alpha\rangle)$；由高温低密度展开导出退化极限与第一阶量子统计交换修正（第二位力系数 $B_2$）；证明理想量子气体的普适物态方程 $PV = \frac{2}{3}U$ 与 $PV = \frac{1}{3}U$；完成简并费米气体的零温费米能、费米简并压 $P_0 = \frac{2}{5}n\varepsilon_F$（白矮星对抗引力的微观来源）与低温 Sommerfeld 展开（线性电子比热 $C_V \propto T$），为下游凝聚态物理做好计算地基。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**将全同粒子的对称化公设装入巨正则系综，全局粒子数约束 $\sum_\alpha n_\alpha = N$ 被化学势 $\mu$ 彻底解除，理想量子气体的多体巨配分函数瞬间因子化为彼此独立的单轨道乘积 $\mathcal{Z} = \prod_\alpha \mathcal{Z}_\alpha$：费米子只允许 $n_\alpha \in \{0, 1\}$、玻色子允许 $n_\alpha = 0, 1, 2, \dots$，这一步代数分叉直接生出分母上的 $\pm 1$、相反方向的占据数涨落（反聚束 vs 聚束）与相反符号的统计交换修正（有效排斥 vs 有效吸引），并在低温下分别将费米子压成对抗引力的简并费米海、把玻色子推向宏观凝聚。**

## 2. 占据数表象与巨配分函数的完美因子化

### 2.1 为何必须用巨正则系综

考虑体积为 $V$ 中的无相互作用全同量子粒子（理想量子气体）。单粒子哈密顿量的完备本征态以指标 $\alpha$（包含动量/轨道量子数及自旋投影 $m_s$）标记，对应单粒子能级为 $\varepsilon_\alpha$。按[量子力学书 05s](../../quantum-mechanics/docs/05s-identical-particles.md)与[09s](../../quantum-mechanics/docs/09s-fermi-dirac-derivation.md)建立的 Fock 空间语言，多体系统的一个正交归一基态完全由各单粒子态上的**占据数**列表 $\{n_\alpha\} = (n_1, n_2, \dots)$ 唯一指定（全同粒子不可分辨，交换粒子不产生新态）。在此表象下，总哈密顿量与总粒子数算符同时对角：

$$\hat{H} = \sum_\alpha \varepsilon_\alpha \hat{n}_\alpha, \qquad \hat{N} = \sum_\alpha \hat{n}_\alpha, \qquad E(\{n_\alpha\}) = \sum_\alpha n_\alpha \varepsilon_\alpha, \qquad N(\{n_\alpha\}) = \sum_\alpha n_\alpha.$$

若强行在正则系综中计算 $N$ 粒子配分函数 $Z_N = \sum_{\{n_\alpha\}}^{\prime} \exp\left(-\beta \sum_\alpha n_\alpha \varepsilon_\alpha\right)$，求和上的撇号代表硬性全局约束 $\sum_\alpha n_\alpha = N$，它把所有单粒子轨道死死耦合在一起，无法逐轨道独立求和。

切入[第 10 章](10-grand-canonical-ensemble.md)的巨正则系综与[第 11 章](11-quantum-ensembles-density-matrix.md)的巨正则密度算符 $\hat{\rho} = \mathcal{Z}^{-1} e^{-\beta(\hat{H} - \mu\hat{N})}$ 后，难题迎刃而解：对总粒子数 $N = 0, 1, 2, \dots$ 求和恰好**释放了全局约束**，每个单粒子轨道 $\alpha$ 的占据数 $n_\alpha$ 得以在其允许值集合内完全独立地遍历：

$$\mathcal{Z}(T, V, \mu) = \mathrm{Tr}\,e^{-\beta(\hat{H} - \mu\hat{N})} = \sum_{n_1}\sum_{n_2}\cdots \prod_\alpha e^{-\beta(\varepsilon_\alpha - \mu) n_\alpha} = \prod_\alpha \left[\sum_{n_\alpha} \left(z e^{-\beta\varepsilon_\alpha}\right)^{n_\alpha}\right] \equiv \prod_\alpha \mathcal{Z}_\alpha,$$

其中 $z \equiv e^{\beta\mu}$ 为逸度。理想量子气体的多体问题至此彻底约化为一系列互不耦合的**单轨道子系统**。

### 2.2 费米子与玻色子的单轨道巨配分函数

对称化公设对两类全同粒子给出截然不同的占据数取值域：

**（1）费米子（半整数自旋，Pauli 不相容原理）**：$n_\alpha \in \{0, 1\}$，求和仅两项，对任意实数 $\mu \in (-\infty, +\infty)$ 恒收敛：

$$\mathcal{Z}_\alpha^{(\mathrm{FD})} = 1 + z e^{-\beta\varepsilon_\alpha} = 1 + e^{-\beta(\varepsilon_\alpha - \mu)}.$$

**（2）玻色子（整数自旋，占据数无上限）**：$n_\alpha \in \{0, 1, 2, \dots\}$，求和为无穷几何级数：

$$\mathcal{Z}_\alpha^{(\mathrm{BE})} = \sum_{n_\alpha = 0}^{\infty} \left(z e^{-\beta\varepsilon_\alpha}\right)^{n_\alpha} = \frac{1}{1 - z e^{-\beta\varepsilon_\alpha}} = \frac{1}{1 - e^{-\beta(\varepsilon_\alpha - \mu)}}.$$

几何级数收敛要求对**一切**轨道 $\alpha$ 满足 $z e^{-\beta\varepsilon_\alpha} \lt 1$，即化学势必须严格低于最低单粒子能级 $\varepsilon_0$：

$$\mu \lt \varepsilon_0 \qquad (\text{若取 } \varepsilon_0 = 0, \text{ 则 } \mu \lt 0,\; 0 \lt z \lt 1).$$

以下全文统一采用**上号对应 Fermi–Dirac（FD）、下号对应 Bose–Einstein（BE）**的记号约定。将 $\mathcal{Z} = \prod_\alpha \mathcal{Z}_\alpha$ 取对数，立即写出理想量子气体的巨配分函数对数与巨势 $\Phi_G = -k_B T\ln\mathcal{Z} = -PV$：

$$\boxed{\;\ln\mathcal{Z} = \pm \sum_\alpha \ln\!\left(1 \pm z e^{-\beta\varepsilon_\alpha}\right), \qquad \Phi_G(T, V, \mu) = -PV = \mp k_B T \sum_\alpha \ln\!\left(1 \pm e^{-\beta(\varepsilon_\alpha - \mu)}\right)\;}$$

## 3. Fermi–Dirac 与 Bose–Einstein 分布及占据数涨落

### 3.1 平均占据数、内能与熵

利用 $\ln\mathcal{Z} = \sum_\alpha \ln\mathcal{Z}_\alpha$，把单粒子能级 $\varepsilon_\alpha$ 暂时视作独立参量求偏导，即得轨道 $\alpha$ 的平均占据数：

$$\langle n_\alpha \rangle = \frac{1}{\mathcal{Z}_\alpha}\sum_{n_\alpha} n_\alpha e^{-\beta(\varepsilon_\alpha - \mu) n_\alpha} = -\frac{1}{\beta}\frac{\partial \ln\mathcal{Z}_\alpha}{\partial \varepsilon_\alpha} = \frac{z e^{-\beta\varepsilon_\alpha}}{1 \pm z e^{-\beta\varepsilon_\alpha}}.$$

分子分母同除以 $z e^{-\beta\varepsilon_\alpha} = e^{-\beta(\varepsilon_\alpha - \mu)}$，即正面导出两大基本量子统计分布：

$$\boxed{\;\langle n_\alpha \rangle_{\mathrm{FD}} = \frac{1}{e^{\beta(\varepsilon_\alpha - \mu)} + 1}, \qquad \langle n_\alpha \rangle_{\mathrm{BE}} = \frac{1}{e^{\beta(\varepsilon_\alpha - \mu)} - 1}\;}$$

由此立即写出系统的平均总粒子数与平均内能：

$$N \equiv \langle \hat{N} \rangle = \sum_\alpha \langle n_\alpha \rangle = \sum_\alpha \frac{1}{e^{\beta(\varepsilon_\alpha - \mu)} \pm 1}, \qquad U \equiv \langle \hat{H} \rangle = \sum_\alpha \varepsilon_\alpha \langle n_\alpha \rangle = \sum_\alpha \frac{\varepsilon_\alpha}{e^{\beta(\varepsilon_\alpha - \mu)} \pm 1}.$$

在给定 $(T, V, N)$ 时，第一个方程隐式地唯一确定了化学势 $\mu(T, V, N)$；随后代入第二个方程与巨势公式即可求得全部热力学量。此外，由 $S = -\left(\partial \Phi_G / \partial T\right)_{V,\mu}$ 直接化简（完整推导见自检问题 2），可得两类量子气体的统计熵统一表达式：

$$S = -k_B \sum_\alpha \Big[\langle n_\alpha \rangle \ln \langle n_\alpha \rangle \pm \left(1 \mp \langle n_\alpha \rangle\right)\ln\left(1 \mp \langle n_\alpha \rangle\right)\Big].$$

对费米子（上号），$S_{\mathrm{FD}} = -k_B \sum_\alpha \left[\langle n_\alpha \rangle \ln \langle n_\alpha \rangle + (1 - \langle n_\alpha \rangle)\ln(1 - \langle n_\alpha \rangle)\right]$，正是每个轨道以概率 $\langle n_\alpha \rangle$ 被占、以概率 $1 - \langle n_\alpha \rangle$ 空置的二元 Shannon 熵之和；当 $\langle n_\alpha \rangle \in \{0, 1\}$ 时每项均归零，天然满足热力学第三定律。

### 3.2 占据数涨落：费米反聚束 vs 玻色聚束

再对 $\varepsilon_\alpha$ 求一次偏导（等价于对 $\mu$ 求导），即可算出单轨道占据数的方差：

$$\langle (\Delta n_\alpha)^2 \rangle \equiv \langle n_\alpha^2 \rangle - \langle n_\alpha \rangle^2 = -\frac{1}{\beta}\frac{\partial \langle n_\alpha \rangle}{\partial \varepsilon_\alpha} = \frac{e^{\beta(\varepsilon_\alpha - \mu)}}{\left(e^{\beta(\varepsilon_\alpha - \mu)} \pm 1\right)^2}.$$

利用 $e^{\beta(\varepsilon_\alpha - \mu)} = \langle n_\alpha \rangle^{-1} \mp 1$，立刻化为极其简洁的标志性公式：

$$\boxed{\;\langle (\Delta n_\alpha)^2 \rangle = \langle n_\alpha \rangle \left(1 \mp \langle n_\alpha \rangle\right)\;}$$

这个公式揭示了**即使粒子间毫无物理相互作用，量子统计本身也会制造强关联**：

- **经典 Poisson 基准**（$\langle n_\alpha \rangle \ll 1$）：$1 \mp \langle n_\alpha \rangle \to 1$，方差等于均值 $\langle (\Delta n_\alpha)^2 \rangle \simeq \langle n_\alpha \rangle$，对应彼此独立的经典质点计数。
- **费米子反聚束（antibunching，亚泊松涨落）**：$\langle (\Delta n_\alpha)^2 \rangle_{\mathrm{FD}} = \langle n_\alpha \rangle(1 - \langle n_\alpha \rangle) \lt \langle n_\alpha \rangle$。Pauli 原理阻止两个费米子挤入同一轨道，从而显著压制涨落；在零温费米海内部（$\langle n_\alpha \rangle = 1$）或外部（$\langle n_\alpha \rangle = 0$），涨落彻底消失，只有费米面附近 $\langle n_\alpha \rangle \sim 1/2$ 的薄层才存在涨落。
- **玻色子聚束（bunching，超泊松涨落）**：$\langle (\Delta n_\alpha)^2 \rangle_{\mathrm{BE}} = \langle n_\alpha \rangle(1 + \langle n_\alpha \rangle) \gt \langle n_\alpha \rangle$。一个态里已有 $n_\alpha$ 个玻色子时，下一个玻色子落入该态的几率反而被对称化因子增强（如光学中的受激辐射与 Hanbury Brown–Twiss 光子聚束实验）。更惊人的是，当 $\mu \to \varepsilon_0^-$ 使基态占据数 $\langle n_0 \rangle \gg 1$ 时，相对涨落 $\sqrt{\langle(\Delta n_0)^2\rangle}/\langle n_0 \rangle = \sqrt{1 + \langle n_0 \rangle^{-1}} \to 1$ 竟不随 $\langle n_0 \rangle$ 增大而衰减——这是巨正则系综中 **Bose–Einstein 凝聚**（第 14 章）即将发生的直接信号。

| 统计类型 | 粒子自旋与占据数 | 平均占据数 $\langle n_\alpha \rangle$ | 占据数方差 $\langle(\Delta n_\alpha)^2\rangle$ | 化学势范围 | 统计涨落特征 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Fermi–Dirac（FD） | 半整数；$n_\alpha \in \{0, 1\}$ | $\dfrac{1}{e^{\beta(\varepsilon_\alpha - \mu)} + 1}$ | $\langle n_\alpha\rangle(1 - \langle n_\alpha\rangle)$ | $-\infty \lt \mu \lt +\infty$ | 亚泊松 / 反聚束 |
| Bose–Einstein（BE） | 整数；$n_\alpha = 0, 1, 2, \dots$ | $\dfrac{1}{e^{\beta(\varepsilon_\alpha - \mu)} - 1}$ | $\langle n_\alpha\rangle(1 + \langle n_\alpha\rangle)$ | $\mu \lt \varepsilon_0$ | 超泊松 / 聚束 |
| Maxwell–Boltzmann（MB） | 稀薄极限；$\langle n_\alpha \rangle \ll 1$ | $e^{-\beta(\varepsilon_\alpha - \mu)}$ | $\langle n_\alpha\rangle$ | $-\beta\mu \gg 1$ | 泊松 / 无关联 |

## 4. 高温低密度极限与第一阶量子统计交换修正

### 4.1 连续谱积分与热德布罗意波长

考虑宏观大盒 $V = L^3$ 中的三维非相对论理想量子气体，色散关系 $\varepsilon(\mathbf{k}) = \frac{\hbar^2 k^2}{2m}$，自旋简并度 $g_s = 2s + 1$。在热力学极限下，按周期边界条件将离散轨道求和转为动量/能量积分（注：对玻色气体当 $\mu \to 0^-$ 时需把 $\mathbf{k} = \mathbf{0}$ 基态单独提出，本节在非简并区 $z \ll 1$ 暂不涉及凝聚）：

$$\sum_\alpha (\cdots) \;\longrightarrow\; g_s \frac{V}{(2\pi)^3} \int \mathrm{d}^3 k\,(\cdots) = \int_0^\infty g(\varepsilon)\,(\cdots)\,\mathrm{d}\varepsilon,$$

其中三维非相对论单粒子**态密度**（density of states）为

$$g(\varepsilon) = g_s \frac{V}{4\pi^2} \left(\frac{2m}{\hbar^2}\right)^{3/2} \sqrt{\varepsilon}.$$

令无量纲变量 $x \equiv \beta\varepsilon = \frac{\varepsilon}{k_B T}$，并复用[第 9 章](09-classical-ideal-gas.md)的热德布罗意波长 $\lambda_T \equiv \frac{h}{\sqrt{2\pi m k_B T}} = \sqrt{\frac{2\pi\hbar^2}{m k_B T}}$，注意到系数恰好整理为

$$\frac{V}{4\pi^2}\left(\frac{2m k_B T}{\hbar^2}\right)^{3/2} = \frac{V}{\lambda_T^3} \cdot \frac{2}{\sqrt{\pi}}.$$

于是压强（$PV = k_B T\ln\mathcal{Z}$）与粒子数密度 $n = N/V$ 可写为统一的积分形式：

$$\frac{P}{k_B T} = \pm \frac{g_s}{\lambda_T^3} \frac{2}{\sqrt{\pi}} \int_0^\infty \sqrt{x} \ln\!\left(1 \pm z e^{-x}\right)\mathrm{d}x, \qquad n = \frac{g_s}{\lambda_T^3} \frac{2}{\sqrt{\pi}} \int_0^\infty \frac{\sqrt{x}}{z^{-1} e^x \pm 1}\,\mathrm{d}x.$$

### 4.2 逸度展开与第二位力系数 $B_2$

在高温低密度极限 $z = e^{\beta\mu} \ll 1$ 下，对数与分母可按 $z e^{-x} \ll 1$ 作幂级数展开：

$$\pm \ln\!\left(1 \pm z e^{-x}\right) = \sum_{\ell=1}^{\infty} (\mp 1)^{\ell - 1} \frac{z^\ell}{\ell} e^{-\ell x}, \qquad \frac{1}{z^{-1} e^x \pm 1} = \sum_{\ell=1}^{\infty} (\mp 1)^{\ell - 1} z^\ell e^{-\ell x}.$$

逐项积分利用 $\frac{2}{\sqrt{\pi}} \int_0^\infty \sqrt{x}\,e^{-\ell x}\,\mathrm{d}x = \frac{2}{\sqrt{\pi}}\frac{\Gamma(3/2)}{\ell^{3/2}} = \ell^{-3/2}$，立刻得到用多对数函数表达的严格级数：

$$\frac{P}{k_B T} = \frac{g_s}{\lambda_T^3}\left(z \mp \frac{z^2}{2^{5/2}} + \frac{z^3}{3^{5/2}} \mp \cdots\right), \qquad n = \frac{g_s}{\lambda_T^3}\left(z \mp \frac{z^2}{2^{3/2}} + \frac{z^3}{3^{3/2}} \mp \cdots\right).$$

**零阶项（经典极限）**：只保留 $\ell = 1$ 项时，无论费米子还是玻色子均给出 $n \simeq \frac{g_s}{\lambda_T^3} z$ 与 $P \simeq n k_B T$。由此可见 $z \ll 1$ 与[第 9 章](09-classical-ideal-gas.md)的经典判据 $n\lambda_T^3 / g_s \ll 1$ 完全等价，化学势退化为 $\mu \simeq k_B T \ln(n\lambda_T^3 / g_s) \lt 0$，占据数退化为 Maxwell–Boltzmann 分布 $\langle n_\alpha \rangle \simeq z e^{-\beta\varepsilon_\alpha}$。

**一阶量子修正（位力展开）**：记小参数 $y \equiv \frac{n\lambda_T^3}{g_s} \ll 1$。将密度方程 $y = z \mp \frac{z^2}{2^{3/2}} + O(z^3)$ 反解至二阶，得

$$z = y \pm \frac{y^2}{2^{3/2}} + O(y^3).$$

代入压强级数 $\frac{P}{k_B T} = \frac{g_s}{\lambda_T^3}\left(z \mp \frac{z^2}{2^{5/2}} + O(z^3)\right)$，利用 $\frac{1}{2^{3/2}} - \frac{1}{2^{5/2}} = \frac{1}{2^{5/2}}$，消去逸度 $z$ 后得到物态方程的位力展开：

$$\boxed{\;\frac{P}{n k_B T} = 1 + B_2(T)\, n + O\!\left((n\lambda_T^3)^2\right), \qquad B_2(T) = \pm \frac{\lambda_T^3}{2^{5/2} g_s}\;}$$

对于无自旋（或自旋完全极化，$g_s = 1$）粒子，第二位力系数即 $B_2 = \pm \frac{\lambda_T^3}{2^{5/2}}$；存在 $g_s$ 重自旋简并时分母多出因子 $g_s$，物理原因一目了然——量子交换对称性只作用于**同一自旋态**的全同粒子之间，故每组分有效密度是 $n / g_s$。

这一结果的物理含义极为深刻：**尽管粒子之间完全没有电磁或核力相互作用，量子全同性依然产生了有效统计相互作用**：

- **费米子（$B_2 \gt 0$）**：同温度、同密度下压强**高于**经典理想气体，表现为**有效排斥**（Pauli 排斥力抑制了两粒子波包在 $\lambda_T$ 尺度内的空间交叠）；
- **玻色子（$B_2 \lt 0$）**：同温度、同密度下压强**低于**经典理想气体，表现为**有效吸引**（对称化波函数增强了两粒子在 $\lambda_T$ 尺度内靠拢的几率）。

从路径积分或二体密度矩阵的角度看，这种纯统计效应等价于粒子间存在一个随温度变化的 Uhlenbeck–Gropper 有效统计势 $v_{\mathrm{stat}}(r) = -k_B T \ln\!\left(1 \mp e^{-2\pi r^2 / \lambda_T^2}\right)$，力程恰好就是热德布罗意波长 $\lambda_T$。

## 5. 理想量子气体的普适物态方程：$PV = \frac{2}{3}U$ 与 $PV = \frac{1}{3}U$

虽然理想量子气体的 $P(T, n)$ 与 $U(T, n)$ 各自包含复杂的非初等积分，但压强与内能密度之比却满足一个**惊人简洁且完全独立于统计类型与温度**的精确恒等式。

考虑 $d$ 维空间中具有幂律色散关系 $\varepsilon(p) = A p^s$（$A, s \gt 0$）的理想量子气体。动量空间半径 $p$ 内的体积正比于 $p^d \propto \varepsilon^{d/s}$，因此单粒子态密度必具幂律形式

$$g(\varepsilon) = C V \varepsilon^{\frac{d}{s} - 1},$$

其中 $C$ 为仅依赖 $d, s, A, \hbar, g_s$ 的常数。将 $g(\varepsilon)$ 代入巨势公式 $PV = -\Phi_G$，并对能量做一次分部积分：

$$PV = \pm k_B T C V \int_0^\infty \varepsilon^{\frac{d}{s} - 1} \ln\!\left(1 \pm z e^{-\beta\varepsilon}\right)\mathrm{d}\varepsilon = \pm k_B T C V \left[\frac{s}{d}\varepsilon^{\frac{d}{s}}\ln\!\left(1 \pm z e^{-\beta\varepsilon}\right)\right]_0^\infty - \left(\pm k_B T C V\right)\frac{s}{d}\int_0^\infty \varepsilon^{\frac{d}{s}} \frac{\mp \beta z e^{-\beta\varepsilon}}{1 \pm z e^{-\beta\varepsilon}}\,\mathrm{d}\varepsilon.$$

因为 $d/s \gt 0$，边界项在 $\varepsilon = 0$ 处消失，在 $\varepsilon \to \infty$ 处被 $e^{-\beta\varepsilon}$ 指数压死。第二项中正负号与 $k_B T \beta = 1$ 全部精确抵消，留下

$$PV = \frac{s}{d} \int_0^\infty \varepsilon \left(C V \varepsilon^{\frac{d}{s} - 1}\right) \frac{1}{z^{-1} e^{\beta\varepsilon} \pm 1}\,\mathrm{d}\varepsilon = \frac{s}{d} U.$$

取三维空间 $d = 3$，立刻得到物理中最常用的两条普适物态方程：

$$\boxed{\;PV = \frac{2}{3} U \quad \left(\text{三维非相对论},\;\varepsilon = \frac{p^2}{2m},\; s = 2\right), \qquad PV = \frac{1}{3} U \quad \left(\text{三维极端相对论},\;\varepsilon = c p,\; s = 1\right)\;}$$

**为什么 $\pm$ 号完全消失？** 可以从绝热标度变换直接看穿本质：将容器线性放大 $L \to \lambda L$（$V \to \lambda^d V$）同时保持所有轨道的占据数 $\{n_\alpha\}$ 不变（从而严格保持熵 $S$ 与粒子数 $N$ 不变），则各允许波矢按 $k_\alpha \to \lambda^{-1} k_\alpha$ 缩放，每条单粒子能级按 $\varepsilon_\alpha \to \lambda^{-s}\varepsilon_\alpha$ 缩放，总内能必然满足 $U(\lambda^d V, S, N) = \lambda^{-s} U(V, S, N)$，即 $U \propto V^{-s/d}$。由热力学关系 $P = -\left(\partial U / \partial V\right)_{S, N} = \frac{s}{d}\frac{U}{V}$，立得 $PV = \frac{s}{d}U$。

这一论证不依赖任何分布函数细节，因此 $PV = \frac{s}{d}U$ 对**费米子、玻色子、经典粒子在任意温度与任意简并度下均严格成立**——包括下两章的极端相对论光子气体（$P = \frac{1}{3}u$）以及低于临界温度的 Bose–Einstein 凝聚相（基态 $\varepsilon_0 = 0$ 对 $U$ 与 $P$ 的贡献均为零）。

## 6. 简并费米气体：费米能、简并压与低温 Sommerfeld 展开

高温极限下量子气体向经典靠拢；真正展现量子统计威力的是低温高密度的**简并区**（$n\lambda_T^3 \gg 1$）。本节为[凝聚态书第 3 章（金属自由电子气）](../../condensed-matter/docs/03-free-electron-gas.md)铺好全部热力学计算地基，以三维自旋-$1/2$ 费米气体（$g_s = 2$，如金属传导电子、白矮星电子气、中子星中子气）为标准模型展开。

### 6.1 零温费米海与费米简并压 $P_0 = \frac{2}{5}n\varepsilon_F$

在绝对零度 $T \to 0$（$\beta \to \infty$）下，Fermi–Dirac 分布退化为锐利的 Heaviside 阶跃函数：

$$f(\varepsilon) \equiv \frac{1}{e^{\beta(\varepsilon - \mu)} + 1} \;\xrightarrow{T \to 0}\; \Theta(\varepsilon_F - \varepsilon) = \begin{cases} 1, & \varepsilon \lt \varepsilon_F, \\ 0, & \varepsilon \gt \varepsilon_F, \end{cases}$$

其中零温化学势 $\varepsilon_F \equiv \mu(T = 0)$ 称为**费米能**（Fermi energy）。由于 Pauli 原理禁止多个电子挤入基态，电子被迫自下而上逐级填满动量空间中半径为 $k_F$（$\varepsilon_F = \frac{\hbar^2 k_F^2}{2m}$）的实心球——即**费米海**（Fermi sea）。

代入 $g_s = 2$ 的三维态密度 $g(\varepsilon) = \frac{V}{2\pi^2}\left(\frac{2m}{\hbar^2}\right)^{3/2}\sqrt{\varepsilon}$，由粒子数守恒求出 $\varepsilon_F$：

$$N = \int_0^{\varepsilon_F} g(\varepsilon)\,\mathrm{d}\varepsilon = \frac{V}{3\pi^2}\left(\frac{2m\varepsilon_F}{\hbar^2}\right)^{3/2} \;\Longrightarrow\; \boxed{\;k_F = (3\pi^2 n)^{1/3}, \qquad \varepsilon_F = \frac{\hbar^2}{2m}(3\pi^2 n)^{2/3}\;}$$

定义**费米温度** $T_F \equiv \varepsilon_F / k_B$。于是简并判据 $n\lambda_T^3 \gg 1$ 直接改写为透明的温标判据 $T \ll T_F$；顺手记下费米面上的态密度恒等式 $g(\varepsilon_F) = \frac{3N}{2\varepsilon_F}$。

接着计算零温基态总内能：

$$U_0 = \int_0^{\varepsilon_F} \varepsilon\, g(\varepsilon)\,\mathrm{d}\varepsilon = \frac{V}{2\pi^2}\left(\frac{2m}{\hbar^2}\right)^{3/2}\frac{2}{5}\varepsilon_F^{5/2} = \frac{3}{5} N \varepsilon_F.$$

即便在 $T = 0$，由于 Pauli 排斥把大量费米子顶到高动量态，每个费米子仍携带高达 $\frac{3}{5}\varepsilon_F$ 的零点动能。立即套用第 5 节的普适物态方程 $P_0 V = \frac{2}{3} U_0$，无需额外求导便得**费米简并压**（Fermi degeneracy pressure）：

$$\boxed{\;P_0 = \frac{2}{3}\frac{U_0}{V} = \frac{2}{5} n \varepsilon_F = \frac{(3\pi^2)^{2/3}}{5}\frac{\hbar^2}{m} n^{5/3}\;}$$

**物理应用与白矮星的存续**：费米简并压完全源于不确定性原理与 Pauli 原理，与温度无关。在室温金属（如铜，$n \approx 8.5\times 10^{28}\,\mathrm{m}^{-3}$）中，$T_F \approx 8.1\times 10^4\,\mathrm{K} \gg 300\,\mathrm{K}$，电子简并压高达 $P_0 \approx 3.8\times 10^{10}\,\mathrm{Pa} \sim 3.8\times 10^5\,\mathrm{atm}$，决定了金属的低压缩率。在天体物理中，当类太阳恒星燃尽核燃料、热压撤去后，引力把恒星压缩成地球大小的**白矮星**（密度 $\sim 10^9\,\mathrm{kg/m^3}$）；电子简并压 $P_0 \propto n^{5/3} \propto R^{-5}$ 随半径缩小急剧暴涨，最终顶住引力压强 $P_{\mathrm{grav}} \sim G_N M^2 / R^4 \propto R^{-4}$，使白矮星在平衡半径 $R \propto M^{-1/3}$ 处稳定存在（若质量继续增大至电子变为极端相对论性，则 $P_0 = \frac{1}{3} U_0 / V \propto n^{4/3} \propto R^{-4}$ 失去抵抗优势，导出著名的 **Chandrasekhar 质量极限** $M_{\mathrm{Ch}} \approx 1.4\,M_\odot$，详见自检问题 4）。

### 6.2 低温 Sommerfeld 展开与线性电子比热 $C_V \propto T$

当温度有限但仍深处简并区（$0 \lt T \ll T_F$，即 $k_B T \ll \varepsilon_F$）时，Fermi–Dirac 分布只在 $\varepsilon \approx \mu$ 附近宽度 $\sim k_B T$ 的极窄薄层内从 $1$ 平滑跌落到 $0$。为了系统提取任意平滑函数 $H(\varepsilon)$（满足 $\varepsilon \to 0$ 时积分良定义）对 $f(\varepsilon)$ 的低温积分修正，引入原函数 $\phi(\varepsilon) \equiv \int_0^\varepsilon H(\varepsilon')\,\mathrm{d}\varepsilon'$ 并作分部积分：

$$I \equiv \int_0^\infty H(\varepsilon) f(\varepsilon)\,\mathrm{d}\varepsilon = \Big[\phi(\varepsilon) f(\varepsilon)\Big]_0^\infty + \int_0^\infty \phi(\varepsilon) \left(-\frac{\partial f}{\partial \varepsilon}\right)\mathrm{d}\varepsilon = \int_0^\infty \phi(\varepsilon) \left(-\frac{\partial f}{\partial \varepsilon}\right)\mathrm{d}\varepsilon.$$

核函数 $-\frac{\partial f}{\partial \varepsilon} = \frac{\beta e^{\beta(\varepsilon - \mu)}}{\left(e^{\beta(\varepsilon - \mu)} + 1\right)^2}$ 是一个以 $\varepsilon = \mu$ 为中心、偶对称、半宽 $\sim k_B T$、且在 $\varepsilon = 0$ 处呈指数小量 $O(e^{-\beta\mu})$ 的尖峰分布。将积分下限安全延拓至 $-\infty$，并把 $\phi(\varepsilon)$ 在 $\varepsilon = \mu$ 处作 Taylor 展开：

$$\phi(\varepsilon) = \phi(\mu) + (\varepsilon - \mu) H(\mu) + \frac{1}{2}(\varepsilon - \mu)^2 H'(\mu) + \frac{1}{6}(\varepsilon - \mu)^3 H''(\mu) + \cdots.$$

令 $x = \beta(\varepsilon - \mu)$，所有奇次幂积分因对称性严格为零；偶次幂中零阶积分为 $\int_{-\infty}^{\infty} \frac{e^x}{(e^x + 1)^2}\,\mathrm{d}x = 1$，二阶积分为

$$\int_{-\infty}^{\infty} \frac{x^2 e^x}{(e^x + 1)^2}\,\mathrm{d}x = 2\int_0^\infty x^2 \frac{e^{-x}}{(1 + e^{-x})^2}\,\mathrm{d}x = 2\sum_{k=1}^{\infty} (-1)^{k - 1} k \int_0^\infty x^2 e^{-kx}\,\mathrm{d}x = 4\sum_{k=1}^{\infty} \frac{(-1)^{k - 1}}{k^2} = 4\cdot\frac{\pi^2}{12} = \frac{\pi^2}{3}.$$

由此即得低温费米气体的核心解析工具——**Sommerfeld 展开**（Sommerfeld expansion）：

$$\boxed{\;\int_0^\infty H(\varepsilon) f(\varepsilon)\,\mathrm{d}\varepsilon = \int_0^\mu H(\varepsilon)\,\mathrm{d}\varepsilon + \frac{\pi^2}{6}(k_B T)^2 H'(\mu) + O\!\left((k_B T)^4\right)\;}$$

现将 Sommerfeld 展开先后代入粒子数方程与内能方程：

**第一步：化学势的低温漂移 $\mu(T)$**。取 $H(\varepsilon) = g(\varepsilon)$，将 $\int_0^\mu g(\varepsilon)\,\mathrm{d}\varepsilon \simeq \int_0^{\varepsilon_F} g(\varepsilon)\,\mathrm{d}\varepsilon + (\mu - \varepsilon_F) g(\varepsilon_F)$ 代入固定粒子数条件 $N = \int_0^{\varepsilon_F} g(\varepsilon)\,\mathrm{d}\varepsilon$，得

$$(\mu - \varepsilon_F) g(\varepsilon_F) + \frac{\pi^2}{6}(k_B T)^2 g'(\varepsilon_F) \simeq 0 \;\Longrightarrow\; \mu(T) = \varepsilon_F - \frac{\pi^2}{6}(k_B T)^2 \frac{g'(\varepsilon_F)}{g(\varepsilon_F)} + O(T^4).$$

对三维自由费米气体 $g(\varepsilon) \propto \sqrt{\varepsilon}$，有 $g'(\varepsilon_F)/g(\varepsilon_F) = 1/(2\varepsilon_F)$，故

$$\mu(T) = \varepsilon_F \left[1 - \frac{\pi^2}{12}\left(\frac{T}{T_F}\right)^2 + O\!\left(\left(\frac{T}{T_F}\right)^4\right)\right].$$

随着温度升高，化学势略微向下移动：因为 $\varepsilon_F$ 上方的态密度高于下方，热涂抹后为了维持总粒子数不变，分布中点 $\mu$ 必须微降。

**第二步：内能与线性比热 $C_V \propto T$**。取 $H(\varepsilon) = \varepsilon g(\varepsilon)$，此时 $H'(\varepsilon) = g(\varepsilon) + \varepsilon g'(\varepsilon)$，代入 Sommerfeld 展开：

$$U(T) = \int_0^{\varepsilon_F} \varepsilon g(\varepsilon)\,\mathrm{d}\varepsilon + (\mu - \varepsilon_F)\varepsilon_F g(\varepsilon_F) + \frac{\pi^2}{6}(k_B T)^2 \Big[g(\varepsilon_F) + \varepsilon_F g'(\varepsilon_F)\Big] + O(T^4).$$

将上一步的 $(\mu - \varepsilon_F) g(\varepsilon_F) = -\frac{\pi^2}{6}(k_B T)^2 g'(\varepsilon_F)$ 代入，含 $g'(\varepsilon_F)$ 的两项精确抵消，留下极为干净的结果：

$$U(T) = U_0 + \frac{\pi^2}{6} g(\varepsilon_F) (k_B T)^2 + O(T^4).$$

对温度求导，即得简并费米气体的低温定容热容：

$$\boxed{\;C_V = \left(\frac{\partial U}{\partial T}\right)_{V, N} = \frac{\pi^2}{3} g(\varepsilon_F) k_B^2 T + O(T^3) = \frac{\pi^2}{2} N k_B \frac{T}{T_F} + O\!\left(\left(\frac{T}{T_F}\right)^3\right)\;}$$

**物理图像**：在温度 $T \ll T_F$ 时，深埋在费米海内部的电子被上方已满的态锁死，无法吸收量级仅 $k_B T$ 的热能；只有费米面附近约占总数 $\sim T/T_F$ 的电子能够被热激发，每个被激发电子吸收能量 $\sim k_B T$，故总热激发能 $\Delta U \sim N (T/T_F)(k_B T) \propto T^2$，热容自然呈线性 $C_V \propto T$。相比经典能量均分值 $\frac{3}{2} N k_B$，室温金属电子比热被压低约两个量级（$\sim T/T_F \approx 1\%$），一举解决了经典金属电子论的比热灾难——这一结果将在[凝聚态书第 3 章](../../condensed-matter/docs/03-free-electron-gas.md)中进一步与 Pauli 顺磁、电导输运及实验数据对接。

## 小结

- **核心脉络**：巨正则系综解除 $\sum_\alpha n_\alpha = N$ 约束 $\to$ 巨配分函数完美因子化 $\mathcal{Z} = \prod_\alpha \mathcal{Z}_\alpha$ $\to$ 占据数受限与否分叉出 Fermi–Dirac（$+1$）与 Bose–Einstein（$-1$）分布、相反涨落 $\langle(\Delta n_\alpha)^2\rangle = \langle n_\alpha\rangle(1\mp\langle n_\alpha\rangle)$ 以及相反符号的第二位力修正 $B_2 = \pm \lambda_T^3 / (2^{5/2} g_s)$。
- **普适标度**：无论统计类型与简并程度，幂律色散 $\varepsilon = A p^s$ 的 $d$ 维理想量子气体严格满足 $PV = \frac{s}{d} U$（三维非相对论 $PV = \frac{2}{3}U$，三维极端相对论 $PV = \frac{1}{3}U$）。
- **简并费米气体**：零温费米海给出 $\varepsilon_F = \frac{\hbar^2}{2m}(3\pi^2 n)^{2/3}$ 与简并压 $P_0 = \frac{2}{5}n\varepsilon_F$；低温 Sommerfeld 展开给出 $\mu(T) = \varepsilon_F\left[1 - \frac{\pi^2}{12}(T/T_F)^2\right]$ 与线性比热 $C_V = \frac{\pi^2}{3} g(\varepsilon_F) k_B^2 T$。
- **下游接口**：玻色统计的两个明星主角将紧随其后展开——第 13 章（光子气体与黑体辐射，$\mu = 0$、$\varepsilon = c p$）与第 14 章（有质量玻色子的 Bose–Einstein 凝聚，$\mu \to 0^-$ 宏观占据基态）；简并费米气体的计算框架直接接入[凝聚态书第 3 章（金属自由电子气）](../../condensed-matter/docs/03-free-electron-gas.md)与[第 6 章（相互作用电子气与费米液体）](../../condensed-matter/docs/06-interacting-electron-gas.md)。

## 自检问题

**1.** 考虑二维平面（面积为 $A$）中无相互作用、自旋-$1/2$（$g_s = 2$）的非相对论理想费米气体（例如半导体异质结中的二维电子气）。
(a) 计算单粒子态密度 $g(\varepsilon)$，并证明 $g(\varepsilon)$ 是与能量 $\varepsilon$ 无关的常数；求出零温费米能 $\varepsilon_F$、基态内能 $U_0$ 与二维零温简并压（单位长度受力）$P_0$，验证二维普适关系 $P_0 A = U_0$；
(b) 利用 $g(\varepsilon) = \text{const}$ 这一特殊性质，**精确**积出粒子数方程，导出对**任意温度** $T \gt 0$ 均严格成立的化学势解析式 $\mu(T)$；
(c) 将 (b) 的精确结果在 $T \ll T_F$ 下展开，解释为何 Sommerfeld 展开中的 $O(T^2)$ 化学势修正项在二维恰好为零。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 二维周期边界条件下，波矢空间每个允许态占面积 $(2\pi)^2 / A$。计入自旋简并度 $g_s = 2$，能壳 $[\varepsilon, \varepsilon + \mathrm{d}\varepsilon]$ 内的态数为

$$g(\varepsilon)\,\mathrm{d}\varepsilon = 2 \cdot \frac{A}{(2\pi)^2} \cdot 2\pi k\,\mathrm{d}k = \frac{A}{\pi} k\,\mathrm{d}k.$$

由 $\varepsilon = \frac{\hbar^2 k^2}{2m}$ 得 $k\,\mathrm{d}k = \frac{m}{\hbar^2}\,\mathrm{d}\varepsilon$，因此二维非相对论态密度是严格常数：

$$g(\varepsilon) = \frac{m A}{\pi \hbar^2} \equiv g_0 = \text{const}.$$

由 $N = \int_0^{\varepsilon_F} g_0\,\mathrm{d}\varepsilon = g_0 \varepsilon_F$，记二维数密度 $n_{2\mathrm{D}} \equiv N/A$，得

$$\varepsilon_F = \frac{N}{g_0} = \frac{\pi \hbar^2}{m} n_{2\mathrm{D}}, \qquad T_F = \frac{\varepsilon_F}{k_B}.$$

零温基态总内能为

$$U_0 = \int_0^{\varepsilon_F} \varepsilon g_0\,\mathrm{d}\varepsilon = \frac{1}{2} g_0 \varepsilon_F^2 = \frac{1}{2} N \varepsilon_F = \frac{\pi \hbar^2}{2m}\frac{N^2}{A}.$$

对面积求导得零温简并压：

$$P_0 = -\left(\frac{\partial U_0}{\partial A}\right)_{S=0, N} = \frac{\pi \hbar^2}{2m}\frac{N^2}{A^2} = \frac{1}{2} n_{2\mathrm{D}} \varepsilon_F \;\Longrightarrow\; P_0 A = U_0,$$

恰好与第 5 节的普适关系 $P V = \frac{s}{d} U$ 在 $d = 2, s = 2$ 时给出的 $P A = U$ 完全吻合。

**(b)** 因为 $g(\varepsilon) = g_0$ 是常数，有限温度粒子数积分可直接初等求值（令 $u = e^{\beta(\varepsilon - \mu)}$，则 $\mathrm{d}\varepsilon = \frac{\mathrm{d}u}{\beta u}$）：

$$N = g_0 \int_0^\infty \frac{\mathrm{d}\varepsilon}{e^{\beta(\varepsilon - \mu)} + 1} = g_0 k_B T \int_{e^{-\beta\mu}}^\infty \frac{\mathrm{d}u}{u(u + 1)} = g_0 k_B T \left[\ln\frac{u}{u + 1}\right]_{e^{-\beta\mu}}^\infty = g_0 k_B T \ln\!\left(1 + e^{\beta\mu}\right).$$

利用 $N / g_0 = \varepsilon_F = k_B T_F$，两边取指数即得对任意温度精确成立的化学势：

$$1 + e^{\beta\mu} = e^{T_F / T} \;\Longrightarrow\; \mu(T) = k_B T \ln\!\left(e^{T_F / T} - 1\right).$$

**(c)** 当 $T \ll T_F$ 时，$e^{-T_F / T} \ll 1$，将精确解改写为

$$\mu(T) = k_B T \ln\!\left[e^{T_F / T}\left(1 - e^{-T_F / T}\right)\right] = \varepsilon_F + k_B T \ln\!\left(1 - e^{-T_F / T}\right) \simeq \varepsilon_F - k_B T e^{-T_F / T}.$$

可见 $\mu(T) - \varepsilon_F$ 在 $T \to 0$ 时是指数小量 $O(e^{-T_F/T})$，**所有幂级数阶 $T^2, T^4, \dots$ 的修正全部严格为零**！这与 Sommerfeld 展开完全自洽：化学势的 $O(T^2)$ 项系数正比于 $g'(\varepsilon_F)$（高阶项正比于 $g'''(\varepsilon_F)$ 等），而二维自由费米气体的态密度为常数，一切导数 $g^{(n)}(\varepsilon_F) = 0$，于是微扰展开中 $\mu(T)$ 的幂次项全部消失，只剩下被 Sommerfeld 展开把下限延拓到 $-\infty$ 时丢掉的指数小尾巴 $-k_B T e^{-T_F/T}$。

</details>

**2.** 从理想量子气体的巨势 $\Phi_G(T, V, \mu) = \mp k_B T \sum_\alpha \ln\!\left(1 \pm e^{-\beta(\varepsilon_\alpha - \mu)}\right)$ 出发：
(a) 利用热力学关系 $S = -\left(\frac{\partial \Phi_G}{\partial T}\right)_{V, \mu}$，严格推导第 3.1 节给出的统一熵公式：

$$S = -k_B \sum_\alpha \Big[\langle n_\alpha \rangle \ln \langle n_\alpha \rangle \pm \left(1 \mp \langle n_\alpha \rangle\right)\ln\left(1 \mp \langle n_\alpha \rangle\right)\Big];$$

(b) 验证在经典稀薄极限 $\langle n_\alpha \rangle \ll 1$ 下，上式无论取上号还是下号均退化为 $S \simeq -k_B \sum_\alpha \langle n_\alpha \rangle \left(\ln\langle n_\alpha \rangle - 1\right)$；
(c) 对三维简并费米气体，由低温内能公式 $U(T) = U_0 + \frac{\pi^2}{6}g(\varepsilon_F)(k_B T)^2 + O(T^4)$ 与热力学关系 $C_V = T(\partial S/\partial T)_{V,N}$，求出低温熵 $S(T)$ 并验证其满足热力学第三定律。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 对 $\Phi_G = \mp k_B T \sum_\alpha \ln\!\left(1 \pm e^{-\beta(\varepsilon_\alpha - \mu)}\right)$ 在固定 $V$（即固定全部 $\varepsilon_\alpha$）与 $\mu$ 下关于 $T$ 求导（注意 $\frac{\partial \beta}{\partial T} = -\frac{1}{k_B T^2} = -\frac{\beta}{T}$）：

$$S = -\left(\frac{\partial \Phi_G}{\partial T}\right)_{V, \mu} = \pm k_B \sum_\alpha \ln\!\left(1 \pm e^{-\beta(\varepsilon_\alpha - \mu)}\right) + k_B \sum_\alpha \frac{\beta(\varepsilon_\alpha - \mu) e^{-\beta(\varepsilon_\alpha - \mu)}}{1 \pm e^{-\beta(\varepsilon_\alpha - \mu)}}.$$

记 $n_\alpha \equiv \langle n_\alpha \rangle = \frac{1}{e^{\beta(\varepsilon_\alpha - \mu)} \pm 1}$。由该式直接反解出以下两个恒等式：

$$e^{\beta(\varepsilon_\alpha - \mu)} = \frac{1 \mp n_\alpha}{n_\alpha} \;\Longrightarrow\; \beta(\varepsilon_\alpha - \mu) = \ln\frac{1 \mp n_\alpha}{n_\alpha},$$

$$1 \pm e^{-\beta(\varepsilon_\alpha - \mu)} = 1 \pm \frac{n_\alpha}{1 \mp n_\alpha} = \frac{1}{1 \mp n_\alpha} \;\Longrightarrow\; \pm \ln\!\left(1 \pm e^{-\beta(\varepsilon_\alpha - \mu)}\right) = \mp \ln(1 \mp n_\alpha).$$

将这两式代入熵表达式：

$$S = k_B \sum_\alpha \left[\mp \ln(1 \mp n_\alpha) + n_\alpha \ln\frac{1 \mp n_\alpha}{n_\alpha}\right] = k_B \sum_\alpha \Big[-n_\alpha \ln n_\alpha + (n_\alpha \mp 1)\ln(1 \mp n_\alpha)\Big].$$

注意到 $n_\alpha \mp 1 = \mp(1 \mp n_\alpha)$，整理即得：

$$S = -k_B \sum_\alpha \Big[n_\alpha \ln n_\alpha \pm (1 \mp n_\alpha)\ln(1 \mp n_\alpha)\Big].$$

**(b)** 当 $n_\alpha \ll 1$ 时，利用 $\ln(1 \mp n_\alpha) = \mp n_\alpha + O(n_\alpha^2)$，第二项化为

$$\pm (1 \mp n_\alpha)\ln(1 \mp n_\alpha) = \pm (1 \mp n_\alpha)(\mp n_\alpha) + O(n_\alpha^2) = -n_\alpha + O(n_\alpha^2).$$

因此无论费米子还是玻色子，在稀薄极限下都退化为

$$S \simeq -k_B \sum_\alpha n_\alpha (\ln n_\alpha - 1).$$

**(c)** 对三维简并费米气体，在 $T \ll T_F$ 时 $C_V = \frac{\pi^2}{3} g(\varepsilon_F) k_B^2 T + O(T^3)$。利用 $T\to 0$ 时基态唯一（所有 $\varepsilon_\alpha \lt \varepsilon_F$ 态的 $n_\alpha = 1$、$\varepsilon_\alpha \gt \varepsilon_F$ 态的 $n_\alpha = 0$，由 (a) 式逐项知 $S(0) = 0$），积分得

$$S(T) = \int_0^T \frac{C_V(T')}{T'}\,\mathrm{d}T' = \frac{\pi^2}{3} g(\varepsilon_F) k_B^2 T + O(T^3) = \frac{\pi^2}{2} N k_B \frac{T}{T_F} + O\!\left(\left(\frac{T}{T_F}\right)^3\right).$$

当 $T \to 0$ 时 $S(T) \propto T \to 0$（不像经典 Sackur–Tetrode 熵那样给出 $\ln T \to -\infty$ 的发散灾难），严格满足热力学第三定律。

</details>

**3.** 对三维非相对论、自旋简并度为 $g_s$ 的理想量子气体，在高温低密度区（$y \equiv \frac{n\lambda_T^3}{g_s} \ll 1$）：
(a) 利用第 4 节的逸度展开与第 5 节的普适物态方程 $PV = \frac{2}{3} U$，直接写出平均每粒子内能 $U/N$ 到 $O(y)$ 阶的表达式；
(b) 对温度求偏导，推导定容热容的一阶量子统计修正（上号费米，下号玻色）：

$$\frac{C_V}{N k_B} = \frac{3}{2}\left(1 \mp \frac{n\lambda_T^3}{2^{7/2} g_s}\right) + O\!\left(y^2\right);$$

(c) 解释物理图像：为何从高温向低温冷却时，理想费米气体的定容热容从 $\frac{3}{2} N k_B$ 单调**下降**，而理想玻色气体的定容热容反而先**上升**超过 $\frac{3}{2} N k_B$？

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 由第 5 节普适物态方程 $U = \frac{3}{2} PV$ 以及第 4.2 节导出的位力展开 $\frac{P}{n k_B T} = 1 \pm \frac{n\lambda_T^3}{2^{5/2} g_s} + O(y^2)$，立得

$$\frac{U}{N} = \frac{3}{2} \frac{P}{n} = \frac{3}{2} k_B T \left(1 \pm \frac{n\lambda_T^3}{2^{5/2} g_s}\right) + O\!\left(k_B T\, y^2\right).$$

（也可直接由 $U = \frac{3}{2} k_B T \frac{V g_s}{\lambda_T^3}\left(z \mp \frac{z^2}{2^{5/2}} + \cdots\right)$ 代入 $z = y \pm \frac{y^2}{2^{3/2}} + \cdots$ 独立复核，结果完全一致。）

**(b)** 注意到在固定体积与粒子数（即固定数密度 $n = N/V$）时，热德布罗意波长的温度依赖为 $\lambda_T = \sqrt{\frac{2\pi\hbar^2}{m k_B T}} \propto T^{-1/2}$，因而 $T \lambda_T^3 \propto T^{-1/2}$。将 $U/N$ 改写为

$$\frac{U}{N} = \frac{3}{2} k_B T \pm \frac{3}{2} k_B \frac{n}{2^{5/2} g_s} \left(\frac{2\pi\hbar^2}{m k_B}\right)^{3/2} T^{-1/2} + O(T^{-2}).$$

对 $T$ 求偏导，注意到 $\frac{\mathrm{d}}{\mathrm{d}T}\left(T^{-1/2}\right) = -\frac{1}{2} T^{-3/2} = -\frac{1}{2}\frac{T^{-1/2}}{T}$，正负号翻转且多出因子 $\frac{1}{2}$：

$$\frac{C_V}{N k_B} = \frac{1}{k_B}\left(\frac{\partial (U/N)}{\partial T}\right)_n = \frac{3}{2} \mp \frac{3}{4} \frac{n\lambda_T^3}{2^{5/2} g_s} + O(y^2) = \frac{3}{2}\left(1 \mp \frac{n\lambda_T^3}{2^{7/2} g_s}\right) + O(y^2).$$

**(c)** 物理图像清晰地对应于低温态的争夺与聚拢：
- **费米子（上号，热容低于 $\frac{3}{2} N k_B$）**：因为 Pauli 排斥把低能轨道锁死，即使在刚进入弱简并区时，一部分低能级已开始饱和、不再响应升温，导致系统吸热能力弱于经典气体；随着温度继续降低，$C_V$ 最终平滑跌落至低温线性行为 $\frac{\pi^2}{2} N k_B (T/T_F) \to 0$。
- **玻色子（下号，热容高于 $\frac{3}{2} N k_B$）**：玻色聚束效应使降温时粒子加速向低能态（特别是基态附近）集中，导致内能随降温跌落得比经典气体 $\frac{3}{2} N k_B T$ 更陡峭；反之，升温时需要把这些"挤在低能态"的玻色子重新拆散并激发到高能态，因此需要吸收额外的热量，$C_V$ 先升高超过经典值 $\frac{3}{2} N k_B$（在第 14 章会看到它在 BEC 临界温度 $T_c$ 处达到约 $1.925\,N k_B$ 的尖峰后再跌回零）。

</details>

**4.** 估算白矮星的半径标度与 Chandrasekhar 质量极限。考虑质量为 $M$、半径为 $R$、密度近似均匀的白矮星（体积 $V = \frac{4\pi}{3}R^3$），由完全电离的碳/氧/氦核构成，每个电子对应的平均核子质量约 $2 m_p$，故电子总数 $N_e = \frac{M}{2 m_p}$。引力自能取均匀球值 $U_g = -\frac{3}{5}\frac{G_N M^2}{R}$。
(a) 在电子为**非相对论**简并费米气体时，写出总能量 $E(R) = U_0 + U_g$，通过 $\frac{\mathrm{d}E}{\mathrm{d}R} = 0$ 求出平衡半径 $R$ 与质量 $M$ 的标度关系，并验证它是能量极小值（稳定平衡）；
(b) 随着 $M$ 增大、$R$ 缩小，电子费米动量达到 $p_F = \hbar k_F \gg m_e c$ 而进入**极端相对论**区（$\varepsilon \simeq c p = c\hbar k$）。计算极端相对论三维简并费米气体的零温总动能 $U_0^{\mathrm{rel}}$ 与压强 $P_0^{\mathrm{rel}}$；
(c) 将 $U_0^{\mathrm{rel}}$ 与 $U_g$ 联立，指出为何存在无稳定解的临界质量，并估算 Chandrasekhar 极限 $M_{\mathrm{Ch}}$ 的量级（以基本常数 $\hbar, c, G_N, m_p$ 表达）。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 由第 6.1 节，非相对论电子气的零温动能为 $U_0 = \frac{3}{5} N_e \varepsilon_F$，其中 $\varepsilon_F = \frac{\hbar^2}{2 m_e}(3\pi^2 n_e)^{2/3}$，$n_e = \frac{N_e}{V} = \frac{3 N_e}{4\pi R^3}$。代换后得

$$U_0(R) = \frac{3}{5} N_e \frac{\hbar^2}{2 m_e} \left(\frac{9\pi}{4}\right)^{2/3} \frac{N_e^{2/3}}{R^2} = \frac{3}{10}\left(\frac{9\pi}{4}\right)^{2/3} \frac{\hbar^2}{m_e} \frac{N_e^{5/3}}{R^2} \equiv \frac{A_1}{R^2}.$$

总能量 $E(R) = \frac{A_1}{R^2} - \frac{3}{5}\frac{G_N M^2}{R}$。令 $\frac{\mathrm{d}E}{\mathrm{d}R} = -\frac{2 A_1}{R^3} + \frac{3}{5}\frac{G_N M^2}{R^2} = 0$，得平衡半径

$$R_{\mathrm{eq}} = \frac{10 A_1}{3 G_N M^2} = \left(\frac{9\pi}{4}\right)^{2/3} \frac{\hbar^2}{G_N m_e (2 m_p)^{5/3}} M^{-1/3} \;\propto\; M^{-1/3}.$$

检验二阶导数：在 $R = R_{\mathrm{eq}}$ 处，$\frac{\mathrm{d}^2 E}{\mathrm{d}R^2} = \frac{6 A_1}{R^4} - \frac{6}{5}\frac{G_N M^2}{R^3} = \frac{2 A_1}{R_{\mathrm{eq}}^4} \gt 0$，故为稳定极小值。白矮星呈现奇特的"质量越大、体积越小"的反常标度关系。

**(b)** 极端相对论下色散为 $\varepsilon(k) = c\hbar k$，但动量空间的态计数与色散形式无关，因此费米波矢仍由 $N_e = 2\cdot\frac{V}{(2\pi)^3}\cdot\frac{4\pi}{3}k_F^3$ 给出：$k_F = (3\pi^2 n_e)^{1/3}$。零温总动能为

$$U_0^{\mathrm{rel}} = 2 \frac{V}{(2\pi)^3} \int_0^{k_F} 4\pi k^2 (c\hbar k)\,\mathrm{d}k = \frac{V c\hbar}{\pi^2} \frac{k_F^4}{4} = \frac{3}{4} N_e (c\hbar k_F) = \frac{3}{4}\left(\frac{9\pi}{4}\right)^{1/3} c\hbar \frac{N_e^{4/3}}{R}.$$

由第 5 节三维极端相对论普适物态方程 $P_0^{\mathrm{rel}} V = \frac{1}{3} U_0^{\mathrm{rel}}$，得简并压

$$P_0^{\mathrm{rel}} = \frac{1}{4} n_e (c\hbar k_F) = \frac{(3\pi^2)^{1/3}}{4} c\hbar\, n_e^{4/3} \;\propto\; R^{-4}.$$

**(c)** 将 $U_0^{\mathrm{rel}}$ 与 $U_g$ 相加，发现两项均按 $R^{-1}$ 标度：

$$E^{\mathrm{rel}}(R) = \frac{1}{R}\left[\frac{3}{4}\left(\frac{9\pi}{4}\right)^{1/3} c\hbar \left(\frac{M}{2 m_p}\right)^{4/3} - \frac{3}{5} G_N M^2\right].$$

括号内系数独立于 $R$：
- 若括号为正，则随 $R$ 增大能量下降，系统退回非相对论区找到稳定半径；
- 若括号为负（即 $M \gt M_{\mathrm{Ch}}$），$R \to 0$ 时总能量无下界地跌向 $-\infty$，电子简并压再也无法阻挡引力坍缩（恒星将继续塌缩成中子星或黑洞）。

令括号等于零解出临界质量（此均匀密度估算给出精确标度及接近真实的数值系数）：

$$M_{\mathrm{Ch}} \simeq \left[\frac{5}{4}\left(\frac{9\pi}{4}\right)^{1/3}\right]^{3/2} \frac{1}{4 m_p^2} \left(\frac{\hbar c}{G_N}\right)^{3/2} \approx 1.7\,M_\odot$$

（严格求解 Lane–Emden 流体静力学平衡方程给出精确值 $M_{\mathrm{Ch}} \approx 1.44\,M_\odot$）。值得注意的是，$\sqrt{\hbar c / G_N} \equiv M_{\mathrm{Pl}}$ 正是普朗克质量，故 $M_{\mathrm{Ch}} \sim M_{\mathrm{Pl}}^3 / m_p^2$ 将量子力学（$\hbar$）、狭义相对论（$c$）与引力（$G_N$）浓缩在同一个恒星质量上限里。

</details>

**5.** 将单轨道的量子统计涨落接入宏观响应函数。在巨正则系综中，理想量子气体不同单粒子轨道彼此独立（$\langle \Delta n_\alpha \Delta n_\beta \rangle = 0$，对 $\alpha \neq \beta$）。
(a) 证明总粒子数方差等于各轨道方差之和：$\langle (\Delta N)^2 \rangle = \sum_\alpha \langle n_\alpha \rangle (1 \mp \langle n_\alpha \rangle)$，并结合[第 10 章](10-grand-canonical-ensemble.md)的涨落–压缩率定理 $\frac{\langle(\Delta N)^2\rangle}{\langle N \rangle} = n k_B T \kappa_T$ 建立等温压缩率 $\kappa_T$ 与占据数的直接联系；
(b) 对三维简并费米气体（$T \ll T_F$），利用 Sommerfeld 展开求 $\frac{\langle(\Delta N)^2\rangle}{\langle N \rangle}$ 与零温极限压缩率 $\kappa_0 \equiv \lim_{T\to 0}\kappa_T$，并用零温简并压公式 $P_0 = \frac{2}{5} n \varepsilon_F$ 独立复核 $\kappa_0$；
(c) 对比三维理想玻色气体在 $\mu \to 0^-$ 时的表现，说明为何等温压缩率 $\kappa_T$ 发散，并阐述它与 Bose–Einstein 凝聚的联系。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 由总粒子数 $\hat{N} = \sum_\alpha \hat{n}_\alpha$ 与巨配分函数的完全因子化 $\mathcal{Z} = \prod_\alpha \mathcal{Z}_\alpha$，不同轨道的占据数统计独立，协方差为零，故

$$\langle (\Delta N)^2 \rangle = \sum_\alpha \langle (\Delta n_\alpha)^2 \rangle = \sum_\alpha \langle n_\alpha \rangle \left(1 \mp \langle n_\alpha \rangle\right).$$

同时由[第 10 章](10-grand-canonical-ensemble.md)知 $\langle (\Delta N)^2 \rangle = k_B T \left(\frac{\partial \langle N \rangle}{\partial \mu}\right)_{T, V} = n \langle N \rangle k_B T \kappa_T$（容易核验 $k_B T \frac{\partial \langle n_\alpha \rangle}{\partial \mu} = \langle n_\alpha \rangle(1 \mp \langle n_\alpha \rangle)$），因此

$$\frac{\langle (\Delta N)^2 \rangle}{\langle N \rangle} = n k_B T \kappa_T = \frac{1}{\langle N \rangle} \sum_\alpha \langle n_\alpha \rangle \left(1 \mp \langle n_\alpha \rangle\right).$$

**(b)** 对三维简并费米气体（$T \ll T_F$），将求和转为积分并利用 $f(\varepsilon)(1 - f(\varepsilon)) = k_B T \left(-\frac{\partial f}{\partial \varepsilon}\right)$：

$$\langle (\Delta N)^2 \rangle = k_B T \int_0^\infty g(\varepsilon) \left(-\frac{\partial f}{\partial \varepsilon}\right)\mathrm{d}\varepsilon = k_B T \left[g(\mu) + \frac{\pi^2}{6}(k_B T)^2 g''(\mu) + \cdots\right].$$

保留领头项，结合 $\mu \simeq \varepsilon_F$ 与 $g(\varepsilon_F) = \frac{3\langle N \rangle}{2\varepsilon_F}$，得

$$\frac{\langle (\Delta N)^2 \rangle}{\langle N \rangle} \simeq \frac{k_B T\, g(\varepsilon_F)}{\langle N \rangle} = \frac{3}{2}\frac{T}{T_F} \ll 1.$$

由于只有费米面附近 $\sim T/T_F$ 比例的电子有涨落自由度，粒子数涨落被强烈压制（远低于经典值 $1$）。代入 $\frac{\langle(\Delta N)^2\rangle}{\langle N \rangle} = n k_B T \kappa_T$，因子 $k_B T$ 精确消去，给出非零的有限零温等温压缩率：

$$\kappa_0 = \lim_{T \to 0} \kappa_T = \frac{g(\varepsilon_F)}{n \langle N \rangle} = \frac{3}{2 n \varepsilon_F}.$$

**独立复核**：由 $P_0 = \frac{2}{5} n \varepsilon_F \propto n^{5/3}$ 直接按定义计算体弹性模量 $\kappa_0^{-1} = -V\left(\frac{\partial P_0}{\partial V}\right)_{T=0, N} = n\left(\frac{\partial P_0}{\partial n}\right)_{T=0} = \frac{5}{3} P_0 = \frac{2}{3} n \varepsilon_F$，取倒数即得 $\kappa_0 = \frac{3}{2 n \varepsilon_F}$，分毫不差。

**(c)** 对三维理想玻色气体（取基态 $\varepsilon_0 = 0$），当降温逼近临界温度使 $\mu \to 0^-$ 时，基态平均占据数 $\langle n_0 \rangle = \frac{1}{e^{-\beta\mu} - 1} \simeq \frac{k_B T}{\lvert \mu \rvert} \to \infty$，其方差的二次项 $\langle n_0 \rangle^2$ 迅速主导总方差：

$$\frac{\langle (\Delta N)^2 \rangle}{\langle N \rangle} \ge \frac{\langle n_0 \rangle(1 + \langle n_0 \rangle)}{\langle N \rangle} \sim \frac{\langle n_0 \rangle^2}{\langle N \rangle}.$$

一旦基态开始宏观占据（$\langle n_0 \rangle = O(\langle N \rangle)$），在巨正则系综中 $\langle (\Delta N)^2 \rangle / \langle N \rangle = O(\langle N \rangle) \to \infty$，对应等温压缩率 $\kappa_T \to \infty$。物理上，在凝聚相中所有凝聚到基态的粒子零动量、零贡献于压强，压强仅由激发态决定而成为单纯的温度函数 $P = P(T)$（与体积 $V$ 无关），故 $\left(\partial P / \partial V\right)_T = 0 \implies \kappa_T = \infty$——这正是第 14 章 Bose–Einstein 凝聚的等温线平段（类气液共存平台）以及巨正则系综在凝聚相出现"巨正则涨落灾难"的根源。

</details>

## 参考

- Daniel V. Schroeder, *An Introduction to Thermal Physics*, Chapter 7（Quantum Statistics，§7.2–7.3 导出 FD/BE 分布、简并费米气体、Sommerfeld 展开与白矮星估算，风格最为清晰直观）。
- R. K. Pathria & P. D. Beale, *Statistical Mechanics* (3rd/4th ed.), Chapter 6（Simple Gases，§6.1–6.2 占据数表象、涨落与普适物态方程）、Chapter 7（Ideal Bose Systems，§7.1 高温位力展开）与 Chapter 8（Ideal Fermi Systems，§8.1 低温 Sommerfeld 展开、§8.5 白矮星与 Chandrasekhar 极限）。
- Kerson Huang, *Statistical Mechanics* (2nd ed.), Chapters 8–11（量子统计的经典极限、有效统计势与简并费米气体）。
- 仓库上游关联：[第 9 章：经典理想气体](09-classical-ideal-gas.md)（$\lambda_T$ 与 $n\lambda_T^3 \ll 1$）、[第 10 章：巨正则系综与化学势](10-grand-canonical-ensemble.md)（巨势与涨落–压缩率定理）、[第 11 章：量子系综与密度矩阵](11-quantum-ensembles-density-matrix.md)；量子力学书[全同粒子](../../quantum-mechanics/docs/05s-identical-particles.md)与[Fermi–Dirac 分布的逻辑地基](../../quantum-mechanics/docs/09s-fermi-dirac-derivation.md)。
- 仓库下游关联：本书第 13 章（光子气体与黑体辐射）、第 14 章（Bose–Einstein 凝聚）；[凝聚态书第 3 章（金属自由电子气）](../../condensed-matter/docs/03-free-electron-gas.md)与[第 6 章（相互作用电子气）](../../condensed-matter/docs/06-interacting-electron-gas.md)。
